---
id: TASK-77.10
title: >-
  [Màn 4 cấp] CUX-10. [BE] Seed dev không còn chương Đang sản xuất với kịch bản
  bản nháp
status: Done
assignee:
  - cux-seed
created_date: '2026-12-10T09:10:44Z'
updated_date: '2026-12-11T06:28:36Z'
labels:
  - be
  - seed
dependencies: []
parent_task_id: TASK-77
priority: low
type: chore
ordinal: 478000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Seed dev có trạng thái không thể đạt qua Gate 1, làm lẫn kết quả kiểm UI. One Piece Ch.1, Ch.3, Ch.4 đang `InProduction` nhưng kịch bản vẫn `Draft`, Writer còn mở bàn viết sửa được, và Tổng quan series ghi "Sản xuất" cạnh "Kịch bản cần viết". Tiêu đề chương seed lặp số chương ("Chương 3: Hải Trình…" trên chương số 3), có chữ không dấu ("Chuong 1: Neo Tokyo Khoi Dau"). Ngoài ra ba tài khoản seed không có ô nào ở trạng thái Cần sửa, nên chưa kiểm được luồng trả sửa theo khung trên màn người đóng góp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Không chương seed nào ở InProduction mà kịch bản chưa Frozen
- [x] #2 Tiêu đề chương seed không lặp số chương và có dấu tiếng Việt
- [x] #3 Mỗi tài khoản seed artist và letterer có ít nhất một ô Cần sửa có yêu cầu sửa theo khung
- [x] #4 Seed chạy lại trên DB trống không lỗi
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11 (cux-seed): nhánh `feature/cux-seed-be` commit f4946ff9, CHƯA merge, chờ Orchestrator.
- Thêm `DemoProductionSeeder` (KomaForge Studio, series "Hải Đăng Cuối Bãi"): Ch.1 "Ngọn Đèn Tắt" có 2 trang × 2 khung, 4 dòng kịch bản, ScriptVersion v1 đã nộp, rồi `StartProduction` → Frozen, sau đó mới sinh lưới ô. Ch.2 "Người Gác Đèn" PreProduction, kịch bản Draft cho Writer. Artist: ô Pencil trang 2 Cần sửa, yêu cầu sửa lớp tranh ở khung 1. Letterer: ô Letter trang 1 Cần sửa, yêu cầu sửa lớp chữ ở khung 2. Mọi chuyển trạng thái đi qua Domain.
- Gọi từ `DemoComicSeeder.SeedAsync` trước điểm thoát sớm, vì không được sửa `Program.cs`.
- Test `Application/TaskGrid/DemoProductionSeederTests` chạy đúng thứ tự seed của Program.cs trên DB InMemory trống (5/5 xanh). Test trực tiếp của module assignment: 148/148 xanh.
- Phát hiện: chương One Piece/Naruto lệch (InProduction + Draft/InReview, tiêu đề "Chuong 1: Neo Tokyo Khoi Dau", "Chương 3: …") nằm ở studio Toei Animation trong DB local. Dữ liệu này nhập tay, không do seeder hay script nào trong repo tạo; Domain hiện đã chặn `StartProduction` khi kịch bản chưa InReview. Chưa sửa các dòng này vì phạm vi không cho ghi DB.

2026-12-11: Kiên chốt không xử lý dữ liệu cũ trong DB local (One Piece/Naruto ở Toei Animation). Phạm vi chỉ là seed code.

2026-12-11: Orchestrator OK merge. Merge `--no-ff` vào `trungkien` BE: a2645973 (gồm f4946ff9). Build API ra thư mục riêng xanh; build solution tại chỗ chỉ vướng khoá DLL do API dev đang chạy (PID 10664), không có lỗi compile.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Seed dev có bộ truyện đang sản xuất đi đúng Gate 1: `DemoProductionSeeder` (KomaForge Studio, "Hải Đăng Cuối Bãi"). Ch.1 nộp ScriptVersion rồi StartProduction → Frozen trước khi sinh lưới; Ch.2 tiền sản xuất, kịch bản nháp. Artist có ô Pencil trang 2 và Letterer có ô Letter trang 1 ở trạng thái Cần sửa, mỗi ô một ChangeRequest mở theo khung. Tiêu đề chương có dấu, không lặp số chương. Gọi từ `DemoComicSeeder` (không sửa Program.cs). Test `DemoProductionSeederTests` chạy thứ tự seed của Program.cs trên DB trống: 5/5 xanh; module assignment 148/148. Merge a2645973 trên `trungkien`. Dữ liệu nhập tay cũ trong DB local nằm ngoài phạm vi theo quyết định của Kiên.
<!-- SECTION:FINAL_SUMMARY:END -->
