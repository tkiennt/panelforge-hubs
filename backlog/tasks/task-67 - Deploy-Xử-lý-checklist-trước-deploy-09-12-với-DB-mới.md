---
id: TASK-67
title: '[Deploy] Xử lý checklist trước deploy 09/12 với DB mới'
status: In Progress
assignee: []
created_date: '2026-12-09T03:31:08Z'
updated_date: '2026-12-11T08:58:10Z'
labels:
  - deploy
  - be
  - fe
  - ops
dependencies: []
references:
  - TASK-61
  - TASK-63
  - TASK-64
  - TASK-66
  - TASK-58
  - PanelForge_FA26SE251/deploy/staging/README.md
documentation:
  - docs/tracking/PRE_DEPLOY_CHECKLIST_2026-12-09.md
  - docs/standards/GIT_BRANCHING_AND_PROMOTION_MODEL.md
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
priority: high
type: task
ordinal: 429000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên (09/12) muốn deploy bản trungkien gồm tuyến AI chính/dự phòng (TASK-61), sửa IDOR (TASK-63), gói Studio (OPS-43) và tài khoản ngân hàng Studio (Q52/OPS-44), dùng DB mới thay DB cũ. Phiên rà soát chỉ đọc ngày 09/12 đã lập checklist ở docs/tracking/PRE_DEPLOY_CHECKLIST_2026-12-09.md, chia theo mức Chặn deploy / Nên làm / Theo dõi, kèm thứ tự deploy đề xuất. Mục Chặn: BE thư mục làm việc build đỏ do WIP STAT chưa commit; nhánh deploy có commit trungkien chưa có; commit Q52 chưa push; chuỗi 184 migration chưa chạy thử trên DB trống; bỏ DB cũ cần backup và xác nhận; DB mới chưa có Admin nên gói Studio chưa được seed; AI trả AI_NOT_CONFIGURED tới khi Admin đặt tuyến; tài khoản nhận tiền nền tảng còn là tài khoản giả.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi mục Chặn (C1–C8) trong checklist đã xử lý hoặc Kiên ghi rõ chấp nhận rủi ro
- [ ] #2 Chuỗi migration chạy hết trên Postgres 17 trống trước khi deploy
- [ ] #3 DB cũ có bản pg_dump đã kiểm mở được trước khi bỏ
- [ ] #4 Sau deploy có Admin, 6 gói Studio, tài khoản nhận tiền nền tảng thật và tuyến AI Chữ/Ảnh/Dịch
- [ ] #5 Kết quả smoke test T1–T6 ghi vào task
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
09/12 (phiên public-routes) thêm smoke test T7 Đường dẫn công khai, chạy sau deploy bằng trình duyệt chưa đăng nhập: (a) /catalog, /catalog/pricing, /catalog/series/<id>, chương miễn phí /catalog/read/<id> mở được, mạng chỉ có 401 ở /api/Auth/me và /api/Auth/refresh (dò phiên, bình thường); (b) /api/catalog/series và /api/catalog/studio-plans trả 200 cả khi mang cookie pf_access hỏng; (c) /api/wallet/me, /api/users/me/library trả 401; (d) Reader đăng nhập từ /login?redirect=<trang chương> quay lại đúng trang chương; (e) Reader đăng xuất ở /catalog/profile về trang chủ, không bật hộp đăng nhập. Dữ liệu demo chưa có chương trả phí nào có trang vẽ (Mặc Kiếm Lục chương 2 có giá 10.000đ nhưng 0 trang) nên luồng mở khoá chương chưa thử được bằng tay trên seed.

11/12 (cux-seed, theo Orchestrator đợt 2): rà lại chỉ đọc, chi tiết ở checklist §6 "Rà lại 2026-12-11".
- C1, C2 đã xử lý. `origin/deploy` nằm trọn trong `trungkien` ở cả BE (388 commit lệch, 0 ngược) và FE (1323 lệch, 0 ngược). Thư mục làm việc BE chỉ còn `Program.cs` (lệnh seed-admin-demo, ghi "TẠM, không commit").
- C3 đã xử lý (Q52 đã push, rồi bị gỡ bằng `RemoveStudioBankAccounts`). Mới: BE local hơn origin 6 commit; FE local hơn 45 nhưng thiếu 2 commit MinhTHB `ffd085c6`, `5b1df83a` trên origin/trungkien.
- C4 còn chặn: 197 migration, cần thêm 64 so với `deploy` (133). **AC #2: chưa chạy thử, Kiên chưa cho.** Đã ghi kế hoạch và lệnh ở checklist §6.5.
- C5, C8 cần Kiên. C6, C7 làm sau deploy (code không đổi).
- Migration có xoá hoặc đổi dữ liệu: #52–#62 (xoá scenes, assignments/submissions/stage_progress, studio_bank_accounts, bảng cấu hình theo series…), `SplitAiImageAndShareTokenPool` đặt AI ảnh mọi Series về Off, `FixSeriesReleaseLanguages` ghi đè. Với DB mới thì vô hại.
- Sắp có: TASK-81 (AIU-12) thêm migration xoá bảng và cột dịch, chưa merge. `origin/dev` có `AddChapterViewsViewedAtIndex` (chỉ index) và catalog ranking mà `trungkien` chưa có.
- Build BE `trungkien` a2645973 từ archive sạch: 0 lỗi, 35 cảnh báo.

Kiên chốt ngày 2026-12-11:
- AC #2: không cho chạy thử migration trên DB tạm local.
- TASK-81 (AIU) merge TRƯỚC deploy, nên bản deploy có thêm migration xoá bảng và cột dịch.
- Kéo origin/dev (catalog ranking của MinhTHB, có index `AddChapterViewsViewedAtIndex`) và origin/trungkien về trước deploy.
- TASK-85 làm sau deploy.
- C8 (tài khoản nhận tiền nền tảng): Orchestrator đề xuất Admin khai ở trang Tài khoản ngân hàng ngay sau deploy, trước khi mở nạp tiền. Giá trị trong DB được ưu tiên hơn `SePay:DefaultBank`. Phải kiểm trang `PaymentSettings` chạy được, vì test của trang này đang đỏ sẵn.

## Cổng FE 2026-12-11

Worktree `panelforge-agent-fe-release-gate` (nhánh `feature/fe-release-gate-fe`, từ `trungkien` @ `2e96d9c3`). Dừng theo yêu cầu Kiên. Không sửa gì, không có commit. Worktree giữ nguyên.

Đã chạy:
- `typecheck`: 0 lỗi.
- `lint`: 811 lỗi, 55 cảnh báo, chủ yếu prettier và luật VHC-08 (`bg-studio-paper-warm`, `text-studio-ink-faint`). `vite build` không chạy lint nên các lỗi này không chặn build. Để sau deploy.
- `i18n:check`: parity 100%, không có vi phạm cứng mới.
- `build` (vite production): XANH, 1m18s. Chunk lớn nhất: `index` 2,893 kB (gzip 836 kB), `ScriptEditorView` 672 kB (gzip 203 kB), `CartesianChart` 363 kB. Chỉ có cảnh báo chunk >500 kB.
- Test module `auth` (đang chạy dở thì dừng): đỏ ở `ResourcesView.test` (6/10), `PaymentSettings.test` (1/3), `EmailSettingsView.test` (1/6, chưa xem).

Chưa chạy: hết module `auth`; các module `assignment`, `review`, `release`, `reader`. Ghi chú: `run_module_tests.ps1` luôn chạy trong checkout chính, nên ở worktree phải lấy danh sách test bằng `-DryRun` rồi gọi `npx vitest run` trực tiếp.

Phân loại đỏ:
- `PaymentSettings.test` ca "filters packages, validates dates and pages through all orders": test cũ, không chặn deploy. Ca này render `AdminSalesView`, mà view đó giờ dùng `useSearchParams` nên cần `MemoryRouter`. Hai ca của trang tài khoản nhận tiền (hiện tài khoản, bắt số TK hợp lệ + mã 2FA trước khi lưu) đều xanh.
- `ResourcesView.test` 6 ca: test cũ theo UI, nhưng lộ ra một lỗ chức năng. Commit `5f07422e` (2026-12-10, "rebuild Admin routes") đã bỏ tab Yêu cầu và nút Cấu hình khỏi Tài nguyên. Từ đó không màn Admin nào gọi `quotaService.updateResources`, `approveRequest` hay `rejectRequest`. `ConfigureStudioModal` và `ResourceRequestsPanel` vẫn còn trong code nhưng không được gắn ở đâu. Producer vẫn gửi được yêu cầu tăng hạn mức (`QuotaIncreaseRequestModal`), nhưng Admin không duyệt được và không chỉnh được hạn mức Studio. Cần Kiên quyết: gắn lại 2 panel đó, hay bỏ luồng yêu cầu tăng hạn mức (thay bằng gói tài nguyên trả phí).

### Smoke local 2026-12-11 (lane-reader, DỪNG giữa chừng theo lệnh Kiên)
App local: FE :3000 (checkout `trungkien`), API :5044, tài khoản seed `@panelforge.com`. Không dùng Admin, không sửa code.

**Đạt**
- T2 (gói Studio):
  - `/catalog/studio-plans` trả 6 gói: 3 gói mở Studio, 3 gói mua thêm.
  - Gói Miễn phí: lần 1 trả 200, lần 2 trả 409 `ALREADY_OWNED`. Producer seed nhận lại cũng 409.
  - Studio thứ 2 trên gói Miễn phí trả 409 `STUDIO_LIMIT_REACHED`.
  - Gói mua thêm khi chưa có quyền trả 403. Khi có quyền nhưng Ví 0đ thì trả 400 kèm số tiền thiếu.
  - Bảng giá khi chưa đăng nhập chỉ hiện 3 gói mở Studio.
  - Tài khoản dùng thử là `moderator@`, có tạo 'Smoke Studio 1' trên DB local.
- T4 (IDOR):
  - Thành viên Pending không lộ email, số điện thoại cho người không phải Producer.
  - Phiên của thành viên Pending không nằm trong danh sách phiên studio. Producer thu hồi phiên của họ thì nhận 403.
  - Writer, Editor, Publisher gọi `/sessions` đều nhận 403.
  - `Referrer-Policy: strict-origin-when-cross-origin` có ở index.html và nginx.conf.
  - Đã gỡ thành viên thử khỏi Smoke Studio.
- T5 (image bomb): avatar PNG khai 12000×12000 trả 400 'tối đa 100 megapixel', API vẫn chạy.
- T7 (đường dẫn công khai) đạt cả (a) đến (e):
  - (a) Khách mở được `/catalog`, bảng giá, trang series và chương miễn phí.
  - (b) `catalog/series` và `studio-plans` trả 200 khi cookie `pf_access` hỏng.
  - (c) `wallet/me` và `users/me/library` trả 401 với khách.
  - (d) Reader đăng nhập từ `/login?redirect=<chương>` quay lại đúng chương.
  - (e) Đăng xuất ở `/catalog/profile` về `/`, không bật hộp đăng nhập.

**Lỗi (đều mức Sau deploy, không có lỗi Chặn deploy)**
- T6-1: thông báo Producer và Artist hiện 'Hạn 2026-12-09 16:59 UTC · lô <GUID>', tức mã nội bộ, GUID và giờ UTC thô.
- T6-2: thông báo mời Studio ghi '(Member)', mã vai trò tiếng Anh.
- T6-3: tổng quan series phần 'Tiến độ công đoạn' hiện tên công đoạn thô tiếng Anh (Pencil, Ink, Letter, Review, Approved), trong khi màn Sản xuất chương đã dịch (Phác thảo, Đi nét, Đặt chữ).
- T6-4: màn Sản xuất chương có '2 trang · Hạn' với nhãn Hạn trống khi chương chưa đặt hạn.
- T6-5: menu Producer có nhãn 'Nhân sự: trạng thái'.
- Đăng ký tài khoản mới ở local trả 503 `EMAIL_DELIVERY_FAILED` vì chưa có SMTP. Đây là cấu hình môi trường, cần SMTP trên bản deploy (bước 7 của checklist).
- Dev server :3000 rất chậm: mỗi lần tải lại 30–40 giây vì HMR liên tục. Lỗi môi trường local, không phải lỗi app.

**T6 đã quét, không thấy lỗi**: tổng quan Producer, Bảng việc, Bible (series trống), tổng quan Editor, Hàng chờ duyệt, tổng quan Publisher. Các chuỗi ' / ' thấy được đều là phân số hoặc tên thể loại trong seed.

**Chưa chạy**
- T1 (AI dự phòng): cần Admin làm hỏng key. Local đã có tuyến Text, primary OpenAI `gpt-4.1-mini`.
- T2: mua gói 50k/100k qua VietQR rồi webhook SePay chưa thử.
- T3: không còn áp dụng. Commit `3eac3db3` đã bỏ tài khoản ngân hàng Studio, chỉ giữ tài khoản nhận tiền nền tảng.
- T4: lỗi cast revision với entryId của series khác chưa thử tay (đã có test BE). `?assignee=me` đang kiểm dở: với Producer không có việc, URL giữ `assignee=me` nhưng bộ lọc hiện 'Tất cả mọi người'. Chưa kết luận, mới dừng ở Artist.
- T5: Firebase chỉ bật Google, phải kiểm trên console Firebase.
- T6: màn duyệt của Editor có dữ liệu (local không có mục chờ duyệt).

Orchestrator ghi lúc tạm dừng 2026-12-11. Cux-seed bị ngắt giữa lượt nên chưa tự ghi được việc sync-remote.
- Worktree `panelforge-agent-sync-remote` có 2 nhánh. Cả hai CHƯA audit và CHƯA merge vào trungkien:
  - BE `feature/sync-remote-be` ở `94cb0fab`, đã gộp origin/trungkien và origin/dev.
  - FE `feature/sync-remote-fe` ở `7b582c13`: `ce675c4e` là sync origin/trungkien, gồm 2 commit MinhTHB; `7b582c13` là sync origin/dev catalog ranking.
- Nhánh BE sync tách từ `a2645973`, TRƯỚC khi aiu merge BE `08a9c99c`. Khi khởi động lại phải kéo trungkien vào nhánh sync rồi chạy lại build, `migrations list` và tsc.
- Danh sách migration ở §6 cần cập nhật. Thêm `AddSeriesAiEnabled`, `RemoveTranslationRouteAndQuota` (xoá dữ liệu dịch, xem TASK-81) và `AddChapterViewsViewedAtIndex` từ origin/dev.
- Cổng FE do aih chạy, xem mục "Cổng FE 2026-12-11": typecheck và build production đạt; test module dừng giữa chừng ở auth. Worktree `panelforge-agent-fe-release-gate` vẫn giữ.
- Lưu ý: worktree `panelforge-agent-sepay` (BE) còn file sửa chưa commit từ một làn cũ. Orchestrator không đụng tới.

Ghi của Orchestrator ngày 2026-12-11, khi làm lại theo thứ tự chặn deploy:

1. Audit phần gộp AI ở BE (`08a9c99c`): ĐẠT.
   - Đã đọc 42 file thay đổi.
   - Migration `AddSeriesAiEnabled`: thêm cột bool, mặc định true.
   - Migration `RemoveTranslationRouteAndQuota`:
     - DELETE và UPDATE trên cột varchar `capability` / `resource_type`. Kiểu cột khớp chuỗi trong SQL.
     - `ai_usage_records` không có khoá unique theo capability, nên UPDATE không đụng ràng buộc.
     - Có Down dựng lại bảng và cột. Dữ liệu đã xoá thì không lấy lại được.
   - Build từ archive sạch: 0 lỗi.
2. Kéo remote về `trungkien`: ĐÃ MERGE (fast-forward, không push).
   - Kéo `trungkien` vào 2 nhánh sync, rồi fast-forward `trungkien` lên chúng.
   - BE `8b94e4c3`: catalog ranking, migration `AddChapterViewsViewedAtIndex`. Snapshot gộp có cả index lẫn `ai_enabled`.
   - FE `7b582c13`: 2 commit Bible của MinhTHB.
   - Kiểm tra:
     - BE build: 0 lỗi.
     - Test BE lọc theo ai, quota, series, translation, catalog ranking, ratchet: 336/337. Ca đỏ `UnpublishedTranslationEdition_…` có sẵn từ trước.
     - FE typecheck: sạch. Test Bible: 83/83.
   - Hiện không còn commit nào trên origin/trungkien hay origin/dev mà `trungkien` chưa có.
   - `Program.cs` (lệnh `seed-admin-demo` tạm) vẫn để ngoài commit.
3. Test FE theo module auth, assignment, review, release, reader: đang chạy.

Kết quả bước 3, chạy test FE trên `trungkien` `7b582c13` (đã gồm phần gộp AI và code kéo từ remote):
- assignment: 364/364.
- review: 307/307.
- release: 55/55.
- reader: 91/91.
- auth: 166/174. Có 8 ca đỏ, đều là lỗi đã biết, không chặn deploy:
  - `ResourcesView`: 6 ca, chờ Kiên quyết luồng duyệt tăng hạn mức.
  - `PaymentSettings`: 1 ca, test cũ thiếu `MemoryRouter`.
  - `EmailSettingsView`: 1 ca. Câu "1 thư lỗi trong 24 giờ" hiện 2 lần, ở dòng phụ đầu trang và ở badge, nên `getByText` tìm ra 2 chỗ. Lỗi do test cũ cộng một chỗ UI bị lặp, để sau deploy.

Deploy bản test ngày 2026-12-11 (Orchestrator, Kiên yêu cầu "chỉ add migration, seed để kế hoạch sau"):
- Trước deploy đã backup pg_dev: `/opt/panelforge/backups/pg_dev_before_aiu_20261211T0818Z.dump`, `pg_restore` đọc được 87 bảng. Đã tắt `Seed__Demo` ("false") trong `docker-compose.yml` trên VM; bản compose cũ lưu trong `backups/`.
- Đã push `trungkien` → `deploy`: BE `8b94e4c3`, FE `7b582c13`.
- Kết quả: pg_dev lên từ 133 tới 200 migration, cái cuối là `20261211060340_RemoveTranslationRouteAndQuota`. Bảng `series` có cột `ai_enabled`, bảng `translation_usage_ledger` đã bị xoá. `StudioPlanCatalogSeeder` thêm 6 gói. API đã lên. `/api/catalog/series` và `/api/catalog/studio-plans` đều trả 200.
- Còn phải làm sau deploy: `ai_routes` đang trống, nên AI trả chưa cấu hình cho tới khi Admin đặt tuyến. `SePay:DefaultBank` vẫn là tài khoản giả 0123456789 (C8). Chưa chạy smoke T1–T7 trên bản deploy. FE trên Cloudflare Pages chưa kiểm.

## Deploy ngày 2026-12-11 (Orchestrator)

**Bản test (:8443, `pg_dev`)**
- Push `trungkien` lên `deploy`. VM chạy migration từ 133 lên 200.
- `Seed__Demo` trên VM đã tắt theo lệnh Kiên. Bản compose cũ lưu ở `backups/`.
- Sự cố:
  - `deploy.sh` kiểm sức khoẻ qua `/swagger/v1/swagger.json`. Swagger đã tắt ngoài Development nên URL này trả 404.
  - Script rollback về image cũ, image cũ chạy trên DB mới nên báo lỗi `scene_id does not exist`.
- Sửa:
  - BE commit `2d8415ca` đổi probe sang `/api/catalog/studio-plans`.
  - Vá cùng thay đổi vào `/opt/panelforge/deploy.sh` trên VM. Bản cũ lưu ở `backups/deploy.sh.before-health-fix`.
  - Deploy lại: OK `deploy@2d8415c`, không còn exception.
- Backup DB: `backups/pg_dev_before_aiu_20261211T0818Z.dump` và các bản `dev-*.dump` do script tự tạo.

**Bản chính (:443, `pg_main`)** — Kiên cho phép promote và chấp nhận mất dữ liệu cũ.
- Đẩy `trungkien` lên `dev` (fast-forward): BE `2d8415ca`, FE `3f506d54`.
- Merge `dev` vào `main` trong worktree tạm:
  - BE `7aee4a5d`: giải conflict README standby, giữ bản của dev.
  - FE `56a28c2b`.
  - Code giống hệt `dev`.
- BE push lên `main` bằng `PANELFORGE_ALLOW_PROTECTED_PUSH`, theo lệnh Kiên.
- VM: OK `main@7aee4a5`. Migration từ 98 lên 200. Seeder tự thêm các gói Studio. Backup tại `backups/main-20261211T085711Z.dump`.
- `/api/catalog/series` và `/api/catalog/studio-plans` trả 200.
- Còn cảnh báo `SePay:DefaultBank` vẫn là tài khoản giả (C8).

**Còn lại**
- Seed dữ liệu: Kiên đang lên kế hoạch riêng.
- Cả hai môi trường: tạo Admin, khai tài khoản nhận tiền nền tảng thật, đặt tuyến AI, cấu hình SMTP.
- Smoke test T1 đến T7 trên bản đã deploy.
<!-- SECTION:NOTES:END -->
