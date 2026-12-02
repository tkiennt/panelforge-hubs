---
id: TASK-21.6
title: 'Writer: sửa nhãn, trạng thái và truy cập bàn phím ở bàn viết kịch bản'
status: To Do
assignee: []
created_date: '2026-12-02T16:56:27Z'
labels:
  - writer
  - fe
  - ui
  - a11y
dependencies: []
parent_task_id: TASK-21
priority: medium
type: bug
ordinal: 127000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12, bàn viết /series/{id}/script/editor?chapterId=… (Dragonball Ch.2). Ô chọn chương hiện "Chương 2: Hành trình mở ra (Kịch bản) (Kịch bản)" và "Chương 3: (Kịch bản) (Kịch bản)": hậu tố bị gắn hai lần và còn dấu hai chấm khi chương không có tên (panelforge-fe/src/roles/writer/views/ScriptEditorView.tsx ~2345-2350 headerChapters gắn scriptSuffix, phần header gắn thêm lần nữa). Tiêu đề "Biên Soạn Kịch Bản Phân Cảnh (Script Editor)" lẫn ngôn ngữ, nút "Version" chưa dịch. Ch.2 đang ở trạng thái Đang viết v1 nhưng thanh trên vẫn có "Rút về bản thảo" cạnh "Gửi duyệt", không rõ chương đang ở bước nào. Không có hạn chương trên thanh trên. Nút tròn "+" nổi góc phải dưới không có nhãn chữ (chỉ icon). Phân cảnh mặc định ghi "Chưa gán trang" dù có 42 dòng và 3 trang.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ô chọn chương hiện mỗi chương một lần dạng "Chương N: Tên" hoặc "Chương N" khi không có tên, không lặp hậu tố
- [ ] #2 Thanh trên hiện trạng thái kịch bản hiện tại và hạn; chỉ hiện nút hợp lệ với trạng thái đó (Rút về bản thảo chỉ khi đã gửi duyệt)
- [ ] #3 Tiêu đề và nút Version dùng chuỗi i18n vi/en, không trộn hai ngôn ngữ
- [ ] #4 Nút nổi thêm dòng có aria-label và tooltip mô tả việc nó làm
- [ ] #5 Phân cảnh có dòng thuộc trang hiện đúng số trang thay vì Chưa gán trang
- [ ] #6 Test cho nhãn chương và các nút theo trạng thái kịch bản
<!-- AC:END -->
