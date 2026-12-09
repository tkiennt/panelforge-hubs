---
id: TASK-44.12
title: '[P0] Series Bible - Assignment & Production Management'
status: Done
assignee:
  - '@codex'
created_date: '2026-12-09T06:15:59Z'
updated_date: '2026-12-09T06:37:04Z'
labels:
  - bible
  - p0
dependencies: []
references:
  - TASK-70
  - TASK-71
documentation:
  - docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: high
type: feature
ordinal: 438000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Editor cần giao và theo dõi thiết kế từ Series Bible. Artist cần tìm việc được giao và mở đúng hồ sơ từ Việc của tôi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Editor chuyển được giữa thẻ tài nguyên và bảng sản xuất có thể mở rộng từng nhân vật.
- [x] #2 Editor giao hoặc đổi Artist và hạn ngay tại dòng nhân vật hoặc thời kỳ.
- [x] #3 Thời kỳ kế thừa phân công nhân vật khi chưa có phân công riêng, kể cả thời kỳ mới.
- [x] #4 Bảng hiển thị tiến độ tổng hợp và trạng thái từng thời kỳ, độc lập với Canon.
- [x] #5 Tab Series Bible trong Việc của tôi chỉ hiện việc của Artist đang đăng nhập, mỗi thời kỳ một việc.
- [x] #6 Việc mở đúng workspace và đồng bộ khi giao lại, nộp, yêu cầu sửa hoặc khóa Canon.
- [x] #7 Có kiểm thử theo module cho phân quyền, giao lại, kế thừa và chống trùng.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Dùng lại quyền Editor và lệnh giao Artist của Bible. 2. Thêm tùy chọn lấy việc của Artist hiện tại và các thời kỳ đã hoàn thành vào hàng đợi. 3. Ghi sự kiện bắt đầu thiết kế độc lập với duyệt Canon. 4. Tích hợp bảng Editor và tab Việc của tôi ở cấp series, studio và tài khoản, mở hồ sơ theo revisionId. 5. Chạy kiểm thử Bible, kiểm thử các màn trực tiếp và kiểm tra song ngữ.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã thêm bảng và tab, dùng lại phân công kế thừa và đường dẫn hồ sơ. Giữ giới hạn giao lại của SPEC khi thời kỳ đã nộp hoặc khóa. Hai kiểm thử UI mới đã qua lần chạy đầu. i18n parity đạt, copy audit nêu 21 khóa production.cast của Writer.

Backend Bible + Consistency: 257/257. Frontend trực tiếp: 54 bài đạt qua các lần chạy EditorSeriesBibleView, MyWorkView, MyWorkHubView và BibleDesignAssignment. Editor test lưu Artist và ngày hạn từ đúng dòng thời kỳ. Backend test bao phủ đổi người, quyền bắt đầu, kế thừa, không trùng, nộp, trả sửa và khóa Canon. Bộ FE Bible rộng báo 5 lỗi ở SeriesBibleView và BibleEntityDetailModal, cùng 1 worker timeout. Copy audit báo 21 khóa production.cast của Writer. Các commit cục bộ BE cf7b4483, FE a290c572 và 79d2a3dc tiếp nối thay đổi P0 trên trungkien.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Editor quản lý và phân công thiết kế tại Series Bible, Artist theo dõi công việc của mình và mở đúng thời kỳ từ Việc của tôi. Tiến độ vẽ dùng dữ liệu chung và tách khỏi Canon. Kiểm thử backend và các màn P0 đạt.
<!-- SECTION:FINAL_SUMMARY:END -->
