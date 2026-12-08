---
id: TASK-56.3
title: >-
  [Bản dịch] MLE-03. [FE] Producer chọn nhiều ngôn ngữ khi tạo ấn bản và khi cấu
  hình Series
status: Done
assignee: []
created_date: '2026-12-07T06:21:59Z'
updated_date: '2026-12-07T07:58:59Z'
labels:
  - translation
  - frontend
  - producer
dependencies:
  - TASK-56.1
  - TASK-56.2
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 392000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn Producer hiện chỉ chọn được một ngôn ngữ khi giao bản dịch và cài đặt Series chỉ có vi/en. Producer cần khai báo nhiều ngôn ngữ phát hành cho Series và tạo nhiều ấn bản dịch cho một chương trong một thao tác. Cần API của MLE-01 (danh mục ngôn ngữ, ngôn ngữ phát hành) và MLE-02 (mở nhiều ấn bản).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Cài đặt Series cho Producer chọn ngôn ngữ phát hành en, ja hoặc cả hai từ danh mục BE trả về; ngôn ngữ gốc hiện cố định là tiếng Việt; bị chặn bỏ ngôn ngữ thì hiện lý do từ API
- [x] #2 Form tạo ấn bản dịch cho chọn nhiều ngôn ngữ cùng lúc, mỗi ngôn ngữ có ô người dịch và hạn; chọn được cùng một người cho nhiều ngôn ngữ; ngôn ngữ đã mở hiện là đã mở và không chọn được
- [x] #3 Lỗi từ API chỉ ra ngôn ngữ nào hỏng, không đóng form, giữ lựa chọn đã nhập
- [x] #4 Danh sách ấn bản của chương, bàn dịch, màn duyệt dịch của Editor và màn Publisher hiển thị đúng tiếng Nhật, không còn ghi cứng vi/en
- [x] #5 Chuỗi mới có đủ vi/en; dùng primitive trong shared/ui
- [x] #6 Test Vitest cho chọn nhiều ngôn ngữ, cùng người cho nhiều ngôn ngữ, ngôn ngữ đã mở bị khoá và hiển thị lỗi theo ngôn ngữ
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE (`panelforge-fe`, merged into trungkien): 9636fc30, 8dbfad49, c7f668d7, 2790bfd1, f7162c66.

- `AssignTranslationButton` is now a multi-language form. Each target language has its own row with a checkbox, a translator (MemberSelect) and a due date. One person can take several languages. Opened languages show a "Đã mở" badge and cannot be picked. The form calls `POST /api/chapters/{id}/editions/open`. When the API returns `errors[]`, each failing language row gets an alert (`role=alert`), and the form stays open with its input kept.
- `SeriesSettingsView` and `EditSeriesModal` read the language list from `GET /api/languages` (`language.service.ts`, `useContentLanguages`). The original language is fixed to Vietnamese. When the API blocks removing a language, its message is shown in a toast. The catalog query is mounted only while the modal is open.
- `ja` was added to `payment.service`, `multilingual.ts`, the Publisher, Reader stats and series modals screens. The Publisher deep link `?lang=ja` now works. The lettering editor offers the M PLUS Rounded 1c font.
- i18n: keys `translationEdition.openManyTitle/openManyHint/openedTag`, `payments.lang.ja`, `workspace.seriesModals.originalFixedHint`, `workspace.overviewView.updateSeriesLanguagesErrorTitle` and `shared.lettering.fonts.mPlusRounded`, in both vi and en.

Checks:
- `npm run typecheck` and `npm run i18n:check` pass (100%).
- Vitest passes for AssignTranslationButton (8), SeriesSettingsView, EditSeriesModal, StudioOverviewView, PublisherChapterManageView (7/7; one test timed out once under load), ReaderChapterView and UnlockEditionModal.
- ESLint was not run: the sandbox has no ESLint config.
<!-- SECTION:FINAL_SUMMARY:END -->
