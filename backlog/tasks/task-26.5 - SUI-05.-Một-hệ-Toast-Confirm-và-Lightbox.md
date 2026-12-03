---
id: TASK-26.5
title: SUI-05. Một hệ Toast, Confirm và Lightbox
status: To Do
assignee: []
created_date: '2026-12-03T04:09:48Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: medium
type: enhancement
ordinal: 151000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Có hai `ToastStack` cùng tên (`shared/ui/Toast`, `shared/components/ToastNotification`), ba lớp xác nhận (ConfirmDialog, LucianConfirmModal không ai dùng, TypeToConfirmModal), bốn lightbox ảnh tự dựng với z-index lệch nhau (z-50..z-200) trong khi đã có ImageViewerLightbox, và ba modal thô `fixed inset-0` ở PublisherBankSettingsView và ReaderChapterView thiếu focus trap. Việc này độc lập với các đợt khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chỉ còn một component ToastStack; type Toast import từ shared/ui
- [ ] #2 LucianConfirmModal đã xoá; TypeToConfirmModal dựng trên ConfirmDialog
- [ ] #3 Bốn lightbox tự dựng dùng ImageViewerLightbox với z-index theo token
- [ ] #4 Ba modal thô ở PublisherBankSettingsView và ReaderChapterView dùng Modal (focus trap, Escape)
- [ ] #5 Test Toast, TypeToConfirmModal và test của view bị sửa xanh
<!-- AC:END -->
