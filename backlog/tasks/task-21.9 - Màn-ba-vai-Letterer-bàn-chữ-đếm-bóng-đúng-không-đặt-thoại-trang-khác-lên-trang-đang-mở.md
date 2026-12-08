---
id: TASK-21.9
title: >-
  [Màn ba vai] Letterer: bàn chữ đếm bóng đúng, không đặt thoại trang khác lên
  trang đang mở
status: Done
assignee:
  - Codex
created_date: '2026-12-02T16:56:29Z'
updated_date: '2026-12-05T09:00:19Z'
labels:
  - letterer
  - fe
dependencies: []
parent_task_id: TASK-21
priority: high
type: bug
ordinal: 201000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Audit 02/12, bàn chữ /series/{id}/letterer/desk?chapter=…&page=2 (Dragonball Ch.3, letterer@ seed). Thanh trên ghi "Trang 2 · 5/5 đã đặt" nhưng danh sách trang bên trái ghi "Trang 2 · 0/5 bóng · Đang làm": hai số mâu thuẫn trên cùng màn. Ngăn "Thoại & SFX" của Trang 2 có cả dòng 16, 17 thuộc "TRANG 3 · KHUNG 3", và hai bóng này đang nằm trên khung 3 của Trang 2, đè lên chữ vẽ sẵn ("Bây giờ đi ăn được chưa?", "Được rồi, đồ ham ăn!"). Nút "Vùng cấm (0)" tô cam đặc như nút chính, tranh chỗ với "Nộp duyệt chữ". Mỗi dòng thoại có hậu tố "(Mặc định)" của biến thể nhân vật, gây rối. Có thể là dữ liệu seed đặt nhầm trang; người làm cần xác minh trước khi sửa code, và nếu là dữ liệu thì bàn chữ vẫn phải cảnh báo dòng thuộc trang khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Số bóng đã đặt của một trang giống nhau ở thanh trên và danh sách trang
- [x] #2 Ngăn Trang này chỉ liệt kê dòng kịch bản của trang đang mở; dòng của trang khác đã bị đặt lên trang này được đánh dấu cảnh báo kèm cách gỡ
- [x] #3 Nút Vùng cấm dùng kiểu nút phụ; Nộp duyệt chữ là nút chính duy nhất trên thanh trên
- [x] #4 Hậu tố biến thể nhân vật chỉ hiện khi khác biến thể mặc định
- [x] #5 Ghi vào task nguyên nhân (dữ liệu hay code) của ca Dragonball Ch.3 Trang 2
- [x] #6 Test cho đếm bóng theo trang và lọc dòng theo trang
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dùng cùng phép đếm line và bóng đúng trang cho header/sidebar. Chặn đặt line có vị trí trang khác. Hiện cảnh báo và nút gỡ cho bóng sai trang được lưu. Giữ dữ liệu seed trong lúc kiểm tra. Điều chỉnh nút Vùng cấm và biến thể mặc định. Thêm test hồi quy.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Xác minh qua API localhost ngày 03/12 bằng Letterer seed: Dragonball Ch.3 Trang 2 có hai bóng SPEECH_BALLOON đã lưu nối scriptLine thứ tự 29 và 30. Cả hai line có pageNumber=3, panelNumber=3 từ endpoint Scene. Trang 3 không có bóng liên kết. Đây là dữ liệu gắn sai trang đã lưu. Code cũng đếm khác phạm vi: header dùng linkedScriptLineIds toàn chương, sidebar lọc theo page.

Playwright 1440×900 xác nhận thanh trên và danh sách cùng 0/5. Giao diện cảnh báo 2 bóng sai trang và có 2 nút Gỡ bóng. Không gỡ hai bóng trong lần nghiệm thu để giữ ca dữ liệu mẫu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Dữ liệu seed đã lưu hai bóng từ Trang 3 Khung 3 trên Trang 2. Thanh trên và danh sách dùng cùng bộ đếm theo trang, hiện 0/5; có hai cảnh báo và nút gỡ. Chặn đặt dòng khác trang, hạ nút Vùng cấm và ẩn hậu tố mặc định. Giữ nguyên hai bóng khi kiểm thử.
<!-- SECTION:FINAL_SUMMARY:END -->
