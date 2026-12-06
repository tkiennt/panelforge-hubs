---
id: TASK-42.14
title: '[Màn 4 cấp] Ưu tiên bảng chương ở Tổng quan series'
status: Done
assignee:
  - codex
created_date: '2026-12-06T05:18:25Z'
updated_date: '2026-12-06T05:29:58Z'
labels: []
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 360000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tiếp nối mẫu Khung chương CTR-42.13 cho Writer, Artist và Letterer. Người dùng cần biết việc của mỗi chương đang chờ ai hoặc công đoạn nào, hạn nào áp dụng và nơi mở thao tác kế tiếp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bảng chương đứng trước danh sách việc và khối tổng hợp, với cột chờ, hạn và thao tác đọc được bằng bàn phím.
- [x] #2 Thao tác điều hướng đúng theo vai, nhiệm vụ và trạng thái của chương. Trạng thái chờ hoặc thiếu dữ liệu có lối xem an toàn.
- [x] #3 Kiểm tra logic và khóa dịch VI/EN theo phạm vi thay đổi. Người dùng yêu cầu bỏ qua kiểm tra giao diện.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Đưa bảng chương của Writer/Artist/Letterer lên ngay sau tiêu đề. Gom giai đoạn và số việc vào ô chương, giữ cột chờ, hạn và hành động rõ ràng.
2. Dùng dữ liệu task board để xác định người/công đoạn chặn và Việc của tôi để chọn thao tác đến bàn viết, vẽ, đặt chữ hoặc bản dịch. Khi chưa thể làm, dẫn tới tab kịch bản, lưới/tiến độ hoặc phần xem liên quan.
3. Kiểm logic thuần, typecheck và i18n VI/EN. Bỏ bước kiểm tra giao diện theo yêu cầu.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Bảng chương là khối đầu sau tiêu đề của Tổng quan series Writer/Artist/Letterer. Bốn cột Chương, Đang chờ, Hạn và Thao tác tiếp theo. Liên kết thao tác là link có nhãn theo chương. Giai đoạn và tiến độ phần của tôi nằm trong ô chương.

Chọn bàn làm việc theo Việc của tôi và đối chiếu công đoạn chặn từ Bảng việc. Kịch bản chờ duyệt dẫn đến tab Kịch bản; trang vẽ/đặt chữ chỉ mở bàn trực tiếp khi có trang làm được; ấn bản còn khóa dẫn đến tab Bản dịch. Chương nguồn đã phát hành vẫn xuất hiện nếu Letterer còn ấn bản đang xử lý.

15 test logic trên contributorSeriesModel và myTodos đạt. Typecheck, i18n VI/EN và git diff --check đạt. Bỏ qua kiểm tra hiển thị và các test render UI theo yêu cầu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tổng quan series đưa bảng chương và thao tác theo vai lên trước các khối tổng hợp. Dùng dữ liệu hiện có để hiển thị người/công đoạn đang chờ, phân biệt hạn việc cá nhân với ngày phát hành và điều hướng đến việc hoặc tab theo dõi phù hợp.
<!-- SECTION:FINAL_SUMMARY:END -->
