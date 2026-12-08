---
id: TASK-21.6
title: >-
  [Màn ba vai] Writer: sửa nhãn, trạng thái và truy cập bàn phím ở bàn viết kịch
  bản
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:56:27Z'
updated_date: '2026-12-05T09:00:12Z'
labels:
  - writer
  - fe
  - ui
  - a11y
dependencies: []
parent_task_id: TASK-21
priority: medium
type: bug
ordinal: 204000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12, bàn viết /series/{id}/script/editor?chapterId=… (Dragonball Ch.2). Ô chọn chương hiện "Chương 2: Hành trình mở ra (Kịch bản) (Kịch bản)" và "Chương 3: (Kịch bản) (Kịch bản)": hậu tố bị gắn hai lần và còn dấu hai chấm khi chương không có tên (panelforge-fe/src/roles/writer/views/ScriptEditorView.tsx ~2345-2350 headerChapters gắn scriptSuffix, phần header gắn thêm lần nữa). Tiêu đề "Biên Soạn Kịch Bản Phân Cảnh (Script Editor)" lẫn ngôn ngữ, nút "Version" chưa dịch. Ch.2 đang ở trạng thái Đang viết v1 nhưng thanh trên vẫn có "Rút về bản thảo" cạnh "Gửi duyệt", không rõ chương đang ở bước nào. Không có hạn chương trên thanh trên. Nút tròn "+" nổi góc phải dưới không có nhãn chữ (chỉ icon). Phân cảnh mặc định ghi "Chưa gán trang" dù có 42 dòng và 3 trang.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ô chọn chương hiện mỗi chương một lần dạng "Chương N: Tên" hoặc "Chương N" khi không có tên, không lặp hậu tố
- [x] #2 Thanh trên hiện trạng thái kịch bản hiện tại và hạn; chỉ hiện nút hợp lệ với trạng thái đó (Rút về bản thảo chỉ khi đã gửi duyệt)
- [x] #3 Tiêu đề và nút Version dùng chuỗi i18n vi/en, không trộn hai ngôn ngữ
- [x] #4 Nút nổi thêm dòng có aria-label và tooltip mô tả việc nó làm
- [x] #5 Phân cảnh có dòng thuộc trang hiện đúng số trang thay vì Chưa gán trang
- [x] #6 Test cho nhãn chương và các nút theo trạng thái kịch bản
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đồng bộ nhãn chương, trạng thái và hạn trong Focus Workspace, chỉ gắn hành động thu hồi khi đang chờ duyệt. Việt hóa lịch sử phiên bản, đặt tên cho nút thêm dòng, suy ra trang của phân cảnh từ cấu trúc kịch bản, thêm ca kiểm thử Writer.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã sửa label, metadata trạng thái/hạn, nút thu hồi theo trạng thái, nhãn phiên bản và tooltip. Danh sách cảnh dùng pageNumber của các dòng. Ca Writer xác nhận Draft có hạn và không có nút thu hồi. Cần xác nhận dữ liệu scene trên Dragonball.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Writer seed ở 1440×900 có tám nhãn chương không trùng, phân cảnh hiện Trang 1, 2, 3. Chương 2 chờ duyệt có hạn 31/12/2026 và một nút rút. Dữ liệu thử chỉ trong trình duyệt xác nhận trạng thái nháp vẫn có hạn và không có nút rút. Nhãn phiên bản và nút thêm dòng kiểm tra VI/EN, có tooltip và tên truy cập. Module script 143 test đạt. FE d0f2d38c.
<!-- SECTION:FINAL_SUMMARY:END -->
