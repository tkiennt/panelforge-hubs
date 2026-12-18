---
id: TASK-88.4
title: UHC-03. Chặn sửa chồng trang chờ duyệt và báo khi duyệt bản đã đổi
status: In Progress
assignee: []
created_date: '2026-12-14T07:09:35Z'
updated_date: '2026-12-18T11:09:47Z'
labels:
  - v3
  - UHC
  - be
  - fe
milestone: m-0
dependencies:
  - TASK-91
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 514000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chặn sửa canvas khi trang đang chờ duyệt hiện chỉ áp cho Artist và Letterer: Producer, Writer, Editor vẫn sửa được, và lúc duyệt BE chỉ so mã bản nộp (tuỳ chọn) chứ không so canvas hiện tại với bản chụp lúc nộp. Editor có thể duyệt một bản khác với nội dung sẽ đi tiếp. Ngoài ra lỗi version canvas lúc ra 409 lúc ra 400. Phần đề xuất sửa kịch bản sau Gate 1 và báo khi có thời kỳ Bible mới cũng nằm ở đây. Tình huống C1–C5, plan 31 §5. Phụ thuộc UHC-Q1, UHC-Q2 (TASK-91).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ghi canvas hoặc panel của trang đang chờ duyệt xử lý đúng theo quyết định UHC-Q1 cho mọi vai
- [ ] #2 Duyệt ô mà canvas đã đổi sau khi nộp trả 409 kèm danh sách trang đổi; Editor chọn duyệt bản hiện tại hoặc trả về
- [x] #3 Mã bản nộp bắt buộc khi duyệt
- [x] #4 Mọi xung đột version canvas trả 409 với mã lỗi thống nhất
- [x] #5 Thời kỳ Bible mới được báo Writer và Producer của các chương đang sản xuất có nhân vật đó, không đổi bản đang gắn
- [ ] #6 Luồng đề xuất sửa kịch bản sau Gate 1 chỉ làm nếu UHC-Q2 đồng ý
- [ ] #7 Test module artwork và review xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-18 BE merged trungkien (Codex 1611a5da + review fix 29457dc8): C1 page awaiting review blocks canvas/panel writes for every role (UHC-Q1) with 409 PAGE_AWAITING_REVIEW; translation layer (BR-34) excluded on purpose. C2 approve requires submissionId, compares CanvasVersionsJson, 409 SUBMISSION_CANVAS_CHANGED with details.changedPages, acceptCurrentCanvas override audited. C3 canvas version conflicts always 409. C5 new Bible era notifies Writer/Producer of other in-production chapters. FE for C1/C2 running (Codex uhc-03-fe). C4 last (UHC-Q2).
<!-- SECTION:NOTES:END -->
