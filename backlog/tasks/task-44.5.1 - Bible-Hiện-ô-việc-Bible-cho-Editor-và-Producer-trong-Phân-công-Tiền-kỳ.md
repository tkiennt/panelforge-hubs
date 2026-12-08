---
id: TASK-44.5.1
title: '[Bible] Hiện ô việc Bible cho Editor và Producer trong Phân công Tiền kỳ'
status: Done
assignee: []
created_date: '2026-12-07T04:48:00Z'
updated_date: '2026-12-07T07:07:33Z'
labels:
  - bible
  - task-board
  - qa
dependencies: []
parent_task_id: TASK-44.5
priority: medium
type: bug
ordinal: 377000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
QA local TASK-44.5, One Piece chương 2, mục QA BWC 2F6B512D. Trong các bước nháp, nộp, trả sửa và nộp lại, /bible/work-cells?mine=false trả ô của mục và một GateBlock của chương cho cả Editor lẫn Producer; readiness cũng trả 1 blocker Bible. Mở Bảng việc series bằng hai vai này chuyển sang Sản xuất chương, tab Phân công của chương Tiền kỳ, nhưng màn không hiển thị thẻ Bible hay GateBlock. Vì vậy Editor có một ô Chờ khóa Canon ở badge và Việc của tôi mà không thể xem hoặc mở từ Bảng việc tương ứng. Producer thấy 1 mục chưa xác nhận ở Tiền kỳ nhưng không có thẻ để mở chương từ Bảng việc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Editor thấy ô Chờ khóa Canon và mở đúng mục/bản từ Bảng việc của chương Tiền kỳ.
- [x] #2 Producer thấy GateBlock chỉ đọc, số mục chặn khớp Tiền kỳ, và mở đúng chương.
- [x] #3 Sau khi khóa Canon, ô Chờ khóa và GateBlock của fixture biến mất trên các bề mặt liên quan.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Hiện thẻ Bible chỉ đọc cùng lưới Phân công Tiền kỳ và kiểm tra đích mở, số blocker, dữ liệu sau khóa.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 FE 9d43861e (studio, chưa push): ChapterBibleWorkCards hiện ô việc Bible của chương và GateBlock chỉ đọc phía trên lưới Phân công Tiền kỳ cho Editor (GateBlock mở tab Kịch bản/Bible) và Producer (mở tab Tiền kỳ). Sửa lỗi lint Date.now trong render và test chờ cache cập nhật bất đồng bộ. tsc, eslint và 195 test liên quan qua. Còn lại: đối chiếu bằng trình duyệt trên fixture QA ở trạng thái chờ khóa (AC #1–#3).

2026-12-07 QA trình duyệt trên fixture mới (code trungkien đã có 9d43861e; sandbox tsk-44, API :5244, FE :5274). One Piece Ch.90 'QA BWC 44' a2f4eea6-ebab-4cf7-ba04-c894b60fea90 (Tiền kỳ, hạn 2027-01-15), mục 'QA BWC 44' 1a2f3b6e-bfea-42fa-9433-4ba8d1c97dd0, bản mặc định fdceee2d-6c89-400c-966c-a9ee1f048211.
- Producer, Phân công Ch.90: thẻ ArtistDesign và GateBlock 'Chặn Gate 1 · 1 mục', không có nút gán; bấm GateBlock mở production?chapter=a2f4…&tab=pre, Tiền kỳ ghi 1 mục chưa xác nhận (AC #2).
- Editor sau khi Artist nộp: Phân công Ch.90 có thẻ EditorLock 'Việc của bạn' và GateBlock; sidebar Việc của tôi 2 = Series Bible 2 = API mine 2. Bấm EditorLock mở Bible đúng mục QA BWC 44 và bản fdceee2d (dạng redirect cũ ?entry&rev); 'Mở hồ sơ' vào workbench=…&revisionId=fdceee2d 'Đã nộp · Chờ duyệt' có nút 'Xác nhận thiết kế và khóa làm bản chuẩn' (AC #1).
- Trả sửa → nộp lại → khóa bằng event cũ b21d7489… nhận 409 → khóa event mới bbc2fdf5… 200. Sau khóa: ô của mục và GateBlock Ch.90 biến mất, readiness 0 blocker Bible, Artist 3/Editor 1/Writer 0/Producer 0 và mine = /me/work cả bốn vai; Tổng quan Artist còn 3 hàng = badge 3, không còn GateBlock (AC #3).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Thẻ Bible của chương (ô việc Bible và GateBlock chỉ đọc) hiện phía trên lưới Phân công Tiền kỳ cho Editor và Producer (FE 9d43861e, đã có trên trungkien). QA trình duyệt ngày 2026-12-07 trên fixture One Piece Ch.90 'QA BWC 44':
- Editor mở đúng mục và bản từ thẻ EditorLock, rồi khóa được trong workbench.
- Producer thấy GateBlock '1 mục' khớp Tiền kỳ, và thẻ mở đúng tab Tiền kỳ của chương.
- Sau khi khóa Canon, cả hai thẻ biến mất và số đếm về khớp nhau.

Còn lưu ý: thẻ EditorLock mở màn Bible ở dạng xem trước (redirect ?entry&rev), cần bấm thêm 'Mở hồ sơ' mới thấy nút khóa. Mục và bản đã đúng nên không tách việc mới.
<!-- SECTION:FINAL_SUMMARY:END -->
