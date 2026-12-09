---
id: TASK-66.1
title: '[Reader] Giữ trang công khai cho khách và quay lại đúng trang sau đăng nhập'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-09T05:29:58Z'
updated_date: '2026-12-09T05:30:15Z'
labels:
  - security
  - fe
  - be
  - reader
dependencies: []
modified_files:
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/API/PublicReaderEndpointContractTests.cs
  - >-
    PanelForge_FA26SE251/test/PanelForge.UnitTests/Integration/Http/HttpPipelineTests.cs
  - panelforge-fe/src/App.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/app/routes.public.test.tsx
  - panelforge-fe/src/roles/guest/redirectTarget.ts
  - panelforge-fe/src/roles/guest/views/AuthLayout.tsx
  - panelforge-fe/src/roles/guest/views/AuthLayout.redirect.test.tsx
  - panelforge-fe/src/roles/guest/views/LoginPage.tsx
  - panelforge-fe/src/roles/guest/views/RegisterPage.tsx
parent_task_id: TASK-66
priority: high
type: bug
ordinal: 432000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 09/12: sau đợt siết quyền BE (TASK-63, TASK-66 nhóm 1) cần chắc khách chưa đăng nhập vẫn biết Studio nào đang bán truyện và bán gói gì (BR-24), và Reader đăng nhập xong dùng được chức năng trả phí. Rà chạy thật bằng trình duyệt chưa đăng nhập: catalog, "Truyện theo Studio", series, chương miễn phí, bảng giá gói Studio đều mở được; API riêng tư vẫn 401. Phát hiện 2 lỗi FE: đăng nhập từ /login?redirect=… luôn rơi về /catalog (mất trang đang đọc, redirect không được kiểm), và đăng xuất ở trang riêng tư (Hồ sơ, Ví) bật hộp đăng nhập của chính trang đó vì React Router v7 đổi URL trong transition.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Khách chưa đăng nhập mở được /, /catalog, /catalog/pricing, /catalog/series/<id>, chương miễn phí và link preview có token
- [x] #2 API catalog (series, chi tiết, ảnh bìa, ảnh trang, gói Studio, ngôn ngữ) trả 200 khi chưa đăng nhập, kể cả khi còn cookie phiên hỏng
- [x] #3 Ví, thư viện, nạp tiền, mở khoá chương, mua gói và chấm điểm vẫn trả 401 khi chưa đăng nhập
- [x] #4 Reader đăng nhập từ /login?redirect=<trang nội bộ> quay về đúng trang đó; đích //host hoặc /\host bị bỏ
- [x] #5 Đăng xuất ở trang riêng tư về trang chủ, không bật hộp đăng nhập; sau đó khách vào trang riêng tư vẫn được mời đăng nhập
- [x] #6 Test BE khóa danh sách endpoint phải công khai và phải cần đăng nhập; test FE cho route công khai, PrivateRoute và redirect sau đăng nhập
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merge local trungkien, chưa push: FE ab44d2e9 (fix 17445506), BE cd11af3f (test 81e08e88).

FE: AuthLayout chuyển ?redirect đã kiểm (chỉ đường dẫn nội bộ, helper roles/guest/redirectTarget.ts, dùng cả ở LoginPage/RegisterPage) cho handler đăng nhập của App; đã đăng nhập mà mở /login?redirect=… cũng đi tiếp tới trang đó. Đăng xuất bật cờ SignedOutByUserContext để PrivateRoute về trang chủ thay vì /login?redirect=<trang cũ>; cờ tự xoá khi đã ở /.

BE: không đổi code chạy. PublicReaderEndpointContractTests giữ các endpoint trang công khai luôn [AllowAnonymous] và Ví/thư viện/mở khoá/mua gói/chấm điểm luôn [Authorize]; HttpPipelineTests thêm catalog 200 với cookie pf_access hỏng và endpoint riêng trả 401.

Test: BE 319 pass (Catalog, Auth, API). FE routes.public + AuthLayout.redirect + AuthLayout + readerAccount xanh; i18n:check đạt. Đã kiểm lại trên app chạy bằng Playwright. 2 test HTTP mới chưa chạy được do Postgres cục bộ sai mật khẩu (28P01), đã kiểm tương đương bằng curl.

Chưa làm: luồng mở khoá chương trả phí chưa thử tay vì seed không có chương trả phí nào có trang (TASK-66.2). Smoke test T7 đã ghi vào TASK-67.
<!-- SECTION:FINAL_SUMMARY:END -->
