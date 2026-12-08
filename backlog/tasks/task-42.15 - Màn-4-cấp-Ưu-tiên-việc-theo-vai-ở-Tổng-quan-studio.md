---
id: TASK-42.15
title: '[Màn 4 cấp] Ưu tiên việc theo vai ở Tổng quan studio'
status: Done
assignee:
  - codex
created_date: '2026-12-06T05:32:48Z'
updated_date: '2026-12-06T05:49:51Z'
labels: []
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 362000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấp 2 cần cho người dùng thấy việc quyết định trước trong studio: Producer xử lý series có rủi ro, Editor duyệt, Publisher phát hành, Writer/Artist/Letterer mở việc của mình.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer thấy series có rủi ro ở trên cùng và có thể mở đúng series hoặc danh sách việc liên quan.
- [x] #2 Editor thấy hàng chờ duyệt và Publisher thấy hàng chờ phát hành trong studio hiện tại ở trên cùng.
- [x] #3 Các vai sáng tác thấy Việc của tôi ở trên cùng trong studio hiện tại; kiểm logic và VI/EN, bỏ kiểm tra giao diện theo yêu cầu.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Tổng quan Producer: đặt danh sách series có rủi ro ngay sau tiêu đề. Xếp việc/chương quá hạn trước chương sắp tới hạn trong 7 ngày, ghi rõ tín hiệu và dẫn vào đúng series. Dùng chương và tiến độ đã tải.
2. Tổng quan Editor: đưa hàng chờ duyệt đã có lên trước KPI và danh sách series; giữ phạm vi studio, điều hướng hiện có và một chỗ báo lỗi/tải lại.
3. Tổng quan Publisher: đặt bản xem trước chương đã bàn giao chờ phát hành ở trên danh mục, dùng API hàng chờ với workspace trên route, mỗi dòng mở quản lý phát hành chương và có link toàn bộ hàng chờ.
4. Tổng quan Writer/Artist/Letterer: đặt Việc của tôi trước các khối hỗ trợ, đưa các KPI lọc vào trong khối và chỉ hiển thị hạn bổ sung. Kiểm thử logic đích, typecheck và VI/EN. Bỏ kiểm tra giao diện theo yêu cầu.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Producer: series có chương, việc hoặc yêu cầu sửa quá hạn đứng trước các series có chương đến hạn trong 7 ngày; dùng tiến độ/chương đã tải, có link tổng quan series, báo dữ liệu thiếu.

Editor: hàng Chờ bạn duyệt có sẵn đứng trước KPI, tiếp tục sử dụng hàng đợi và deep link theo studio.

Publisher: tối đa 8 chương nguồn đã bàn giao có trạng thái ChapterApproved, tổng số từ API và khóa truy vấn theo studio; liên kết đến Ấn bản & giá của chương và hàng chờ đầy đủ.

Writer/Artist/Letterer: Việc của tôi đứng đầu, KPI nằm trong khối việc, Xem tất cả giữ bộ lọc và danh sách hạn bổ sung bỏ các dòng đã xuất hiện trong bản xem trước.

42 test logic, typecheck, i18n VI/EN và git diff --check đều đạt. Bỏ kiểm tra giao diện theo yêu cầu. Commit FE b4d19ff1 trên trungkien.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tổng quan studio cấp 2 nay có khối ưu tiên theo vai ngay sau tiêu đề trang. Tái dùng dữ liệu, component và đích thao tác hiện có.
<!-- SECTION:FINAL_SUMMARY:END -->
