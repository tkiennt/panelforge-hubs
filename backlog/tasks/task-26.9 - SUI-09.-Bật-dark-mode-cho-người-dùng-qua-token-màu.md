---
id: TASK-26.9
title: SUI-09. Bật dark mode cho người dùng qua token màu
status: To Do
assignee: []
created_date: '2026-12-03T04:18:35Z'
labels:
  - frontend
  - SUI
  - dark-mode
dependencies:
  - TASK-26.2
  - TASK-26.3
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-26
priority: medium
type: feature
ordinal: 165000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lead chốt 2026-12-03 (QĐ-3, plan 13 §4): cho phép dark mode. Hiện dark mode không bật được: `index.html` cố định `data-theme="light"` và không code nào đổi sang `dark`, nên ~1075 class `dark:` không có tác dụng. Token tối đã có ở `styles/tokens/studio-tokens.css` và `@custom-variant dark` ở `styles/index.css`. Phần lớn màn hình dùng màu cứng (`bg-white` 1062 chỗ/224 file, 3318 class hex; chỉ 81/428 file có `dark:`), nên làm qua token chứ không rải `dark:` từng file. Chia 4 bước 09a hạ tầng, 09b token+primitive (cùng SUI-02/03), 09c đổi màn hình theo role (gộp với SUI-06/07 cùng role), 09d nghiệm thu — chi tiết plan 13 SUI-09. Vùng canvas trang truyện luôn nền trắng; theme sidebar `--sb-*` không bị đè.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Người dùng chọn được Sáng / Tối / Theo hệ thống trong menu người dùng; mặc định Sáng; lựa chọn được lưu giữa các lần mở
- [ ] #2 Theme được đặt trước khi React chạy, không nháy trắng khi tải trang ở chế độ tối
- [ ] #3 Chế độ Theo hệ thống đổi theo `prefers-color-scheme` khi hệ điều hành đổi
- [ ] #4 Primitive `shared/ui`, `dashboard/`, `charts/` dùng token và đạt tương phản chữ ≥ 4.5:1 ở cả hai chế độ
- [ ] #5 Mọi role (shell, producer, editor, writer, artist, letterer, publisher, admin, reader, guest) hiển thị đúng ở chế độ tối; vùng canvas trang truyện giữ nền trắng
- [ ] #6 Bốn theme sidebar paper, ink, ocean, plum vẫn đúng ở cả hai chế độ
- [ ] #7 Nút chọn theme ẩn sau cờ cho tới khi các màn chính xong; chuỗi có đủ vi/en
- [ ] #8 Có test cho hạ tầng theme và ảnh chụp sáng/tối từng role
<!-- AC:END -->
