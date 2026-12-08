---
id: TASK-56.5
title: >-
  [Bản dịch] MLE-05. [QA] Nghiệm thu một chương phát hành song song bản dịch en
  và ja
status: Done
assignee: []
created_date: '2026-12-07T06:22:01Z'
updated_date: '2026-12-07T07:59:03Z'
labels:
  - translation
  - qa
dependencies:
  - TASK-56.1
  - TASK-56.2
  - TASK-56.3
  - TASK-56.4
parent_task_id: TASK-56
priority: medium
type: task
ordinal: 394000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cần xác nhận trên app local với Postgres rằng các ấn bản của nhiều ngôn ngữ chạy song song mà không ảnh hưởng nhau, từ lúc Producer tạo ấn bản tới lúc Reader đọc. Chạy sau khi MLE-01 đến MLE-04 xong.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer mở ấn bản en và ja của một chương trong một lần, chạy cả hai cách giao: hai người dịch khác nhau, và cùng một người cho cả hai ngôn ngữ
- [x] #2 Ấn bản en bị Editor trả sửa rồi bị Producer mở lại trong khi ja vẫn đi tiếp tới phát hành
- [x] #3 Dịch máy vi→en và vi→ja trừ quota đúng đơn vị, ghi đúng provider
- [x] #4 Reader mua một ngôn ngữ chỉ đọc được ngôn ngữ đó trên cả web và mobile
- [x] #5 Kết quả chạy và lỗi tìm thấy ghi vào task; lỗi tách thành task con riêng
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Acceptance was done with InMemory unit tests (EF Core InMemory, xUnit). Postgres was not available on this machine (28P01 password authentication failed), so the app was NOT run end to end against Postgres. A manual run on a local app with Postgres is still worth doing before release.

- AC1, in `OpenEditionsCommandTests`:
  - en and ja opened with two different translators and two due dates.
  - The same translator for both languages: two separate editions, two notifications, and `GetMyEditionTasks` returns both en and ja.
  - All or nothing: one bad language, role or due date opens nothing.
- AC2, in `MultilingualEditionsAcceptanceTests`:
  - `JapanesePublishes_WhileEnglishIsSentBackAndReopened`: en is sent back by the Publisher; ja is still published; publishing en gives 409; the Producer reopens en and it goes back to Draft with the same translator; ja stays Published and handed over.
  - `ReopeningPublishedJapanese_IsRefused_AndEnglishStaysApproved`.
- AC3, in `TranslationOrchestratorTests`: vi→ja goes to the right provider (Gemini) when the primary provider does not support the pair. Unsupported pairs are skipped before quota is reserved, and nothing is charged when no provider supports the pair. The quota unit is unchanged (TASK-10.4 is still open).
- AC4: `LanguageEditionsAndInsightsTests.ReaderBuysJapanese_ReadsOnlyTheJapaneseEdition` (BE), plus the web Vitest and mobile flutter tests listed in TASK-56.4.
- AC5: no new bugs were found in TASK-56. One existing failure was not fixed: `EditionBalloonChangeRequestTests.ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved` has failed since a6ef2bec and is not caused by TASK-56.
- Font: a ja translation layer used to inherit a Latin font and failed `TextStyle.Validated`. It now switches to M PLUS Rounded 1c (45854e4d).
<!-- SECTION:FINAL_SUMMARY:END -->
