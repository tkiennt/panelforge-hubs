---
id: TASK-14.4
title: >-
  [SFX] SFXT-K1. [BE] Kho SFX nhỏ dùng chung cả hệ thống, danh mục font và liên
  kết dòng kịch bản
status: In Progress
assignee: []
created_date: '2026-12-03T04:15:01Z'
updated_date: '2026-12-05T09:02:33Z'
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
Q-T1..Q-T15 đã chốt 2026-12-03 (plan 14 §6). Bậc cỡ S 0.025 · M 0.04 · L 0.06 · XL 0.085 × chiều cao trang (trang dọc: × chiều cao khung). Font đợt đầu: Bangers, Dela Gothic One + 4–6 font ứng viên ở §3.7 có subset vietnamese. Thêm giá trị SfxLibrary vào enum TranslationProvider (Q-T9) cho TASK-14.8 dùng.

2026-12-03 (worktree panelforge-agent-task-14-4, branch feature/task-14-4-be, commit 66611dc4, chưa merge/push): SfxEntry/SfxVariant + migration 20261203150000_AddSfxLibrary, seed 55 mục vi/en (Bangers/Patrick Hand), FontCatalog thay TextStyle.AllowedFonts (4 font hiện có), API /api/sfx-library (entries search, fonts; Admin POST/PUT/archived, 409 theo Version). dotnet build xanh, chưa chạy test. Còn lại: ScriptLine.SfxEntryId/SfxFontFamily/SfxSizeLevel (gộp vào TASK-14.11), font SFX mới (Dela Gothic One…) cần user cho phép tải TTF, trường Style gợi ý của biến thể, giá trị enum TranslationProvider.SfxLibrary.

2026-12-05 đối chiếu code trungkien (session Bible audit): 66611dc4/4ce05e6b đã gộp kho SFX, nhưng bc369916 `refactor(script): remove system SFX library and keep the font catalog` đã GỠ kho SFX có chủ đích (Q36: không có kho SFX để tra) — bảng sfx_entries/sfx_variants, API Admin, seeder và liên kết SfxEntryId không còn. Vì vậy AC #1–#4 không đúng với code hiện tại, không tick. AC #5 làm một phần: FontCatalog (vai trò + hệ chữ) thay AllowedFonts, phát qua GET /api/fonts (FontsController); CHƯA có font SFX mới (Dela Gothic One…) và TextStyle.Validated() CHƯA từ chối font thiếu hệ chữ của ngôn ngữ. AC #6 một phần: ScriptLine có SfxFontFamily/SfxSizeLevel (c098f5fc, kiểm IsSfxFont), không có SfxEntryId (đã bỏ). AC #7: chưa có test cho tìm kiếm/quyền Admin/kiểm font theo hệ chữ. Đề nghị Kiên: viết lại AC theo phạm vi mới (chỉ danh mục font + gợi ý SFX trên dòng) hoặc đóng task với ghi chú đổi phạm vi.
<!-- SECTION:NOTES:END -->
