---
id: TASK-67
title: '[Deploy] Xử lý checklist trước deploy 09/12 với DB mới'
status: To Do
assignee: []
created_date: '2026-12-09T03:31:08Z'
updated_date: '2026-12-09T05:16:34Z'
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
<!-- SECTION:NOTES:END -->
