---
id: TASK-26.5
title: SUI-05. Một hệ Toast, Confirm và Lightbox
status: In Progress
assignee: []
created_date: '2026-12-03T04:09:48Z'
updated_date: '2026-12-03T04:50:56Z'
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
- [x] #1 Chỉ còn một component ToastStack; type Toast import từ shared/ui
- [x] #2 LucianConfirmModal đã xoá; TypeToConfirmModal dựng trên ConfirmDialog
- [ ] #3 Bốn lightbox tự dựng dùng ImageViewerLightbox với z-index theo token
- [ ] #4 Ba modal thô ở PublisherBankSettingsView và ReaderChapterView dùng Modal (focus trap, Escape)
- [ ] #5 Test Toast, TypeToConfirmModal và test của view bị sửa xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE `9ab700c5`. Xong: xoá adapter ToastNotification (chỉ còn ToastStack của shared/ui), xoá LucianConfirmModal; ImageViewerLightbox tải ảnh /api qua cache của AuthenticatedImage (`resolveImageUrl`), z-index token `--studio-z-lightbox: 65`; BibleReferenceDrawer + SeriesBibleView dùng ImageViewerLightbox; 2 modal PublisherBankSettingsView (QR, từ chối) dùng Modal/Button/Textarea.

Chưa xong, cần Lead chốt: (a) ArtworkPanel zoom và ChapterReviewArtworkOverview lightbox vẽ khung chú thích/overlay lên ảnh, ImageViewerLightbox không làm được → giữ view riêng, chỉ đổi z-index sang token. (b) ReaderChapterView end card (`showEnd`) là overlay tối trong trình đọc, không phải hộp thoại form → chưa đổi sang Modal. Đề xuất sửa AC #3/#4 theo hướng này.

Test: PublisherBankSettingsView, ArtworkPanel, lucian, BibleReferenceDrawer, SeriesBibleView xanh. `ChapterReviewArtworkOverview.test.tsx:307` đỏ sẵn (mong nhãn 'Script', nhận 'Kịch bản'), không liên quan thay đổi z-index.
<!-- SECTION:NOTES:END -->
