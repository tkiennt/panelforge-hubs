---
id: TASK-37
title: '[Bible] Gộp thông tin nhân vật vào ghi chú, biến thể chỉ còn tên'
status: Done
assignee: []
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-05T09:01:24Z'
labels:
  - bible
dependencies: []
references:
  - panelforge-fe/src/shared/features/series-bible/bibleSpec.ts
priority: low
type: task
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 03/12 (Master Spec, khối "Chốt bổ sung 2026-12-03"): không đưa ô Tuổi vào form nhân vật. Mọi thông tin nhân vật (tuổi, chiều cao, đặc điểm) ghi trong ghi chú cho hoạ sĩ (`ArtistNotes`). Biến thể tạo hình chỉ có tên biến thể.

Hiện tại form nhân vật chỉ còn ghi chú (`bibleSpec.ts`), nhưng modal biến thể vẫn có ô tuổi và nhiều chỗ hiển thị "biến thể + tuổi" (plan 08 mục 11h). Key i18n `bible.spec.fields.height` không còn dùng. Nguồn: note chung #19.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Modal tạo/sửa biến thể chỉ còn ô tên biến thể
- [x] #2 Các chỗ hiển thị biến thể không còn kèm tuổi
- [x] #3 Tuổi đã nhập ở biến thể cũ không mất (gộp vào ghi chú hoặc còn đọc được)
- [x] #4 Xoá key i18n chiều cao/tuổi không còn dùng ở cả vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: Master Spec dòng 230 và plan 02 BIB-18 quy định `BibleDetails` chỉ còn `Age` (chỉ cho Character) và `ArtistNotes`; chiều cao đã bị bỏ có chủ đích, không thêm lại. Code lệch spec về Tuổi: FE ec37206f đã bỏ ô Tuổi khỏi form nhân vật (`bibleSpec.ts` chỉ còn artistNotes), tuổi chỉ còn ở modal biến thể. Cần Kiên chọn: theo spec (đưa Tuổi về form nhân vật) hay sửa spec cho Tuổi thuộc biến thể. Key i18n `height` thừa thì xoá trong cả hai trường hợp.

03/12 Kiên chốt, chuyển từ Draft sang To Do.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien abf51293 (Codex, fixed by Claude): variant modal has only the variant name; an old age shows as a read-only line "Tuổi đã ghi trước đây: {age} — hãy chuyển vào ghi chú" and is sent back unchanged so nothing is lost. Removed unused bible.spec.fields.height (vi/en). The age label key stays because the character notes panel still shows an old age read-only. Bible tests 32/32, typecheck pass.
<!-- SECTION:FINAL_SUMMARY:END -->
