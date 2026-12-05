---
id: TASK-42.12
title: >-
  [Màn 4 cấp] CTR-12. [Docs+BE+FE] Publisher là vai cấp studio: sửa spec, đưa
  vào mô hình cấp
status: To Do
assignee: []
created_date: '2026-12-05T08:28:27Z'
updated_date: '2026-12-05T09:03:45Z'
labels:
  - publisher
  - docs
  - be
  - fe
dependencies: []
references:
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - TASK-16.10
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 353000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 05/12 (K4): Publisher là vai cấp studio, không còn là vai cấp hệ thống như trước. Hiện trạng: spec V2.6 (Module 5 §356, BR-32, BR-33(3) "Publisher duy nhất của nền tảng") ghi Publisher là vai trò hệ thống do Admin tạo, quyền phát hành cấp theo Studio (Q12 sửa 2026-12-03, IMP-0.4, TASK-16.10); BE dùng `SystemRole.Publisher` (`WorkspaceRole.Publisher` đã Obsolete); FE có cổng riêng `/publisher/*` (desk, series, revenue) ngoài mô hình studio. Việc: (1) chốt với Kiên nghĩa của "vai cấp studio" (Publisher là thành viên studio như Producer/Member, hay vẫn là tài khoản hệ thống nhưng làm việc trong khung studio đã cấp) rồi ghi Nhật ký quyết định spec và sửa các đoạn mâu thuẫn; (2) BE: phạm vi dữ liệu theo studio, không đổi máy trạng thái phát hành; (3) FE: Publisher vào mô hình cấp theo plan 17 §3.7 (cấp 1 studio đã cấp, cấp 2 Tổng quan · Việc của tôi = Chờ phát hành · Lịch phát hành · Doanh thu, cấp 3 Tổng quan series · Ấn bản & giá · Doanh thu, cấp 4 tab Ấn bản & phát hành trong khung chương chung); route `/publisher/*` cũ chuyển hướng 1 bước. Sidebar Publisher thêm vào buildNav (CTR-08) theo thoả thuận với phiên Share UI.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Spec V2.6 có dòng Nhật ký quyết định cho K4 và các đoạn Module 5, BR-32, BR-33 không còn mâu thuẫn
- [ ] #2 BE: Publisher chỉ thấy và thao tác trên studio của mình; test BE theo module release đạt; không đổi máy trạng thái
- [ ] #3 FE: Publisher đi qua cấp 1 → 2 → 3 → 4 với sidebar theo plan 17 §3.7; đường dẫn /publisher/* cũ chuyển hướng đúng
- [ ] #4 Kiểm trình duyệt 1440 với publisher@ seed
<!-- AC:END -->
