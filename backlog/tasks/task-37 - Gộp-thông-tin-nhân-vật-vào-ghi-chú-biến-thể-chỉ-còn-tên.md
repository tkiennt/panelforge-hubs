---
id: TASK-37
title: Gộp thông tin nhân vật vào ghi chú, biến thể chỉ còn tên
status: To Do
assignee: []
created_date: '2026-12-03T08:00:23Z'
updated_date: '2026-12-03T08:23:20Z'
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
- [ ] #1 Modal tạo/sửa biến thể chỉ còn ô tên biến thể
- [ ] #2 Các chỗ hiển thị biến thể không còn kèm tuổi
- [ ] #3 Tuổi đã nhập ở biến thể cũ không mất (gộp vào ghi chú hoặc còn đọc được)
- [ ] #4 Xoá key i18n chiều cao/tuổi không còn dùng ở cả vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 đối chiếu tài liệu: Master Spec dòng 230 và plan 02 BIB-18 quy định `BibleDetails` chỉ còn `Age` (chỉ cho Character) và `ArtistNotes`; chiều cao đã bị bỏ có chủ đích, không thêm lại. Code lệch spec về Tuổi: FE ec37206f đã bỏ ô Tuổi khỏi form nhân vật (`bibleSpec.ts` chỉ còn artistNotes), tuổi chỉ còn ở modal biến thể. Cần Kiên chọn: theo spec (đưa Tuổi về form nhân vật) hay sửa spec cho Tuổi thuộc biến thể. Key i18n `height` thừa thì xoá trong cả hai trường hợp.

03/12 Kiên chốt, chuyển từ Draft sang To Do.
<!-- SECTION:NOTES:END -->
