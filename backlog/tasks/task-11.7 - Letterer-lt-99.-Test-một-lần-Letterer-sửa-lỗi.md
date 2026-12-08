---
id: TASK-11.7
title: '[Letterer] lt-99. Test một lần Letterer + sửa lỗi'
status: Done
assignee: []
created_date: '2026-11-30T09:49:52Z'
updated_date: '2026-12-05T08:55:25Z'
labels:
  - letterer
  - test
dependencies: []
parent_task_id: TASK-11
ordinal: 245000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi lt-01…lt-05 code xong và nghiệm thu: viết test theo LETTERER_SPEC §7, chạy đúng các file test Letterer (không toàn bộ, không i18n:check). Lỗi → kế hoạch sửa ghi ở đây, giao agy, chạy lại chỉ file hỏng.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: agy VIẾT test theo LETTERER_SPEC §7; Claude chạy test, phân loại lỗi test/lỗi code, lập kế hoạch sửa.

01/12 03:5x: code Letterer xong (lt-01…lt-06). agy viết test theo §7: brief .agy-briefs/lt-99-tests.md (9 file mới + thêm case vào AppShell, LettererDeskView, PropertyPanel; bỏ L02/L03/L08/L13 đã có test). agy chỉ viết test, không sửa code; test đỏ giữ nguyên, báo cáo đỏ vì test/vì code. Sau đó Claude chạy đúng các file test Letterer, phân loại, lập kế hoạch sửa.

01/12 05:0x: agy lt-99 361ddbc9 viết test theo §7 (10 file mới + case thêm AppShell/LettererDeskView/useTranslationDesk). Claude chạy 18 file test Letterer (letterer, lettering, language-edition, ChapterStageStepper, MyWorkHubView, AppShell, ArtistDeskView): 150/150 đạt, không lỗi code. Soi test: case chặn nộp trang dịch của agy tự kiểm bản sao logic viết trong test → Claude 4aa8cbf3 tách submitBlockOf vào lib/translationCells.ts và test thật (2 case). Ghi nhận: test mới còn ~115 'as any' (kiểu dữ liệu mẫu), không ảnh hưởng chạy — dọn khi rảnh. DONE.
<!-- SECTION:NOTES:END -->
