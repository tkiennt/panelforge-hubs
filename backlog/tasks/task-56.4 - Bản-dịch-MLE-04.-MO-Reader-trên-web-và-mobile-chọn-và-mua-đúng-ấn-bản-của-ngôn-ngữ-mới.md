---
id: TASK-56.4
title: >-
  [Bản dịch] MLE-04. [MO] Reader trên web và mobile chọn và mua đúng ấn bản của
  ngôn ngữ mới
status: Done
assignee: []
created_date: '2026-12-07T06:22:00Z'
updated_date: '2026-12-07T07:59:01Z'
labels:
  - translation
  - reader
  - mobile
  - frontend
dependencies:
  - TASK-56.1
parent_task_id: TASK-56
priority: medium
type: feature
ordinal: 393000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Reader trên Web Catalog và Mobile Reader chỉ phân biệt vi/en. Khi Series phát hành thêm ngôn ngữ, Reader phải thấy và chọn được các ấn bản đã phát hành của ngôn ngữ đó, mua ngôn ngữ nào đọc ngôn ngữ đó (BR-34), không fallback. Cần danh mục ngôn ngữ của MLE-01.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Web Catalog và Mobile Reader liệt kê đúng các ngôn ngữ đã phát hành của chương, tên ngôn ngữ lấy từ danh mục BE
- [x] #2 Ngôn ngữ chưa phát hành không hiện hoặc hiện là chưa có; không tự chuyển sang ngôn ngữ khác
- [x] #3 Mua ấn bản một ngôn ngữ chỉ mở khoá ngôn ngữ đó; giá và số trang xem trước theo cấu hình Publisher của ấn bản đó
- [x] #4 Test widget/Vitest cho danh sách ngôn ngữ và mở khoá đúng ấn bản; flutter analyze và typecheck sạch
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Mobile (`panelforge-mobile`): f78411b, 978f828. Web: f7162c66. BE: test `ReaderBuysJapanese_ReadsOnlyTheJapaneseEdition` (ff77ffd2).

- Mobile:
  - `kContentLanguages` = vi/en/ja.
  - `CatalogService.getContentLanguages` calls `GET /api/languages`. `contentLanguagesProvider` stores the catalog, so `contentLanguageLabel` and `orderContentLanguages` use the BE names and order, with the built-in names as the offline fallback. The series page and the reader watch this provider.
  - Unlock keys are stored per edition (`chapterId:lang`), so buying vi does not unlock en or ja.
- Web: the ReaderChapterView picker and UnlockEditionModal show the catalog name (for example "Tiếng Nhật (JA)") instead of a bare code.
- An unpublished language is not listed, and there is no automatic switch to another language (`resolveReaderLanguage`). Price and preview pages follow the edition settings from the BE.

Checks:
- `flutter test test/language_editions_test.dart`: 14 pass.
- `flutter analyze` on the changed files: only the existing info notes about deprecated `material.dart`.
- Vitest: ReaderChapterView and UnlockEditionModal pass 7/7.
- `npm run typecheck` passes.
<!-- SECTION:FINAL_SUMMARY:END -->
