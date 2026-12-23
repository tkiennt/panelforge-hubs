---
id: TASK-96.5
title: LUC-4. Gỡ token --ux-*, thư mục CSS Lucian và skill lucian-uxui
status: In Progress
assignee:
  - claude-luc-4
created_date: '2026-12-23T05:32:34Z'
updated_date: '2026-12-23T07:57:23Z'
labels:
  - fe
  - lucian
dependencies:
  - TASK-96.1
  - TASK-96.2
  - TASK-96.3
  - TASK-96.4
documentation:
  - docs/note/plans/35_LUCIAN_REMOVAL_PLAN.md
modified_files:
  - panelforge-fe/src/styles/tokens/lucian-tokens.css
  - panelforge-fe/src/styles/modules/lucian/
  - panelforge-fe/src/styles/tokens/index.css
  - panelforge-fe/src/styles/index.css
  - panelforge-fe/src/shared/ui/Modal.tsx
  - panelforge-fe/src/shared/ui/Drawer.tsx
  - panelforge-fe/src/shared/ui/ConfirmDialog.tsx
  - panelforge-fe/src/styles/themes/legacyTokens.test.ts
  - panelforge-fe/src/styles/themes/__fixtures__/
  - panelforge-fe/scripts/ui-debt-baseline.json
  - panelforge-fe/skills-lock.json
  - panelforge-fe/.agents/skills/lucian-uxui/
  - panelforge-hub/.agents/skills/lucian-uxui/
parent_task_id: TASK-96
type: chore
ordinal: 596000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phải làm sau khi LUC-0, LUC-1, LUC-2 và LUC-3 xong: các đợt đó bỏ hết chỗ dùng, đợt này mới xoá được lớp token --ux-* và thư mục styles/modules/lucian mà không làm hỏng màn nào. Đã chốt LQ-4: xoá 3 thư mục skill lucian-uxui (FE .agents, hub .agents, hub .claude) để agent không port thêm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 lucian-tokens.css và thư mục styles/modules/lucian đã bị xoá; legacyTokens.test.ts không còn kiểm --ux-*
- [x] #2 Không còn comment hay tên test nhắc Lucian trong src
- [x] #3 3 thư mục skill lucian-uxui đã bị xoá
- [ ] #4 Toàn app được xem một lượt ở chế độ sáng và tối, không có chỗ mất style
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Sandbox luc-4 từ trungkien (@fc66d880). 2. Tìm import styles/modules/lucian và var(--ux- còn lại trong src; đổi sang token studio-* theo bảng lucian-tokens.css. 3. Xoá lucian-tokens.css, dòng import tokens/index.css, thư mục styles/modules/lucian; sửa legacyTokens.test.ts + __fixtures__. 4. Xoá comment/tên test nhắc Lucian (git grep -i lucian -- src); giữ dòng ghi nguồn MIT ở file còn là bản port, liệt kê trong báo cáo. 5. Cập nhật scripts/ui-allowlist.json, ui-debt-baseline.json. 6. Xoá skill lucian-uxui ở FE và hub (commit riêng ở hub). 7. typecheck, ui:check, i18n:check, test styles/themes, shared/ui, app.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-23: Code xong trên FE `feature/luc-4-fe` (sandbox panelforge-agent-luc-4, chưa merge): `0c80a2c0` refactor(ui) xoá lucian-tokens.css, thư mục styles/modules/lucian (24 file), sửa fixture + legacyTokens.test, xoá comment/tên test nhắc Lucian, test id `lucian-confirm-modal` → `confirm-modal`, bỏ 11 mục baseline trỏ file đã xoá; `dde2fb49` chore(ui) xoá skill FE + mục skills-lock. Hub `trungkien` `1bda1f1` xoá `.agents/skills/lucian-uxui` (`.claude/skills/lucian-uxui` chỉ là junction không được git theo dõi, đã rmdir).

Không còn chỗ nào import CSS Lucian hay dùng `var(--ux-` trước khi xoá. Chỗ duy nhất còn phụ thuộc là class `.ux` trên `<dialog>` của Modal và Drawer: bỏ class, chuyển con trỏ tay cho nút và viền focus trong dialog vào `@layer base` của index.css (màu chữ, antialiased, box-sizing, [hidden] đã có ở body/preflight; bỏ letter-spacing -0.01em và word-break keep-all). Không còn dòng ghi nguồn MIT nào trong `src` (dòng duy nhất nằm ở lucian-tokens.css).

Kiểm tra: typecheck sạch, ui:check và i18n:check không có vi phạm mới. Test styles/themes + shared/ui + AppShell + Toast + các file đổi test id: 236/240; 3–4 ca hỏng của ArtistDeskView.test hỏng y hệt trên base fc66d880 (script-lines, ảnh nháp; không liên quan). Xem bằng mắt: gallery dev và /catalog/pricing (FAQ) sáng/tối, không còn rule `--ux-`/`.ux` trong stylesheet đã nạp. CHƯA xem sidebar, tổng quan Studio/Series, bàn sản xuất chương, chuông: cần đăng nhập, phiên này không được duyệt mật khẩu local (AC #4 còn mở).

2026-12-23: đã merge vào FE `trungkien` (LUC-4 `71e1b854`). Để In Progress vì AC #4 (xem bằng mắt toàn app sáng/tối) còn mở; một phiên khác đang xem.

2026-12-23 (luc-check): xem bằng mắt sau đăng nhập, sửa trên FE `feature/luc-check-fe` (sandbox panelforge-agent-luc-check, từ trungkien @71e1b854, CHƯA merge, chưa push). Commit: `e64a1152` fix(ui) Tất cả studio + Tổng quan Studio theo dark mode (CSS riêng ghim nền trắng/mực tối; đổi sang token studio-*, sidebar paper chỉ tint ở sáng, gợi ý KPI 11.2px → 12px); `5dae737b` fix(ui) TaskCard: AvatarInitials 12px trong vòng 16px bị tràn chữ, tên người làm bị bóp còn 1 ký tự (dưới 24px hiện 1 chữ, hạn xuống dòng); `6cfd4a9b` refactor(ui) bỏ 11 chỗ backdrop-blur (thanh trên ChapterReview, ProducerSharedHeader, FocusWorkspaceLayout, LandingNav, Terms, chip ảnh…) và class .glass/.glass-strong/.orb-glow không dùng; `b383b81c` SegTabs `sliding` viết lại: translate + width, motion-safe, --studio-ease-standard, bỏ cờ moved, API giữ nguyên; `3bf15307` Reader: bỏ highlight trượt có spring ở dải thể loại (chỉ trang trí, nút chọn đã có nền riêng), bỏ blur chip + 2 bóng nổi trong catalog; `c40e4c47` test(artist) ArtistDeskView 47/47.

Nguyên nhân test ArtistDeskView: (1) 2 ca kịch bản cũ: từ 7a812356 bàn Artist đọc kịch bản đã khoá hoặc bản đã nộp (readMemberScriptLines), mock chương không có isScriptFrozen nên ra rỗng; sửa test. (2) 4 ca AI phụ thuộc thứ tự: useChapterLiveUpdates mở SignalR thật tới VITE_API_URL; khi API local đang chạy, 401 → /Auth/refresh 401 → clearSession() xoá `user` giữa test nên nút AI ẩn (không có API thì chỉ lỗi mạng, test qua, nên lúc hỏng lúc không); mock hook trong test. (3) ca blob sketch: bấm 'Cả trang' trước khi trang 1 được chọn thì bị bỏ qua; test chờ canvas-panel-frame-1. Không đổi logic app.

Đã xem sáng + tối (ảnh ở SEP490/_scratch/luc-check/*.png): Tất cả studio, Tổng quan Studio, Bảng việc (TaskCard), Tổng quan của tôi (Needs-you), Thông báo + chuông, Tổng quan Series, Ê-kíp (modal thành viên), Sản xuất chương Producer (cột công đoạn, bảng việc), Duyệt chương, Kịch bản (danh sách chương), bàn Artist, Bảng giá Reader, gallery dev (Alert, ConfirmDialog danger, skeleton, empty/error), sidebar thu gọn + menu đổi theme. Kiểm tự động mỗi màn: không còn bóng thật (shadow-* đã phẳng ở index.css; pf-panel-head dùng box-shadow làm dải nền, không phải bóng), không còn blur ở studio, không còn chữ < 12px. Kiểm tra: typecheck, ui:check (backdropBlur 0), i18n:check sạch; test dashboard, dashboardMotion, TaskBoardColumns, StudioOverviewView, PublicCatalogView, ArtistDeskView xanh.

Còn để lại (AC #4 chưa tick): chưa xem Admin (cần mật khẩu admin, phiên này không được duyệt), màn Editor (chỉ xem bằng Producer), chọn panel trong Writer script editor và dải phiên bản Artist (seed không có chương/khung phù hợp), ChapterSwitcher (không thấy trên route đã thử). Chờ Kiên chốt: ảnh nền mờ (filter blur) ở hero catalog, ranking board và banner Reader; sidebar theme 'Giấy sáng' vẫn sáng khi app tối (có vẻ chủ ý). Lỗi nhỏ ghi lại, chưa sửa: header modal Ê-kíp chữ 'Series' dính '5 thành viên'; chip lọc Trạng thái có viền ở tối, không viền ở sáng; bàn Artist bật hộp beforeunload ngay khi chưa sửa gì. Prettier báo 4 file đã lệch từ trước (ChapterReviewView, studioHome.css, catalog-banner.css, index.css), không format lại để diff gọn.
<!-- SECTION:NOTES:END -->
