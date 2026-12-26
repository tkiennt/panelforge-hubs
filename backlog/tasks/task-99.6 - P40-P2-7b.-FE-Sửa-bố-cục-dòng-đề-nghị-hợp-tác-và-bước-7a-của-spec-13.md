---
id: TASK-99.6
title: P40-P2-7b. [FE] Sửa bố cục dòng đề nghị hợp tác và bước 7a của spec 13
status: Done
assignee: []
created_date: '2026-12-26T08:21:20Z'
updated_date: '2026-12-26T08:21:38Z'
labels:
  - plan-40
  - fe
  - e2e
dependencies: []
parent_task_id: TASK-99
priority: high
type: bug
ordinal: 635000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hai lỗi cũ tìm ra khi làm TASK-99.5: (1) CollaborationInboxPanel ở cột phải hẹp của Tổng quan Producer ép cột chữ còn mỗi ký tự một dòng, đẩy nút Chấp nhận ra ngoài màn hình (WST-7); (2) bước 7a của spec 13 còn kiểm nút Bắt đầu sản xuất bị khoá, trong khi Kho kịch bản mới hiện chữ "Chờ Editor khoá Canon". Kiên chốt: sửa cả hai.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Tên Series xuống dòng theo từ, các nút xuống hàng dưới khi cột hẹp
- [x] #2 Bước 7a kiểm theo Kho kịch bản mới, giữ ý: chưa khoá Canon thì chưa bắt đầu sản xuất được, khoá xong thì được
- [x] #3 ui:debt, typecheck, test của panel xanh
- [x] #4 Spec 13 chạy lại cả file trên API thử :5045
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien: 7fca2029 (fix(producer)), gộp ở ec2bc601, chưa push.

- CollaborationInboxPanel: trong lúc làm, trungkien đã có f02eb0bb (cột chữ grow basis-64). Khi gộp giữ dòng đó, thêm break-words cho tên Series và flex-wrap cho cụm nút. Ảnh chụp: tên xuống dòng theo từ, các nút xuống hàng dưới.
- Spec 13 bước 7a: hàng Chờ Bible không có nút Bắt đầu sản xuất và hiện "Chờ Editor khoá Canon" kèm lý do. Bước 7b không phải sửa: hàng Ready có nút bật và hộp Gate 1 như cũ.
- createFirstSeries chờ /writer tới 15 giây, vì máy chủ dev mới khởi động mất lâu để biên dịch trang lần đầu.
- Kiểm tra: ui:debt không vượt baseline, typecheck sạch, test panel 12/12 (cả sau khi gộp).
- Chạy trên API :5045 (database panelforge_e2ecol) và FE worktree :5174: spec 13 12/12 qua, spec 15 2/2 qua. Ba lần chạy đầu đỏ vì máy chủ còn lạnh (trang lazy đang biên dịch, lần gọi API đầu quá 10 giây), không phải lỗi code.
<!-- SECTION:FINAL_SUMMARY:END -->
