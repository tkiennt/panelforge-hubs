---
id: TASK-83
title: >-
  [UI chung] LOC. [FE] Bỏ 'vi-VN' viết cứng trong src/shared, phân trang
  ChapterRail, bỏ indigo ở multilingual
status: To Do
assignee: []
created_date: '2026-12-11T07:14:54Z'
updated_date: '2026-12-25T07:33:51Z'
labels:
  - ui
  - fe
  - i18n
  - ui-loop
  - after-deploy
dependencies: []
references:
  - TASK-78.6
  - TASK-79
priority: medium
type: enhancement
ordinal: 495000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Gom từ báo cáo vòng 4 của làn Editor/Publisher (2026-12-11).

- Rà ngày 2026-12-11: `src/shared/**` có khoảng 22 chỗ dùng `'vi-VN'` cố định (features 13, views 3, modals 3, components 1, lib 1, ui 1). Vì vậy người dùng chọn tiếng Anh vẫn thấy ngày và số theo kiểu Việt. `src/lib/format.ts` đã có `formatDate`/`formatDateTime` nhận locale.
- `src/shared/features/production/ChapterRail.tsx` chưa phân trang (dùng ở `ChapterProductionView` của Producer và Editor).
- `src/shared/lib/multilingual.ts` còn dùng màu indigo, ngoài bảng màu DESIGN_RULES.
- `src/shared/components/ChapterPriceBadge.tsx` ghi cứng 'vi-VN'.

Phạm vi: `src/shared/{features,views,modals,components,lib}/**`. Không đụng `src/shared/ui/**`: phần đó thuộc TASK-62. `'vi-VN'` trong `src/roles/**` để các làn tự xử lý ở vòng sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn 'vi-VN' viết cứng trong src/shared ngoại trừ shared/ui; ngày và số định dạng theo ngôn ngữ i18n hiện hành qua src/lib/format.ts
- [ ] #2 ChapterRail phân trang bằng Pagination/useClientPagination dùng chung và tự nhảy tới trang chứa chương đang mở; chỉ thêm optional prop
- [ ] #3 multilingual.ts không còn indigo, dùng màu ngữ nghĩa theo DESIGN_RULES
- [ ] #4 typecheck, i18n:check, badge:check không thêm lỗi; test các file đã sửa xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên yêu cầu ưu tiên chuẩn bị deploy, phần UI và logic nhỏ để phiên sau. Task này hoãn tới sau khi deploy.

2026-12-25 (rà plan): còn đúng. 'vi-VN' còn ở khoảng 22 file trong src/shared và 42 file toàn FE; indigo còn ở src/shared/lib/multilingual.ts:123-124. Làm chung đợt với PLR-4 (chuẩn web, MWG-07).
<!-- SECTION:NOTES:END -->
