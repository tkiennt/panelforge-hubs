---
id: TASK-11.1
title: >-
  [Letterer] lt-00. Chốt 4 điểm nghiệp vụ của LETTERER_SPEC §5 (5.1, 5.2, 5.3,
  5.9)
status: Done
assignee: []
created_date: '2026-11-30T09:49:48Z'
updated_date: '2026-12-05T08:54:56Z'
labels:
  - letterer
  - decision
dependencies: []
parent_task_id: TASK-11
ordinal: 251000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chờ Kiên chốt; chưa chốt thì làm theo phương án mặc định. 5.1 Việc của tôi xuyên studio: mặc định chỉ workspace hiện tại (B: màn /me/work dùng GET /api/me/work, làm sau). 5.2 Nộp bản dịch theo trang: mặc định nộp cả edition (backend chỉ hỗ trợ cả bản; liên quan TASK-10.1/10.6). 5.3 Phản đối yêu cầu sửa trên ô lưới V3: ẩn đến khi có C2e/C2b. 5.9 Bàn chữ: tách hook useLetteringDesk khỏi ArtistDeskView (~4.470 dòng); nếu rủi ro thì prop layout="letterer" (OCP).
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Kiên chốt 30/11: (5.1) thêm màn /me/work gộp nhiều studio, có đường dẫn vào từng studio, làm sau → TASK-11.8 lt-06. (5.2) nộp bản dịch từng trang → BE theo TASK-10.6 (agy), FE L06/L12 theo trang. (5.3) giao agy tạo API phản đối/giữ yêu cầu cho CR ô lưới V3 → TASK-11.9 lt-be1. (5.9) tách luôn hook useLetteringDesk; bàn Artist sau chỉ 2 giai đoạn — task riêng DRAFT-1, worktree riêng, Kiên kiểm thử trước khi merge. Đã ghi vào LETTERER_SPEC.md §5.
<!-- SECTION:NOTES:END -->
