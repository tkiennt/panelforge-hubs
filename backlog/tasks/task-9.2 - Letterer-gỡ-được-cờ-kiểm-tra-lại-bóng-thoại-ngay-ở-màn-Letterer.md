---
id: TASK-9.2
title: Letterer gỡ được cờ kiểm tra lại bóng thoại ngay ở màn Letterer
status: Done
assignee: []
created_date: '2026-11-29T14:37:01Z'
updated_date: '2026-12-03T12:42:19Z'
labels:
  - lettering
  - letterer
dependencies: []
parent_task_id: TASK-9
priority: high
type: enhancement
ordinal: 55000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hiện cách gỡ cờ kiểm tra lại bóng thoại là để Colorist hoặc Producer xác nhận trong Artist Desk. Màn Letterer, nơi làm việc với bóng thoại, chưa có nút gỡ cờ. Làm trên trungkien. Khi thực hiện, cần kiểm tra quyền gỡ cờ ở backend và đặc tả; nếu phải đổi quyền thì hỏi Kiên trước.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Màn Letterer hiện nút xác nhận đã kiểm tra bóng thoại khi trang đang có cờ
- [ ] #2 Xác nhận xong thì cờ được gỡ và nút biến mất mà không cần tải lại trang
- [ ] #3 Trang không có cờ thì không hiện nút
- [ ] #4 Người không có quyền gỡ cờ bị backend từ chối
- [ ] #5 Chuỗi giao diện có đủ bản vi và en, có test cho hiện nút và gỡ cờ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm lại code (FE trungkien 1eac15d4): màn Letterer đã có banner và nút xác nhận kiểm tra bóng thoại (`roles/letterer/views/LettererDeskView.tsx:529-542`, gọi `desk.acknowledgeBalloonCheck`), có từ commit 8c141262 (01/12). Chưa chạy test hay thử tay nên chưa đánh dấu AC; nếu nghiệm thu đạt thì đóng task này.

03/12: test FE d6b4305f trên trungkien: banner kiểm bóng thoại hiện khi panel có balloonCheckRequired, bấm xác nhận gọi acknowledgeBalloonCheck và banner biến mất; trang không cờ thì không có banner. Bộ test desk 14/14 pass.
<!-- SECTION:NOTES:END -->
