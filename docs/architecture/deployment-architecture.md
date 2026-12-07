# Kiến Trúc Triển Khai (Deployment Architecture)

> **Dự án:** PanelForge — Manga Production Management Platform
> **Phạm vi:** Hạ tầng đang chạy thật cho Frontend (Cloudflare Pages) và Backend + DB (1 VM Azure, Docker Compose), cách deploy, cách DB được tạo và migrate.
> **Nguồn cấu hình (SSOT kỹ thuật):** `PanelForge_FA26SE251/deploy/staging/` (`docker-compose.yml`, `Caddyfile`, `deploy.sh`, `bootstrap.sh`, `README.md`) và `panelforge-fe/.github/workflows/deploy-cloudflare.yml`.
> **Cập nhật:** 2026-11-28. Bản test chạy theo nhánh `deploy`.

---

## 1. Tổng quan

```mermaid
flowchart TB
    U["Người dùng (Browser / Mobile)"]

    subgraph CF ["Cloudflare Pages (project panelforge, domain panelforge-dx3.pages.dev)"]
        FEMain["panelforge-dx3.pages.dev<br/>(FE nhánh main)"]
        FETest["deploy.panelforge-dx3.pages.dev<br/>(FE nhánh deploy, preview)"]
    end

    subgraph VM ["Azure VM Ubuntu 24.04 (Standard_B2ls_v2, 2 vCPU / 4 GB)<br/>panelforge.koreacentral.cloudapp.azure.com"]
        Caddy["Caddy :80 / :443 / :8443<br/>(reverse proxy + HTTPS tự cấp)"]
        Timer["systemd panelforge-deploy.timer<br/>(deploy.sh mỗi 2 phút)"]
        Translate["LibreTranslate en/vi<br/>(dùng chung)"]

        subgraph Main ["Bản chính thức (nhánh main)"]
            ApiMain["api-main :8080"]
            AiMain["ai-main :5055"]
            PgMain[("postgres-main<br/>Postgres 17, volume pg_main")]
        end

        subgraph Test ["Bản test (nhánh deploy)"]
            ApiDev["api-dev :8080"]
            AiDev["ai-dev :5055"]
            PgDev[("postgres-dev<br/>Postgres 17, volume pg_dev")]
        end
    end

    GH["GitHub<br/>DontPassAway/PanelForge_FA26SE251"]

    U --> FEMain & FETest
    FEMain -->|"HTTPS :443"| Caddy
    FETest -->|"HTTPS :8443"| Caddy
    Caddy --> ApiMain & ApiDev
    ApiMain --> PgMain & AiMain & Translate
    ApiDev --> PgDev & AiDev & Translate
    Timer -->|"git fetch (pull, không cần secret)"| GH
```

Không dùng Cloudflare Tunnel, R2, Oracle hay nhánh `stg` trên server. Ảnh upload lưu trên volume Docker của VM (`AssetStorage__Provider=Local`).

---

## 2. Môi trường

| | Bản chính thức | Bản test |
|---|---|---|
| Nhánh BE | `main` | `deploy` (biến `DEV_BRANCH` trong `/opt/panelforge/.env`) |
| Nhánh FE | `main` | `deploy` |
| API | `https://panelforge.koreacentral.cloudapp.azure.com` | `https://panelforge.koreacentral.cloudapp.azure.com:8443` |
| FE | `https://panelforge-dx3.pages.dev` | `https://deploy.panelforge-dx3.pages.dev` |
| Container | `api-main`, `ai-main`, `postgres-main` | `api-dev`, `ai-dev`, `postgres-dev` |
| Volume | `pg_main`, `assets_main`, `dp_main` | `pg_dev`, `assets_dev`, `dp_dev` |
| CORS cho phép | `panelforge-dx3.pages.dev` | `deploy.panelforge-dx3.pages.dev`, `dev.panelforge-dx3.pages.dev`, `localhost:3000` |

Tên môi trường `dev` trên VM chỉ là tên bản test (container, thư mục `src-dev`, volume). Nhánh nó build là `DEV_BRANCH`, mặc định `deploy`.

Volume quan trọng: `pg_*` (DB), `assets_*` (ảnh upload), `dp_*` (khoá Data Protection mã hoá AI key của Studio; mất là Studio phải nhập lại key).

---

## 3. Backend: cách deploy

1. Push code lên nhánh `deploy` (bản test) hoặc promote vào `main` (bản chính thức).
2. GitHub Actions `ci.yml` chạy build + xUnit. Bước này chỉ để báo đỏ/xanh; VM không chờ CI.
3. Trên VM, `deploy.sh` (timer 2 phút) với từng môi trường:
   - `git fetch origin <nhánh>`; commit khác lần trước thì checkout commit đó.
   - `docker compose build` API + AI của môi trường đó (build từ source trên VM, không dùng image GHCR).
   - Build lỗi → giữ container cũ, ghi log, không thử lại tới commit sau.
   - Build xong → `up -d`, đợi `/swagger/v1/swagger.json` trả 200 (tối đa 5 phút).
4. Hai môi trường build lần lượt (chung khoá `flock`).

Vận hành (SSH vào VM):

```bash
journalctl -fu panelforge-deploy                 # log deploy
cd /opt/panelforge && sudo docker compose ps
sudo ENVS=dev ./deploy.sh --force                # deploy lại ngay bản test
sudo ./deploy.sh --force                         # cả 2 môi trường
```

File trong `deploy/staging` đổi (compose, Caddyfile, deploy.sh) thì VM **không tự nhận**. Phải chạy lại bootstrap với nhánh chứa bản mới:

```bash
cd /opt/panelforge/src-main && sudo git fetch -q origin deploy \
  && sudo git show origin/deploy:deploy/staging/bootstrap.sh | sudo tee /root/panelforge-bootstrap.sh > /dev/null \
  && sudo bash /root/panelforge-bootstrap.sh deploy
```

Bootstrap giữ nguyên `.env`, DB và volume; chỉ thêm biến còn thiếu.

---

## 4. Database: được deploy thế nào

- **Mỗi môi trường một Postgres 17 riêng** (`postgres:17-alpine`) trong Docker, không mở port ra ngoài. DB `panelforge`, user `panelforge`, mật khẩu do `bootstrap.sh` sinh ngẫu nhiên vào `.env` (`MAIN_POSTGRES_PASSWORD`, `DEV_POSTGRES_PASSWORD`). Không đổi mật khẩu sau khi volume đã tạo.
- **Schema tạo và nâng cấp tự động lúc API khởi động:** `Program.cs` gọi `db.Database.MigrateAsync()` rồi `MasterDataSeeder.SeedAsync()`. Không có bước migrate riêng, không chạy `db/panelforge_full.sql` trên server.
- **Không seed dữ liệu demo** ngoài môi trường Development (`DevUserSeeder`, `PaymentDemoSeeder`, `DemoPipelineSeeder` chỉ chạy khi `ASPNETCORE_ENVIRONMENT=Development`; server dùng `Staging`). Tài khoản Admin đầu tiên tạo tay: gọi `/api/auth/register` rồi `UPDATE users SET is_email_confirmed = true, role = 'Admin'` qua `psql` (chi tiết ở `deploy/staging/README.md`).

### Rủi ro migration

- Migration lỗi → API mới không khởi động, mà container cũ đã bị thay. `deploy.sh` không rollback.
- Nhiều migration có `DropColumn` / `DropTable` / `Sql(...)` sửa dữ liệu. Trước khi đưa các migration này lên `main`, **bắt buộc backup**:

```bash
cd /opt/panelforge
sudo docker compose exec -T postgres-main pg_dump -U panelforge -Fc panelforge > ~/pg_main_$(date +%F_%H%M).dump
```

- Bản test chạy nhánh `deploy`, thường đi trước `main`. Nếu sau này đổi `DEV_BRANCH` về nhánh cũ hơn, DB `pg_dev` vẫn giữ các migration mới hơn code; khi đó nên xoá hẳn volume `pg_dev` (chỉ bản test) hoặc khôi phục từ dump.

---

## 5. Frontend: Cloudflare Pages

- Project Pages tên `panelforge` (domain `panelforge-dx3.pages.dev`), nối Git với `tkiennt/panelforge-fe`, build `npm run build`, output `dist`: nhánh `main` → production (`panelforge-dx3.pages.dev`), nhánh khác → preview `<nhánh>.panelforge-dx3.pages.dev`.
- URL backend được **nhúng lúc build** từ `VITE_API_URL` / `VITE_APP_URL`. Thiếu biến thì code rơi về `http://localhost:5044` và site không gọi được API.
- **Biến build đặt trong dashboard** (**Settings → Variables and Secrets**), mỗi tab một bộ. Repo FE **không** được có `wrangler.toml`: có file đó thì Cloudflare bỏ qua biến trong dashboard (nguyên nhân FE production từng gọi `localhost`).

| Tab Cloudflare | Áp cho | Copy từ | `VITE_API_URL` |
|---|---|---|---|
| Production | nhánh `main` | `panelforge-fe/.env.production.example` | `https://panelforge.koreacentral.cloudapp.azure.com/api` |
| Preview | `deploy`, `dev`, nhánh khác | `panelforge-fe/.env.staging.example` | `https://panelforge.koreacentral.cloudapp.azure.com:8443/api` |

- `VITE_APP_URL` giống `VITE_API_URL` nhưng bỏ `/api`; 6 biến `VITE_FIREBASE_*` của project `panel-forge-f84db` có sẵn trong 2 file trên.
- Biến được nhúng lúc build: đổi biến xong phải **Retry deployment** bản mới nhất của tab đó.
- `wrangler.toml` đã xoá trên nhánh `deploy` (commit `1c666591`). Nhánh `main` của FE vẫn còn file này nên biến Production trong dashboard chỉ có hiệu lực sau khi promote FE vào `main`.

- Caddy giữ nguyên đường dẫn `/api/hubs/*` khi chuyển tiếp đến API. Web nối `/hubs/<tên>` vào `VITE_API_URL` đã có hậu tố `/api`, nên trình duyệt gửi được cookie `pf_access` có `Path=/api`.
- `public/_redirects` (`/* /index.html 200`) cho SPA routing; `public/_headers` đặt COOP `same-origin-allow-popups` cho đăng nhập Google.
- Chỉ deploy qua Git integration. Workflow `deploy-cloudflare.yml` (trỏ nhầm project `panelforge-fe`) đã xoá trên nhánh `deploy`.
- Môi trường biến chọn ở ô `production` / `preview` trong menu Settings của project, rồi dùng **Import .env** với 2 file mẫu.

### Hợp đồng sự kiện SignalR

| Hub | Route | Sự kiện | Payload | Nơi phát | Nơi nghe |
|---|---|---|---|---|---|
| Production | `/api/hubs/production` | `ChapterChanged` | `{ chapterId, kind }` | API sau khi ghi dữ liệu chương, trang, panel, bóng thoại hoặc ô công việc. Callback AI và job nền cũng phát khi ghi thay đổi của chương. | Lưới việc, màn duyệt Editor, ArtistDesk, LetteringWorkspace và các màn readiness của chương tải lại dữ liệu liên quan. |
| Notifications | `/api/hubs/notifications` | `NotificationsChanged` | Không có payload | `NotificationSignalPublisher` phát tín hiệu cho người dùng có thông báo thay đổi. | `NotificationBell` tải lại từ API thông báo và duy trì polling dự phòng. |
| AI Stream | `/api/hubs/ai-stream` | `StepRecorded` | `{ runId, stepIndex, agent, round, succeeded, runStatus }` | `RecordAgentStepCommand` lưu bước AI rồi gọi `AiStreamPublisher`. | `AiAssistPanel` đọc lại run qua API để cập nhật tiến độ và kết quả bước. |
| AI Stream | `/api/hubs/ai-stream` | `RunStatusChanged` | `{ runId, status, errorCode, errorMessage }` | `AiStreamPublisher` phát từ callback ghi bước AI hoặc job đánh dấu run quá hạn. | `AiAssistPanel` đọc lại run qua API để cập nhật trạng thái. |

Trong `ChapterChanged`, `kind` là tên controller khi có, hoặc `null` với job nền. API gom các thay đổi theo chương và phát sau khi thao tác ghi đã commit.

Trình duyệt xác thực bằng cookie. API kiểm tra `Origin` của kết nối hub theo cấu hình CORS và đóng kết nối khi access token hết hạn. Trước khi phát, API kiểm tra lại phiên và quyền của người nhận. Web đăng ký lại chương hoặc run đang xem và tải lại dữ liệu sau khi nối lại.

---

## 6. Checklist trước khi promote lên `main`

1. Bản test (`deploy`) chạy ổn: API `:8443` trả 200, FE `deploy.panelforge-dx3.pages.dev` đăng nhập và gọi API được.
2. `dotnet build` Release và `npm run typecheck` xanh.
3. Liệt kê migration mới so với `main` (`git diff --name-only origin/main..origin/deploy -- src/PanelForge.Infrastructure/Persistence/Migrations`); có xoá cột/bảng thì backup `pg_main`.
4. Biến tab Production trên Cloudflare đã đặt và nhánh sắp lên `main` không còn `wrangler.toml` (mục 5).
5. Promote theo quy trình nhóm (`dev` → `main` qua `promote_branch.ps1`), theo dõi `journalctl -fu panelforge-deploy`.

---

## 6B. Dự phòng (backup ngoài VM + host dự phòng)

Mọi thứ của BE nằm trên 1 VM, nên có 3 lớp dự phòng (chi tiết và các bước: `PanelForge_FA26SE251/deploy/standby/README.md`):

| Lớp | Cách làm | Khi nào dùng |
|---|---|---|
| A. Backup ngoài VM | `deploy/staging/backup-offsite.sh`, timer `panelforge-backup` 02:00 giờ VN: dump `pg_main` → R2 `panelforge-backup/db/`, khoá Data Protection → `dp/`, ảnh → bucket `panelforge-assets-standby` (cùng khoá object với AssetStorage R2). Giữ 14 ngày. | Luôn chạy; cần biến `R2_*` trong `.env` |
| B. BE dự phòng | Render Blueprint `deploy/standby/render.yaml` (API + AI + Postgres 17, build từ `main`, ảnh đọc từ bucket R2); `deploy/standby/restore.sh db <url>` nạp dump mới nhất | Chỉ tạo khi VM sập |
| C. FE dự phòng | Netlify build `main` theo `panelforge-fe/netlify.toml`, cùng biến `VITE_*`; domain thêm vào Firebase Authorized domains và `MAIN_FE_ORIGIN_2` (CORS) | Khi Cloudflare Pages lỗi, hoặc trỏ sang BE dự phòng |

## 7. Giới hạn đã biết

- VM 4 GB chạy 2 môi trường khá sát RAM; thiếu thì nâng cỡ VM hoặc tạm dừng bản test (`sudo docker compose stop api-dev ai-dev postgres-dev`).
- OpenCV chỉ có native x64: tách khung tranh lỗi nếu chuyển sang VM ARM.
- `FIREBASE_PROJECT_ID` có biến nhưng file key chưa mount; SMTP cần Gmail App Password để gửi OTP.
