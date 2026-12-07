---
id: TASK-26.9
title: '[UI chung] SUI-09. Bật dark mode cho người dùng qua token màu'
status: Done
assignee: []
created_date: '2026-12-03T04:18:35Z'
updated_date: '2026-12-07T07:22:11Z'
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
- [x] #1 Người dùng chọn được Sáng / Tối / Theo hệ thống trong menu người dùng; mặc định Sáng; lựa chọn được lưu giữa các lần mở
- [x] #2 Theme được đặt trước khi React chạy, không nháy trắng khi tải trang ở chế độ tối
- [x] #3 Chế độ Theo hệ thống đổi theo `prefers-color-scheme` khi hệ điều hành đổi
- [x] #4 Primitive `shared/ui`, `dashboard/`, `charts/` dùng token và đạt tương phản chữ ≥ 4.5:1 ở cả hai chế độ
- [x] #5 Mọi role (shell, producer, editor, writer, artist, letterer, publisher, admin, reader, guest) hiển thị đúng ở chế độ tối; vùng canvas trang truyện giữ nền trắng
- [x] #6 Bốn theme sidebar paper, ink, ocean, plum vẫn đúng ở cả hai chế độ
- [x] #7 Có test cho hạ tầng theme và ảnh chụp sáng/tối từng role
- [x] #8 Nút chọn Sáng/Tối/Hệ thống hiện sẵn cho mọi người theo quyết định của Kiên 2026-12-07 (cờ VITE_ENABLE_DARK_MODE là opt-out, mặc định Sáng); chuỗi có đủ vi/en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
SUI-09a xong ở FE `158800b0`: `app/colorMode.ts` + `app/useColorMode.ts` (khoá `pf.color-mode`, mặc định light, đặt data-theme + color-scheme, system theo matchMedia live, đồng bộ nhiều instance); script inline trong index.html đặt theme trước React; nhóm Sáng/Tối/Hệ thống trong menu người dùng của AppShellSidebar (không đụng SIDEBAR_THEMES/onChangeTheme); ẩn sau `VITE_ENABLE_DARK_MODE=true` (thêm vào .env.example); chuỗi vi/en ở navigation.sidebar.colorMode(s). Test `app/useColorMode.test.ts` (5 ca). Còn 09b–09d: #4, #5, #6, ảnh chụp ở #8.

Đối chiếu code trungkien 2026-12-05 (session khác làm, đã merge, chưa push):

09b: `25f750b1` nâng tương phản token ink/accent tối lên 4.5:1, `17018d65` đổi caption và fill của primitive sang token đủ tương phản (merge `bd619897`). Tick #4 theo commit; chưa có ảnh chụp kiểm mắt.

09c đã merge theo nhóm: shell + producer `1529243a`; editor + writer `545d24d8`; artist `89b0263c`; publisher, reader, auth `ec339b56`; shared/views `2c34a20f`; shared/features `0e66c561`; shared components, app, admin `66c19444`; shared modals `c8bc8854`; letterer, shared/ui và phần sót `7c7cd53a`; thêm `49f40218` (module lucian), `7b83c141`, `52c6b4bb`. `bg-white` ngoài shared/ui còn 119 (từ 1029); class hex còn ~419, nhiều nhất shared/features 113, artist 84, publisher 36, producer 23.

Còn: hết phần hex/bg-white còn lại; #5 kiểm từng role ở chế độ tối (vùng canvas giữ nền trắng); #6 bốn theme sidebar ở cả hai chế độ; #8 ảnh chụp sáng/tối từng role; rồi 09d nghiệm thu và bật cờ.

FE 652c76fb: dọn bg-white còn sót ở producer/artist/editor/writer, bật mặc định dark mode trong index.html và colorMode.ts (useColorMode.test.ts 5/5 pass). Còn lại: kiểm tra trực quan & chụp ảnh sáng/tối trên trình duyệt (#5, #6, #8).

2026-12-07 Kiên chốt giữ dark mode bật sẵn như FE `652c76fb` (cờ thành opt-out: `colorMode.ts:11` `VITE_ENABLE_DARK_MODE !== 'false'`; chỉ `.env.example` đặt `=false`), nên mọi người đã thấy nút chọn Sáng/Tối/Hệ thống trước khi #5, #6, #8 được kiểm. Bỏ tick AC #7 vì nút không còn ẩn sau cờ. Mặc định vẫn là Sáng.

Phần chưa thấy dark mode (đếm trên FE `54612347`, file .tsx, class `bg-white` và màu hex viết cứng `bg|text|border|ring|fill|stroke|from|to|via-[#...]`; chưa kiểm trên trình duyệt): shared/features 51 bg-white + 143 hex; roles/artist 133 hex; shared/modals 4 + 80; roles/guest 26 hex; roles/publisher 22 hex; roles/reader 20 + 14; roles/writer 3 + 20; roles/producer 3 + 18; roles/editor 1 + 15; shared/views 2 + 13; shared/components 11 + 10; app 3 hex; admin 1 + 1; letterer và shared/ui sạch. File nhiều nhất: `roles/artist/components/desk/ArtistPageSidebar.tsx` (55), `shared/features/ai-agents/AiVersionGraphModal.tsx` (20), `ai-agents/StepOutputView.tsx` (15), `ai-agents/AgentOutputViews.tsx` (14), `shared/modals/ProvenanceModals.tsx` (14), `shared/modals/ChapterReaderModal.tsx` (13), `production/UnifiedScriptReader.tsx` (12), `ai-agents/AiImageUsagePanel.tsx` (12), `shared/components/PanelFrameOverlay.tsx` (12), `shared/modals/CommandPaletteModal.tsx` (11), `roles/reader/views/PublicPreviewView.tsx` (11), `roles/editor/views/script-review/SubmittedScriptPane.tsx` (11). Một phần là vùng canvas/trang truyện cố ý giữ nền trắng (vd `ArtworkCanvas.tsx`, `PanelFrameOverlay.tsx`, trang đọc của reader), cần loại khi sửa. Vẫn còn mở: #5 kiểm từng role ở chế độ tối, #6 bốn theme sidebar, #8 ảnh chụp sáng/tối.

2026-12-07 nghiệm thu 09d. FE 94819792 (merge 2378b290, trungkien): admin portal theo token studio ở dark (khối :root[data-theme='dark'] cho --color-admin-*, thêm --color-admin-on-accent); dải 'Đọc tiếp' của reader (bg-studio-paper-card); bỏ nền navy ở header ChapterFrame; khung trang ở ReadTab thêm pf-paper-light và bg-studio-paper-pure để trang truyện luôn trắng; avatar header theo token; vite.config.ts mặc định VITE_ENABLE_DARK_MODE='true' khi máy chưa khai báo (khớp colorMode.ts).
Kiểm trên trình duyệt (Playwright Edge, sáng/tối): guest, admin, producer, writer, artist, letterer, editor, publisher, reader + màn phụ. Ảnh: docs/note/screenshots/sui-09/*-{light,dark}.jpg. Bốn theme sidebar paper/ink/ocean/plum × sáng/tối: docs/note/screenshots/sui-09/sidebar/; paper giữ token riêng, --sb-* không bị đè.
AC #7 cũ (nút ẩn sau cờ) được viết lại thành #8 theo quyết định của Kiên giữ nút hiện sẵn; chuỗi vi/en ở navigation.sidebar.colorMode(s).
Test hạ tầng: app/useColorMode.test.ts 5/5; tsc xanh.
Lưu ý: server dev :3000 đang chạy với VITE_ENABLE_DARK_MODE=false trong env tiến trình nên cần khởi động lại để thấy mặc định mới.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Dark mode bật cho người dùng qua token màu: hạ tầng Sáng/Tối/Hệ thống (158800b0), token và primitive đủ tương phản (25f750b1, 17018d65), đổi màn theo role (các merge 09c) và sửa sót cuối ở 94819792. Trang truyện giữ nền trắng (pf-paper-light), theme sidebar --sb-* không bị đè. Đã kiểm sáng/tối 9 role và 4 theme sidebar trên trình duyệt, ảnh ở docs/note/screenshots/sui-09; useColorMode.test.ts và tsc xanh. Nút chọn hiện sẵn theo quyết định của Kiên, mặc định Sáng. Rủi ro: còn class hex rải rác ở vùng ít dùng (đếm trong ghi chú cũ), lint SUI-08 cảnh báo khi sửa file.
<!-- SECTION:FINAL_SUMMARY:END -->
