---
id: TASK-7.7
title: '[Editor] editor-e5. Bản dịch E12'
status: Done
assignee:
  - '@agy'
created_date: '2026-11-29T10:18:36Z'
updated_date: '2026-12-05T08:52:53Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 280000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 16:3x: E03 Lịch hạn đã commit bd7026ee (Claude tự code). E12 có file dở chưa commit src/roles/editor/views/production/TranslationsTab.tsx (~490 dòng, chưa nối vào view; bản sao .agy-runs/editor-e6-predraft-20261130). Kiên yêu cầu giao agy: run id editor-e6, từ bd7026ee + file dở, brief .agy-briefs/editor-e6-translations.md, chạy nối sau prod-10-b, -SkipVerify, không viết/chạy test (tsc + eslint). Sau E12: lượt test cuối của TASK-7.
<!-- SECTION:NOTES:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: Claude
created: 2026-11-30T06:42:05Z

---

Liên quan TASK-10 (Dịch thuật TRN): luồng duyệt bản dịch mới (theo trang nếu TASK-10.1 chốt) sẽ nối vào E12 qua TASK-10.9. E12 dựng trên API editions hiện có trước, không chờ TASK-10.

---
<!-- COMMENTS:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
E12 tab Bản dịch (agy editor-e6, 41853497) + sửa của Claude (c1aa17ef). 3 trạng thái trống, SegTabs ngôn ngữ theo ?lang= (mặc định bản InReview), đối chiếu 2 cột ảnh trang với bóng gốc/bản dịch, bảng chữ chỉ hiện khi workspace có chữ thật, panel phải: trạng thái, người sửa chữ, số bóng đã dịch, ghi chú lần trước, Duyệt / Yêu cầu sửa (lý do bắt buộc), lỗi tải từng nguồn có thử lại, thu hồi URL blob. Claude sửa: tab gửi action 'Reject' (backend ReviewEditionAction chỉ có Approve/RequestChange → 400) → RequestChange, bỏ 'Reject' khỏi kiểu service. tsc 0 lỗi, eslint 0 lỗi. Duyệt theo trang (TASK-10.6) nối sau khi BE trn-e xong. Test để lượt test cuối TASK-7.
<!-- SECTION:FINAL_SUMMARY:END -->
