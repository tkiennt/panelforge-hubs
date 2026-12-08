---
id: TASK-24
title: '[Màn ba vai] Sửa màn Artist và Letterer sau merge artist-letterer (02–03/12)'
status: Done
assignee: []
created_date: '2026-12-02T19:04:00Z'
updated_date: '2026-12-05T09:00:57Z'
labels:
  - artist
  - letterer
  - fe
dependencies: []
references:
  - panelforge-fe@e219070e
  - panelforge-fe@7cb129e9
  - panelforge-fe@672dc801
  - panelforge-fe@a78ee54d
priority: medium
type: bug
ordinal: 187000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các sửa nhỏ trên trungkien sau khi merge nhánh artist-letterer: picker studio/series và bộ lọc việc của Artist, mũi tên đôi ở link quay lại của Letterer, picker chương Letterer bị merge đưa về bản cũ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Artist: picker studio/series gọn, làm nổi việc; bộ lọc việc, dạng danh sách và deep link
- [x] #2 Letterer: link quay lại chỉ một mũi tên; test thành viên thường chạy đúng vai
- [x] #3 Letterer: picker chương lại liệt kê mọi chương của series (đảo lại 9efe6f10 bị merge 2e5b67ef làm mất)
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien, chưa push: e219070e, 7cb129e9 (Artist), 672dc801, a78ee54d (Letterer). Các khoảng trống lớn hơn của ba vai vẫn theo TASK-21 (worktree codex/task-21-role-workflows, chưa merge vào trungkien).
<!-- SECTION:FINAL_SUMMARY:END -->
