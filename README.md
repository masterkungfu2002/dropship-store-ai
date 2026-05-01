# Memoria Dropship Workflow – GCP $300 / 70 days

Stack tự động hoá cho dropshipping: nhận đơn → tạo album Memoria → gửi QR → phân loại email feedback → trả lời & cảnh báo. Thiết kế để đốt $300 GCP credit trong 70 ngày với traffic đỉnh **11,578 khách** (≈165/ngày trung bình, 500/peak day).

---

## 1. Budget phân bổ (70 ngày)

| Dịch vụ | Cấu hình | $/tháng | $/70d |
|---|---|---:|---:|
| Compute Engine `e2-standard-2` (SG) | n8n main + 2 worker, queue mode | 49 | 113 |
| Cloud SQL `db-g1-small` Postgres 15 | n8n state + app DB (single zone) | 25 | 58 |
| Memorystore Redis Basic 1GB | Queue backend + rate-limit cache | 35 | 80 |
| Cloud Storage 20GB + egress | QR PNG, email attachments, backup | 2 | 5 |
| Cloud Logging + Monitoring | Metrics, alerts, dashboard | 7 | 15 |
| Secret Manager + Scheduler | API keys, 5 cron jobs | 0.4 | 1 |
| Cloudflare Tunnel (HTTPS) | Free – không dùng GCP LB ($42 saved) | 0 | 0 |
| **Buffer** (Vertex AI thử nghiệm, BigQuery analytics) | | | **28** |
| **Tổng** | | | **~$300** |

**Claude API $5**: dùng Haiku 4.5 ($1/$5 per MTok) với prompt caching → ~2,000–3,000 email end-to-end.

---

## 2. Kiến trúc

```
┌─────────────────┐     ┌─────────────────┐
│ Shopify/TikTok  │     │ Gmail push      │
│ webhook         │     │ via Pub/Sub     │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     ▼
         ┌────────────────────────┐
         │ Cloudflare Tunnel      │  ← public HTTPS miễn phí
         └───────────┬────────────┘
                     ▼
         ┌────────────────────────┐
         │ n8n main (VM)          │
         │ queue mode             │
         └───────────┬────────────┘
                     ▼
         ┌────────────────────────┐
         │ Redis (Memorystore)    │  ← job queue + rate limit
         └───────────┬────────────┘
                     ▼
         ┌────────────────────────┐
         │ n8n worker × 2         │  ← scale theo traffic
         └─────┬────────┬─────────┘
               │        │
     ┌─────────▼──┐  ┌──▼──────────────┐
     │ Postgres   │  │ Claude Haiku 4.5│
     │ (Cloud SQL)│  │ classify + draft│
     └────────────┘  └─────────────────┘
               │
     ┌─────────▼───────────────────────┐
     │ Outputs:                        │
     │  • Memoria admin API (tạo album)│
     │  • Cloud Storage (QR PNG)       │
     │  • Gmail (send/draft)           │
     │  • Telegram bot (alert)         │
     └─────────────────────────────────┘
```

**Tại sao queue mode?** Traffic sale peak 500+ đơn → webhook dồn dập. Main nhận webhook trả 200 ngay, worker xử lý async. Không có queue mode = timeout + mất đơn.

---

## 3. Cấu trúc repo

```
memoria-workflow/
├── README.md                    ← file này
├── infra/
│   ├── docker-compose.yml       ← n8n queue mode stack
│   ├── gcp-setup.sh             ← provision toàn bộ GCP
│   ├── cloudflared-config.yml   ← tunnel routing
│   └── .env.example             ← biến môi trường
├── db/
│   └── schema.sql               ← orders, email_events, feedback, config + views
├── memoria-api/
│   └── route.ts                 ← Next.js admin endpoint tạo album
├── prompts/
│   └── classifier.md            ← system prompt cho Claude Haiku
├── n8n/
│   ├── workflow-order-to-qr.json         ← W1: đơn → album → QR → email
│   ├── workflow-email-triage.json        ← W2: Claude classify email
│   ├── workflow-feedback-request.json    ← W3: cron xin feedback sau 3d
│   ├── workflow-feedback-intake.json     ← W4: nhận Tally form submission
│   ├── workflow-daily-digest.json        ← W5: digest Telegram 20:00
│   └── workflow-stats-api.json           ← W6: 4 endpoint cho dashboard
├── dashboard/
│   ├── index.html               ← single-page dashboard (Chart.js)
│   └── README.md                ← cách deploy
└── docs/
    ├── deploy-steps.md          ← 7 bước triển khai
    └── migration-after-credit.md ← kế hoạch sau 70 ngày
```

---

## 4. Bảng workflow

| # | Tên | Trigger | Chức năng |
|---|---|---|---|
| W1 | Order to QR | Webhook `/order-webhook` (Shopify/TikTok) | Verify HMAC → hash album_id → POST Memoria admin → gen QR → upload GCS → insert DB → gửi email QR cho khách |
| W2 | Email Triage | Gmail polling 1 phút | Classify email bằng Claude Haiku (6 nhãn) → drop vào 4 nhánh: negative (alert + draft), question (draft), positive (auto-send), other (log) |
| W3 | Feedback Request | Cron `/cron/feedback-request` (9:00 VN) | Query đơn đã giao > 3 ngày chưa xin feedback → gửi email kèm link Tally form → mark sent |
| W4 | Feedback Intake | Webhook `/feedback-intake` (Tally) | Parse form → insert `feedback` table → nếu ≤ 2 sao → Telegram alert |
| W5 | Daily Digest | Cron `/cron/digest` (20:00 VN) | Aggregate đơn + AI cost + feedback hôm nay → gửi Telegram |
| W6 | Stats API | 4 GET endpoints | Cung cấp JSON cho dashboard: overview, orders-daily, feedback, ai-cost |

---

## 5. Deploy nhanh (7 bước)

1. **GCP provision** – chạy `bash infra/gcp-setup.sh`  (~10 phút)
2. **Deploy Memoria admin endpoint** – copy `memoria-api/route.ts` vào project Next.js hiện tại, set `MEMORIA_ADMIN_TOKEN` trong Vercel env, redeploy
3. **Init Postgres** – SSH vào VM: `psql $DATABASE_URL < db/schema.sql`
4. **Cloudflare Tunnel** – tạo tunnel tại `one.dash.cloudflare.com`, lấy token, ghi vào `.env`
5. **Start stack** – `docker compose up -d` trên VM
6. **Import n8n workflows** – UI n8n → Import from file → lần lượt 2 JSON
7. **Cắm credentials** – trong UI, gán credentials: Gmail OAuth, Claude API, Telegram bot, Postgres, Storage

Chi tiết xem `docs/deploy-steps.md`.

---

## 6. Thiết kế để sửa đổi linh hoạt

- **Mỗi workflow là 1 file JSON độc lập** → dễ version control, diff, rollback
- **Tách biến cứng vào Postgres `config` table** (không hardcode trong node) → đổi template email không cần redeploy
- **Rate limit qua Redis `INCR` + TTL** → chỉnh limit bằng 1 query, không sửa workflow
- **Claude prompt để file riêng** (`prompts/classifier.md`) → n8n load qua HTTP hoặc Cloud Storage → A/B test prompt version mà không sửa workflow
- **Webhook path dùng token UUID** → rotate token = đổi `.env` + reload

---

## 7. Sau khi hết $300

Xem `docs/migration-after-credit.md`. Tóm tắt: migrate sang Hetzner CPX21 ($8/mo) + Supabase free (500MB) + Cloudflare → chi phí xuống **$10/mo** mà giữ nguyên workflow (chỉ đổi connection string).
