---
id: TASK-48
title: '[Bible] Đồng bộ trạng thái bản vẽ theo phiên bản đang xem'
status: Done
assignee:
  - Codex
created_date: '2026-12-06T05:25:48Z'
updated_date: '2026-12-06T05:48:25Z'
labels:
  - bible
  - fe
dependencies: []
references:
  - TASK-45
  - TASK-46
documentation:
  - panelforge-hub/docs/note/plans/02_BIBLE_PLAN.md
type: enhancement
ordinal: 361000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hồ sơ có thể hiển thị Chờ bản vẽ, Đã nộp và Bản thảo cùng lúc vì một số nhãn suy ra từ việc có ảnh. Hiển thị trạng thái nhất quán và phân biệt ảnh xem trước, ảnh tham chiếu với bản đã nộp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Đầu hồ sơ, tiến độ và vùng bản vẽ thể hiện đúng trạng thái của phiên bản hiện tại.
- [x] #2 Ảnh tham chiếu và tệp xem trước được nhận diện là chưa nộp; đổi phiên bản không mang theo ảnh xem trước.
- [x] #3 Khi chọn bản nộp lịch sử, ảnh và nhãn theo chính bản đó; khi nộp lần mới thao tác nhắm đúng revision.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng cùng trạng thái hiển thị cho đầu hồ sơ, thanh bàn giao và vùng bản vẽ. Tách trạng thái revision, ảnh tham chiếu, ảnh xem trước cục bộ và bản nộp lịch sử. Gắn tệp xem trước và yêu cầu nộp vào đúng revision, cập nhật từ kết quả API. Kiểm thử một bản nháp có ảnh, xem trước/hủy, đổi phiên bản, xem bản nộp lịch sử và gửi duyệt.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE 4bf4a298. Đồng bộ trạng thái đầu hồ sơ, tiến độ và bản vẽ theo phiên bản đang xem. Phân biệt ảnh tham chiếu, ảnh xem trước, bản chờ duyệt và lần nộp trước. Nộp đúng revision đang xem, cập nhật từ phản hồi API. Module Bible 144 ca và lượt chạy lại 76 ca trong hai suite trực tiếp đạt. Chromium, build và khóa dịch VI/EN đạt. Typecheck toàn FE báo lỗi thiếu Badge tại PublisherSeriesCatalogView.tsx thuộc thay đổi ngoài phạm vi.
<!-- SECTION:FINAL_SUMMARY:END -->
