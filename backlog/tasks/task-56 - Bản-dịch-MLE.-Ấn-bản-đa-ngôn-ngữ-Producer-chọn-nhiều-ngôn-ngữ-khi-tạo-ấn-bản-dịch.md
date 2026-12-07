---
id: TASK-56
title: >-
  [Bản dịch] MLE. Ấn bản đa ngôn ngữ: Producer chọn nhiều ngôn ngữ khi tạo ấn
  bản dịch
status: Done
assignee: []
created_date: '2026-12-07T06:21:06Z'
updated_date: '2026-12-07T08:06:17Z'
labels:
  - translation
  - edition
  - producer
dependencies: []
references:
  - TASK-10
  - TASK-10.4
documentation:
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: high
type: feature
ordinal: 389000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec (BR-34, mục 7 phần mở đầu) cho mỗi cặp (Chương, Ngôn ngữ) là một ấn bản riêng, nhưng hệ thống hiện chỉ biết hai ngôn ngữ: tiếng Việt (gốc) và tiếng Anh. Nên một Series chỉ phát hành được tối đa một bản dịch, và Producer mở ấn bản dịch từng ngôn ngữ một. Studio muốn phát hành cùng chương sang thị trường Nhật thì không làm được.

Quyết định của Kiên (2026-12-07, Master Spec Q49):
- (a) Ngôn ngữ nội dung: `vi`, `en`, `ja`.
- (b) Khi chọn nhiều ngôn ngữ, mỗi ngôn ngữ có người dịch và hạn riêng; giao cùng một người cho nhiều ngôn ngữ hay mỗi ngôn ngữ một người là tuỳ Producer.
- (c) Ngôn ngữ gốc của mọi Series cố định là tiếng Việt; `en` và `ja` là ngôn ngữ dịch.

Mục tiêu:
- Series khai báo được ngôn ngữ phát hành `en`, `ja` hoặc cả hai.
- Khi tạo ấn bản dịch, Producer chọn nhiều ngôn ngữ trong một lần.
- Mọi bước sau đó vẫn tách theo từng ngôn ngữ như hiện nay: dịch máy có quota, Letterer nộp từng trang, Editor duyệt, Producer nghiệm thu, Publisher đặt giá và phát hành, Reader mua ngôn ngữ nào đọc ngôn ngữ đó.

Không đổi máy trạng thái ấn bản (D5) và không đổi quy tắc 4 mắt (BR-06).

Liên quan: TASK-10 (luồng dịch máy và ấn bản đã xong cho cặp vi→en), TASK-10.4 (đơn vị quota OpenAI chưa chốt).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên đã chốt (a) danh sách ngôn ngữ, (b) người dịch theo từng ngôn ngữ, (c) ngôn ngữ gốc; quyết định ghi vào Nhật ký quyết định của Master Spec
- [x] #2 Một Series gốc tiếng Việt phát hành cả en và ja đi hết luồng cho từng ngôn ngữ: mở ấn bản, dịch, duyệt trang, nghiệm thu, bàn giao, đặt giá, phát hành, Reader mua và đọc
- [x] #3 Các ấn bản của cùng một chương độc lập với nhau: trả lại, mở lại hay phát hành một ngôn ngữ không đổi trạng thái ngôn ngữ khác
- [x] #4 Máy trạng thái ấn bản (D5) và quy tắc 4 mắt (BR-06) giữ nguyên
- [x] #5 Master Spec, Ubiquitous Language và plan dịch cập nhật theo danh sách ngôn ngữ mới
- [x] #6 Các task con [BE], [FE], [MO], [QA] đều Done
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Multilingual editions (Q49): content languages are vi/en/ja. The original is always vi. The Producer opens several translation editions at once, each language with its own translator and due date.

Merged locally into `trungkien`, not pushed:
- BE `785f7460`: d5701897, 2eb1f58e, 48f49dd0, ff77ffd2, 45854e4d, d7cb43be.
- FE `904bd4cc`: 9636fc30, 8dbfad49, c7f668d7, 2790bfd1, f7162c66.
- Mobile `e6e8095`: f78411b, 978f828.

What changed:
- `GET /api/languages`.
- Series language rules: original fixed to vi; 409 when removing a language that already has an edition.
- `POST /api/chapters/{id}/editions/open`, all or nothing, with `errors[]` per language. The single-language endpoint is unchanged.
- FE: multi-language form and catalog-driven pickers.
- Web and mobile Reader: names come from the catalog and buying is per edition.
- Japanese dialogue font M PLUS Rounded 1c (OFL); `ja` translation layers switch to it automatically.

D5 and BR-06 are unchanged. Every action stays per language (proven by `MultilingualEditionsAcceptanceTests`). The quota unit is unchanged (TASK-10.4 is still open).

Docs updated:
- Master Spec: Module 2 and Q49.
- Ubiquitous Language: ContentLanguage and translation language.
- Plan 11: translation rules and the new endpoint.
- Plan 12: SFX-09 partly done; vertical CJK text is still deferred.

Tests run after syncing trungkien:
- BE: 107 tests pass (OpenEditions, MultilingualEditionsAcceptance, ChapterEdition, LanguageEditionsAndInsights, SeriesContentLanguages, FontCatalog, TranslationOrchestrator, GetBibleWorkCells).
- FE: typecheck and i18n:check pass; Vitest 54/54 on the related files.
- Mobile: 14 language tests pass; `flutter analyze` shows only the existing deprecation info notes.

Still open:
- No Postgres end-to-end run (local DB authentication failed).
- One existing failure: `EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved` (since a6ef2bec).
- ESLint was not run.
- Vertical Japanese text and SFX fonts for ja are not done.

Note: the decision was renumbered from Q48 to Q49 because origin/trungkien already uses Q48 for TASK-34.
<!-- SECTION:FINAL_SUMMARY:END -->
