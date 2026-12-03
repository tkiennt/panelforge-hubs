---
id: TASK-14.4
title: >-
  SFXT-K1. [BE] Kho SFX nhỏ dùng chung cả hệ thống, danh mục font và liên kết
  dòng kịch bản
status: To Do
assignee: []
created_date: '2026-12-03T04:15:01Z'
updated_date: '2026-12-03T04:27:22Z'
labels:
  - sfx
  - be
  - db
  - writer
  - letterer
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: high
type: feature
ordinal: 158000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-03: một kho SFX nhỏ (khoảng 40–80 mục) dùng chung cả hệ thống, chỉ Admin soạn, bảng dữ liệu riêng (không dùng Bible hay TypographyPreset). Trọng tâm là khi nhập SFX chọn được font và chỉnh được cỡ. Hiện font bị khoá cứng ở 4 font trong TextStyle.AllowedFonts, dòng kịch bản Sfx không mang font/cỡ, và không có nơi tra các SFX hay dùng. Thiết kế: plan 14_SFX_TOOL_PLAN.md §3.0 (SfxEntry, SfxVariant, bậc cỡ S/M/L/XL, liên kết ScriptLine) và §3.7 (danh mục font). Không thêm vai trò, không thêm state machine.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có entity SfxEntry và SfxVariant theo plan 14 §3.0 kèm migration; mỗi ngôn ngữ của một mục có đúng một biến thể chính, biến thể bắt buộc có FontFamily và SizeLevel
- [ ] #2 Seed idempotent 40–80 mục do đội tự soạn, mỗi mục có biến thể vi và en; không chép dữ liệu từ comicbookfx.com hay JADED
- [ ] #3 API tìm kiếm theo chữ, phiên âm, nghĩa, loại, ngôn ngữ cho mọi người dùng đã đăng nhập; Create/Update/Archive mục và biến thể chỉ Admin, sửa lệch Version trả 409
- [ ] #4 Mục đã được tham chiếu chỉ lưu trữ được, không xoá cứng
- [ ] #5 Danh mục font thay AllowedFonts, có hệ chữ và vai trò từng font, phát qua API GetFontCatalog; font SFX mới có file TTF và OFL trong Exports/Fonts; font không có hệ chữ của ngôn ngữ bị Validated() từ chối
- [ ] #6 ScriptLine Kind Sfx lưu được SfxEntryId, SfxFontFamily, SfxSizeLevel (nullable); kịch bản đóng băng thì không đổi được
- [ ] #7 xUnit cho tìm kiếm, quyền Admin, kiểm font theo hệ chữ và đọc event/dòng kịch bản cũ
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Không chờ TASK-14.10: Q-T1/Q-T2 đã chốt. Q-T14 (hệ số bậc cỡ) và Q-T15 (danh sách font đợt đầu) dùng số đề xuất trong plan 14 §3.0/§3.7, chỉnh khi Kiên chốt.
<!-- SECTION:NOTES:END -->
