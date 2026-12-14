---
id: TASK-88.4
title: UHC-03. Chặn sửa chồng trang chờ duyệt và báo khi duyệt bản đã đổi
status: To Do
assignee: []
created_date: '2026-12-14T07:09:35Z'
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
- [ ] #1 Ghi canvas hoặc panel của trang đang chờ duyệt xử lý đúng theo quyết định UHC-Q1 cho mọi vai
- [ ] #2 Duyệt ô mà canvas đã đổi sau khi nộp trả 409 kèm danh sách trang đổi; Editor chọn duyệt bản hiện tại hoặc trả về
- [ ] #3 Mã bản nộp bắt buộc khi duyệt
- [ ] #4 Mọi xung đột version canvas trả 409 với mã lỗi thống nhất
- [ ] #5 Thời kỳ Bible mới được báo Writer và Producer của các chương đang sản xuất có nhân vật đó, không đổi bản đang gắn
- [ ] #6 Luồng đề xuất sửa kịch bản sau Gate 1 chỉ làm nếu UHC-Q2 đồng ý
- [ ] #7 Test module artwork và review xanh
<!-- AC:END -->
