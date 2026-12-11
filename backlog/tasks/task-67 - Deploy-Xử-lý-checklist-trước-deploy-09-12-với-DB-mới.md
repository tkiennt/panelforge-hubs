---
id: TASK-67
title: '[Deploy] Xử lý checklist trước deploy 09/12 với DB mới'
status: To Do
assignee: []
created_date: '2026-12-09T03:31:08Z'
updated_date: '2026-12-11T07:32:36Z'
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
<!-- SECTION:NOTES:END -->
