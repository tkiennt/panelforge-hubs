---
id: TASK-14.2
title: >-
  [SFX] SFXT-B1. [BE] TextStyle có dáng cong, nghiêng chữ, viền ngoài, chữ rỗng
  ruột và ảnh xuất vẽ đúng
status: Done
assignee: []
created_date: '2026-12-03T04:14:59Z'
updated_date: '2026-12-05T09:02:28Z'
labels:
  - letterer
  - sfx
  - be
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 156000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SFX manga thường uốn theo đường chuyển động, nghiêng kiểu lao tới, có viền kép hoặc rỗng ruột, cỡ to dần. TextStyle hiện chỉ có viền đơn, nên SFX luôn thẳng hàng. Warp phải là tham số (7 dáng + độ cong), không phải mesh, để overlay FE, ảnh xuất FE và ảnh xuất BE vẽ ra cùng một kết quả và chữ vẫn sửa, dịch được. Kiên đã chốt ngày 2026-12-03: làm warp (Q-T3), viền kép và rỗng ruột (Q-T4), giãn chữ (Q-T10); bóng đổ vẫn không làm. Hợp đồng trường và công thức: plan 14_SFX_TOOL_PLAN.md §3.1, §3.2 (công thức ở §3.2 là chuẩn, hub không có LETTERER_SPEC.md).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 TextStyle nhận Warp, WarpAmount, Skew, OuterStrokeColor, OuterStrokeWidth, TextOpacity, LetterSpacing, Taper đều nullable; Validated() chặn giá trị ngoài miền ở plan 14 §3.1
- [x] #2 Event cũ không có các trường này vẫn đọc được và ảnh xuất không đổi
- [x] #3 SkiaPageLetteringCompositor vẽ từng grapheme theo công thức §3.2, có ảnh golden cho 7 dáng
- [x] #4 Kiểm TEXT_OVERFLOW dùng hộp bao sau biến đổi
- [x] #5 Bộ test vector dùng chung (chữ, kiểu → toạ độ và góc từng grapheme) là file JSON trong repo BE mà FE chép sang được, xUnit chạy qua
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03: BE commit c813f72a (feature/task-14-4-be), merged into trungkien b4b2771f (not pushed). The merge also brought in 808d2e2f (gloss, TASK-14.3) and 643ad9fa (SFX_NEAR_PANEL_EDGE, TASK-14.7) from the same branch.
- #1: TextStyle got 8 nullable fields + Validated() (hollow text needs a stroke).
- #2: fields default to null; with no glyph effect, drawing takes the old path (existing SkiaPageLetteringCompositorTests still pass).
- #5: SfxWarp.cs implements plan §3.2; vectors at test/PanelForge.UnitTests/TestData/sfx-warp-vectors.json (6 shapes × 5 points), SfxWarpTests.
- Draw: SkiaPageLetteringCompositor.DrawGlyphLine draws each grapheme (StringInfo), u = glyph centre / line width, angle uses line width; skew, letter spacing, taper, outer stroke, TextOpacity.
- Narrow tests: SfxWarp|SkiaPageLetteringCompositor|SfxGloss|TextStyle = 48/48 pass.
- STILL OPEN #3: only smoke render tests per shape (SkiaSfxWarpRenderTests), no golden images yet.
- STILL OPEN #4: wrapping/overflow in the BE renderer measures with GlyphMaxScale (taper, bulge), but TEXT_OVERFLOW in LetteringWarningRules does not use the bounding box after the transform yet.
- The FE half (TASK-14.5) sits uncommitted in worktree panelforge-agent-task-14-4/panelforge-fe: sfxWarp.ts + tests on the same JSON, overlay SVG per grapheme, Canvas export, SfxShapeControls, locales; the 'Lấy dáng từ bản gốc' button is not done.

2026-12-05 (verify, no new code): #3 and #4 were already delivered by BE 6aa680a4 on trungkien (golden PNGs for 7 shapes in test/PanelForge.UnitTests/TestData/sfx-golden, SkiaSfxWarpGoldenTests; TEXT_OVERFLOW via SfxWarp.GlyphBounds in LetteringWarningRules, SfxWarpedOverflowTests) but the ACs were never ticked. Re-checked: dotnet build OK; filter SfxWarp|SkiaPageLetteringCompositor|SfxGloss|TextStyle|SkiaSfxWarpGolden = 63/63 pass. Tolerance is per-channel 48 with max 0.2% differing pixels, not the ±1px of plan 12 Q9 (anti-aliasing differs between machines). Remaining: the FE half TASK-14.5.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
BE half of the SFX shape work is done. TextStyle has 8 nullable fields (warp, skew, outer stroke, hollow, spacing, taper) with Validated(). SkiaPageLetteringCompositor draws each grapheme using the plan 14 §3.2 formula. Golden PNGs exist for the 7 shapes (c813f72a/b4b2771f, 6aa680a4). TEXT_OVERFLOW measures the bounding box after the warp. The shared vector JSON is in the repo for the FE to copy. Filter SfxWarp|SkiaPageLetteringCompositor|SfxGloss|TextStyle|SkiaSfxWarpGolden: 63/63 pass (2026-12-05). The FE half continues in TASK-14.5.
<!-- SECTION:FINAL_SUMMARY:END -->
