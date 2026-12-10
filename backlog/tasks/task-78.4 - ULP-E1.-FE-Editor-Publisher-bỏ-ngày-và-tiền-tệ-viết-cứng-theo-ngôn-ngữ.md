---
id: TASK-78.4
title: 'ULP-E1. [FE] Editor/Publisher: bỏ ngày và tiền tệ viết cứng theo ngôn ngữ'
status: Done
assignee: []
created_date: '2026-12-10T18:21:38Z'
updated_date: '2026-12-10T18:54:00Z'
labels:
  - ui-loop
  - agy
  - publisher
dependencies: []
parent_task_id: TASK-78
priority: low
type: bug
ordinal: 484000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hai mục P3 trong `ui-loop-editor-publisher.md`, phần "Còn lại":
- `PublisherSeriesDetailView.tsx` có nhiều nhánh ngày viết cứng theo `lang==='en'`, khoảng dòng 580–624.
- `PublisherChapterManageView.tsx` có chuỗi "Tiền tệ: VND" viết cứng theo `uiLang`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ngày được định dạng bằng Intl theo locale hiện tại, không còn nhánh lang==='en'
- [x] #2 Nhãn tiền tệ lấy từ i18n vi/en
- [x] #3 tsc, eslint và i18n:check của namespace liên quan đều sạch
<!-- AC:END -->
