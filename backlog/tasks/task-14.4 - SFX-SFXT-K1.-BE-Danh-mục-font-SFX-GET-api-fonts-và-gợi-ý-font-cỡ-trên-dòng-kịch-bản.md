---
id: TASK-14.4
title: >-
  [SFX] SFXT-K1. [BE] Danh mục font SFX (GET /api/fonts) và gợi ý font/cỡ trên
  dòng kịch bản
status: Done
assignee: []
created_date: '2026-12-03T04:15:01Z'
updated_date: '2026-12-06T06:24:17Z'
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
Thu hẹp phạm vi theo Q-T17 (gỡ kho SFX hệ thống ở bc369916 + f24df53b): không lưu bảng sfx_entries/sfx_variants hay API Admin. Chỉ giữ lại danh mục font cố định trong mã nguồn (FontCatalog phát qua GET /api/fonts) kèm hệ số bậc cỡ S/M/L/XL và trường gợi ý SfxFontFamily/SfxSizeLevel trên ScriptLine (c098f5fc).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Danh mục font (FontCatalog) thay AllowedFonts, phát qua GET /api/fonts kèm hệ số bậc cỡ S/M/L/XL và khoảng cỡ 14..160
- [x] #2 ScriptLine Kind Sfx lưu được SfxFontFamily và SfxSizeLevel (nullable); kịch bản đóng băng thì không đổi được
- [x] #3 Bổ sung file TTF và OFL trong Exports/Fonts cho font SFX mới; font thiếu hệ chữ của ngôn ngữ bị Validated() từ chối
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Q-T1..Q-T15 đã chốt 2026-12-03 (plan 14 §6). Bậc cỡ S 0.025 · M 0.04 · L 0.06 · XL 0.085 × chiều cao trang (trang dọc: × chiều cao khung). Font đợt đầu: Bangers, Dela Gothic One + 4–6 font ứng viên ở §3.7 có subset vietnamese. Thêm giá trị SfxLibrary vào enum TranslationProvider (Q-T9) cho TASK-14.8 dùng.

2026-12-03 (worktree panelforge-agent-task-14-4, branch feature/task-14-4-be, commit 66611dc4, chưa merge/push): SfxEntry/SfxVariant + migration 20261203150000_AddSfxLibrary, seed 55 mục vi/en (Bangers/Patrick Hand), FontCatalog thay TextStyle.AllowedFonts (4 font hiện có), API /api/sfx-library (entries search, fonts; Admin POST/PUT/archived, 409 theo Version). dotnet build xanh, chưa chạy test. Còn lại: ScriptLine.SfxEntryId/SfxFontFamily/SfxSizeLevel (gộp vào TASK-14.11), font SFX mới (Dela Gothic One…) cần user cho phép tải TTF, trường Style gợi ý của biến thể, giá trị enum TranslationProvider.SfxLibrary.

2026-12-05 đối chiếu code trungkien (session Bible audit): 66611dc4/4ce05e6b đã gộp kho SFX, nhưng bc369916 `refactor(script): remove system SFX library and keep the font catalog` đã GỠ kho SFX có chủ đích (Q36: không có kho SFX để tra) — bảng sfx_entries/sfx_variants, API Admin, seeder và liên kết SfxEntryId không còn. Vì vậy AC #1–#4 không đúng với code hiện tại, không tick. AC #5 làm một phần: FontCatalog (vai trò + hệ chữ) thay AllowedFonts, phát qua GET /api/fonts (FontsController); CHƯA có font SFX mới (Dela Gothic One…) và TextStyle.Validated() CHƯA từ chối font thiếu hệ chữ của ngôn ngữ. AC #6 một phần: ScriptLine có SfxFontFamily/SfxSizeLevel (c098f5fc, kiểm IsSfxFont), không có SfxEntryId (đã bỏ). AC #7: chưa có test cho tìm kiếm/quyền Admin/kiểm font theo hệ chữ. Đề nghị Kiên: viết lại AC theo phạm vi mới (chỉ danh mục font + gợi ý SFX trên dòng) hoặc đóng task với ghi chú đổi phạm vi.

2026-12-06: Đã viết lại tiêu đề/AC khớp phạm vi mới (bỏ kho SFX hệ thống).

2026-12-06 (thread SFX): AC #1 xác minh trong code: FontCatalog + GET /api/fonts (FontsController) trả SfxSizeFractions và Min/MaxFontSize 14..160. AC #3: BE c845a8f7 thêm Dela Gothic One (OFL, chỉ SFX, latin/vietnamese/japanese) kèm DelaGothicOne-Regular.ttf + OFL-delagothicone.txt; TextStyle.Validated(language) từ chối font thiếu hệ chữ của ngôn ngữ (lớp dịch truyền ngôn ngữ của lớp, lớp gốc truyền ngôn ngữ studio). FontCatalogTests (file TTF, bậc cỡ, DTO, hệ chữ). FE 34a8cbf3 nạp Dela Gothic One từ Google Fonts. Chưa thêm 4–6 font ứng viên còn lại (Q-T15), cần kiểm bằng mắt dấu tiếng Việt.
<!-- SECTION:NOTES:END -->
