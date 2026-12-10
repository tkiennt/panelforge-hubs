---
id: TASK-76.18
title: '[Admin] ADM-18. [BE+FE] Đo dung lượng thật từ R2 cho dashboard và màn Lưu trữ'
status: Done
assignee: []
created_date: '2026-12-10T08:40:20Z'
updated_date: '2026-12-10T09:40:28Z'
labels:
  - admin
  - backend
  - frontend
  - storage
dependencies:
  - TASK-76.7
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 466000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu 2026-12-10: dung lượng R2 trên Admin phải đọc thật từ R2, không đoán. Hiện dashboard lấy dung lượng từ số ghi trong cơ sở dữ liệu (tổng kích thước asset, UsedStorageBytes của Studio), có thể lệch với bucket thật (file mồ côi, file không gán được Studio). BE đã có cách liệt kê bucket thật: `IAssetStorage.ListAsync` (R2 dùng ListObjectsV2) và lệnh đối soát `ReconcileStorage` dùng nó, nhưng kết quả chỉ trả khi bấm đối soát, không lưu, và dashboard không dùng. Liệt kê cả bucket tốn thời gian nên cần lưu bản đo và đo lại theo lịch hoặc khi Admin bấm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có bản đo R2 được lưu: thời điểm đo, tổng byte, số object, byte theo Studio, byte mồ côi, byte không gán được Studio; số lấy từ liệt kê bucket thật, không tính từ bảng asset
- [ ] #2 Admin đọc được bản đo gần nhất và bấm Đo lại; đo chạy nền, không chạy chồng hai lần, lỗi R2 thì giữ bản đo cũ và báo lỗi
- [ ] #3 Bản đo tự cập nhật theo lịch (mỗi ngày một lần)
- [ ] #4 Ô Dung lượng R2 trên dashboard và màn Lưu trữ dùng bản đo, ghi thời điểm đo; không hiện dung lượng tối đa bịa ra
- [ ] #5 Màn Lưu trữ có bảng theo Studio: trên R2, đang ghi trong hệ thống, lệch, mồ côi
- [ ] #6 Chạy local (LocalAssetStorage) vẫn đo được theo thư mục; hợp đồng API ghi vào plan 26 §8; test handler, dotnet build, typecheck, i18n:check xanh
<!-- AC:END -->
