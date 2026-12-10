---
id: TASK-77.1
title: >-
  [Màn 4 cấp] CUX-01. [FE] Link từ Việc của tôi và khung chương mở bàn vẽ đúng
  công đoạn
status: Done
assignee: []
created_date: '2026-12-10T09:09:41Z'
updated_date: '2026-12-10T09:42:31Z'
labels:
  - artist
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: high
type: bug
ordinal: 469000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Trên app thật (Artist seed): bấm "Bắt đầu" ở dòng "Đi nét · Dragonball Ch.7" trong /my-work thì bàn vẽ mở ở "1. Phác thảo (đang làm)", không có thông báo. Nguyên nhân thấy khi audit: hàm dựng link bàn vẽ ghi tham số `stage=` (`app/routePaths.ts:141`), còn bàn vẽ chỉ đọc `stageId` (`roles/artist/views/ArtistDeskView.tsx:208`). Vì vậy mọi link mang công đoạn đều mất công đoạn: link từ Việc của tôi, từ khung chương và từ Lưới chương. Artist làm nhiều công đoạn cùng trang sẽ mở nhầm lớp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Link từ /my-work, tab Vẽ của khung chương và Lưới chương mở bàn vẽ đúng công đoạn của dòng được bấm
- [x] #2 Khi công đoạn đó chưa mở được, bàn vẽ vẫn hiện công đoạn đó ở chế độ chỉ đọc kèm lý do (chờ công đoạn nào được duyệt), không tự nhảy sang công đoạn khác
- [x] #3 Link cũ còn dùng `stageId` vẫn mở đúng
- [x] #4 Có test cho đường từ URL dựng bởi hàm link tới công đoạn được chọn trên bàn vẽ
<!-- AC:END -->
