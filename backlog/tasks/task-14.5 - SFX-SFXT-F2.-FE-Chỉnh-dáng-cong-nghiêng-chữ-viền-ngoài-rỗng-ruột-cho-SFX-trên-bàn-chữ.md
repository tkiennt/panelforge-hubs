---
id: TASK-14.5
title: >-
  [SFX] SFXT-F2. [FE] Chỉnh dáng cong, nghiêng chữ, viền ngoài, rỗng ruột cho
  SFX trên bàn chữ
status: Done
assignee: []
created_date: '2026-12-03T04:15:50Z'
updated_date: '2026-12-05T09:05:03Z'
labels:
  - letterer
  - sfx
  - fe
dependencies:
  - TASK-14.2
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 159000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần FE của warp tham số. Overlay (SVG) và ảnh xuất FE (Canvas 2D) phải vẽ giống ảnh xuất BE, nếu không bàn chữ và ảnh độc giả sẽ khác nhau. Làm theo hợp đồng ở plan 14_SFX_TOOL_PLAN.md §3.1, §3.2 và §3.3 mục 1, mục 3 (Lấy dáng từ bản gốc). Có thể code với mock trước, nhưng chỉ merge sau TASK-14.2 (cung cấp các trường TextStyle mới và bộ test vector dùng chung).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Khối SfxStyleControls có Dáng chữ (7 dáng), Độ cong −1..1, Nghiêng chữ −30..30°, To dần/Nhỏ dần, Giãn chữ, Viền ngoài, Rỗng ruột; chỉ lưu khi thả tay
- [x] #2 Overlay và compositePageRenderer vẽ từng grapheme theo công thức §3.2 khi Warp khác none; Warp none giữ cách vẽ cũ
- [x] #3 Vitest chạy cùng bộ test vector với BE, sai số ≤ 0.5px
- [x] #4 Bàn dịch có nút Lấy dáng từ bản gốc chép Warp, WarpAmount, Skew, Taper, Rotation sang bóng dịch
- [x] #5 Chuỗi mới có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 (verify, not handed to agy because it is already done): FE fba4b458 (SfxShapeControls with 7 shapes, warpAmount -1..1, skew -30..30, taper, letterSpacing, outer stroke, hollow; sliders save on pointerup/keyup/blur; overlay SVG + compositePageRenderer draw per grapheme through sfxWarp.ts), d1e858e2 (#4 'Lấy dáng từ bản gốc' in TranslationCellList/useTranslationDesk copies Warp/WarpAmount/Skew/Taper/Rotation; strokes drawn per pass like BE), 5f5bf392 (bend bound). All on trungkien and trungkien-ui-fix-0512. The fixture src/shared/lib/lettering/__fixtures__/sfx-warp-vectors.json is identical to the BE TestData file; tolerance is 0.5px for dy and 0.5 degrees for the angle. vi/en sfxShape: 17/17 keys; copyShape/copyShapeHint in both production.json files. Vitest on sfxWarp, SfxShapeControls, TranslationCellList, useTranslationDesk: 4 files, 41/41 pass.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE half of the SFX shape work is done. SfxShapeControls edits shape, bend, slant, taper, letter spacing, outer stroke and hollow, and saves only on release. The overlay SVG and compositePageRenderer draw each grapheme through sfxWarp.ts, which runs the same vector fixture as BE (≤0.5px). The translation desk has "Lấy dáng từ bản gốc". Strings exist in both vi and en. Commits FE fba4b458, d1e858e2, 5f5bf392. Vitest on 4 files: 41/41 pass (2026-12-05).
<!-- SECTION:FINAL_SUMMARY:END -->
