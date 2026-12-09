---
id: TASK-74
title: '[Phân cảnh] Khoá bố cục theo kịch bản sau Gate 1, tự tính thứ tự đọc, gỡ Scene'
status: Done
assignee: []
created_date: '2026-12-09T06:41:43Z'
updated_date: '2026-12-09T15:45:38Z'
labels:
  - script
  - artwork
  - review
dependencies: []
references:
  - TASK-72
documentation:
  - panelforge-hub/docs/spec/CHAPTER_AND_SCRIPT_SPECIFICATION.md
  - panelforge-hub/docs/note/plans/01_SCRIPT_PLAN.md
  - panelforge-hub/docs/note/plans/04_ARTWORK_PLAN.md
priority: high
type: feature
ordinal: 439000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà soát TASK-72 tìm ra 9 điểm lệch nghiệp vụ trong luồng kịch bản và bố cục. Kiên đã chốt ngày 2026-12-09:
- Kịch bản định sẵn Trang → Khung → Dòng; từ Gate 1 (Producer bấm Bắt đầu sản xuất) Artist chỉ vẽ theo kịch bản.
- Không ai đổi thứ tự trang, gắn dòng vào khung hay đổi số khung sau Gate 1; trước Gate 1 Artist không được làm bố cục.
- Pencil đã được Editor duyệt chỉ Editor/Producer mở lại, có lý do.
- Thứ tự đọc chỉ do hệ thống tự tính theo 2 loại manga/comic, Artist không chỉnh tay; làm lại Pencil vẫn phải tải ảnh mới.
- Cổng nộp Pencil xét theo trang; FE không tự thêm luật chặn.
- Gỡ hẳn Scene khỏi BE, FE và DB (migration xoá bảng, cột), giữ lịch sử bằng cách chuyển liên kết sang chương.
Mỗi giai đoạn là một task con.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các task con GĐ1–GĐ5 đều Done và đã gộp local vào trungkien
- [x] #2 Spec và plan ở hub ghi lại các quyết định ngày 2026-12-09
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cả 5 giai đoạn đã xong và gộp local vào trungkien, chưa push.
- GĐ1: BE e0fb251b (sửa fixture test 113065bb), FE 15392060.
- GĐ2: BE 234aac24, FE 1570129d, mobile d8b2225.
- GĐ3: BE 26039ebf, FE 015926f9.
- GĐ4: BE 7a6ffbba, FE 0b913174. Migration 20261209090904_RemoveScenesMoveToChapter chưa chạy trên DB local và VM; migration này không hoàn tác được.
- GĐ5: FE 017fc7ab.
Spec đã ghi các quyết định ngày 2026-12-09: bỏ D2, đóng D13, tách hướng đọc khỏi kiểu hiển thị.
<!-- SECTION:FINAL_SUMMARY:END -->
