# Rà các quyết định bản sắc giao diện

> **Đã lưu trữ 2026-12-25.** Các câu hỏi bản sắc đã được quyết định trực tiếp trên code; §4 không cần trả lời nữa.

> Ngày: 2026-12-23 · Chỉ đọc, chưa sửa code hay tài liệu nào · Người làm: phiên phân tích bản sắc (Claude)
> Code đối chiếu: `panelforge-fe` nhánh `trungkien` @ `1d76b86e`, **tính cả thay đổi chưa commit** của Kiên trong thư mục làm việc (bỏ bóng, đổi sang Inter). `panelforge-mobile` nhánh `trungkien`, cũng có thay đổi font chưa commit.
> Tài liệu đối chiếu: `DESIGN_RULES.md` (có sửa chưa commit hôm nay: bỏ bóng, Inter), `.agents/AGENTS.md` (sửa chưa commit dòng font), `CODEBASE_MAP.md`, `AI_READING_AND_EDITING_GUIDE.md`, `SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md`, `panelforge-fe/CLAUDE.md`, `panelforge-fe/PRODUCT.md`, `FEEDBACK_UI_AUDIT.md`, `BADGE_UI_AUDIT.md`, Master Spec V2.6.

**Cách đếm.** `git grep -E` trong `panelforge-fe/src` với `*.tsx`, `*.ts`, `*.css`, bỏ `*.test.*`. `git grep` đọc nội dung đang có trong thư mục làm việc của các file đã được git theo dõi, nên đã tính phần chưa commit. File mới chưa `git add` thì không được đếm. "file" là số file có ít nhất một chỗ khớp, "chỗ" là số lần khớp. Mobile đếm giống vậy trong `panelforge-mobile/lib`.

**Master Spec V2.6** không có quyết định giao diện nào. Nhật ký quyết định (dòng 15) chỉ ghi nghiệp vụ. Mọi quyết định bản sắc nằm ở `DESIGN_RULES.md`, chủ yếu ở §1, §2, §4.8, §4.11 và bảng ghi đè §10.

---

## 1. Bảng tóm tắt

Trạng thái: ✅ khớp · ⚠️ lệch một phần · ❌ lệch · 🔀 tài liệu mâu thuẫn nhau.

| # | Quyết định | Nguồn (ngày, người chốt) | Trong code | Mâu thuẫn |
|---|---|---|---|---|
| 1 | **Nền trang trắng** `--studio-canvas: #FFFFFF`, thẻ tách bằng viền `line-card` | `DESIGN_RULES.md:22` (chốt 2026-12-23, commit `3f415f0`) | ✅ `v2.css:40` (FE `cef22754`, `e70ceae9`). `bg-studio-canvas` ở 20 file / 29 chỗ | 🔀 `AGENTS.md:169,345`, `CODEBASE_MAP.md:50`, `AI_READING_AND_EDITING_GUIDE.md:84`, `PRODUCT.md:40` vẫn ghi nền giấy `#FAF9F5`. ⚠️ `v2.css:84` `--studio-surface-0: var(--studio-paper)` (`#F3F0E9`), trong khi `DESIGN_RULES.md:89` ghi surface-0 = canvas. 21 chỗ dùng `studio-surface-0`, 3 chỗ `--ux-page` |
| 2 | Token giấy `bg-studio-paper` (`#F3F0E9`) | `v2.css:17` | Là lớp nền dùng nhiều nhất: 273 file / 1341 chỗ | ⚠️ Nền trang đã trắng, nên mọi khối `bg-studio-paper` giờ hiện thành mảng be xám trên trắng. Chưa có quy tắc nói khi nào dùng |
| 3 | **Cam studio** cho nút chính | `DESIGN_RULES.md:48`: `bg-[#EA580C] hover:bg-[#C2410C]`. `AGENTS.md:170,347`: `#F97316 / #EA580C` | ❌ Có hai màu nút chính: `Button variant="primary"` dùng `--studio-action` = `#C2410C` (`Button.tsx:14`, `v2.css:62`); `.btn-cta-primary` dùng `--studio-accent-hover` = `#EA580C` (`index.css:793`). Mã cam viết cứng: `#F97316` 20 file / 39 chỗ, `#EA580C` 8 / 23, `#C2410C` 6 / 9, `bg-orange-500/600/700` 54 file / 119 chỗ | 🔀 Ba tài liệu ghi ba màu khác nhau. Chữ trắng trên `#F97316` 2,8:1, trên `#EA580C` 3,56:1 (trượt AA cho chữ 12–14px), trên `#C2410C` 5,18:1 (đạt) |
| 4 | Màu ngữ nghĩa: tím AI/Bible, ngọc duyệt, hổ phách chờ, đỏ lỗi, lam đang làm | `DESIGN_RULES.md:44–75`, `AGENTS.md:171` | ✅ Có `statusTone.ts`, `Badge`/`StatusBadge`. `Sparkles` ở 36 file / 81 chỗ; bảng rà badge chỉ ra 2 chỗ dùng tông AI sai (`StudioGovernanceBar:302`, `ContributorStudioOverview:304`) | 🔀 `PRODUCT.md:40` ghi tím AI `#8B5CF6` (violet-500), DESIGN_RULES dùng violet-600 `#7C3AED`. Tông màu khác ngoài bảng (red/pink/purple/indigo/sky/cyan/teal/green/lime/yellow): 69 file / 510 chỗ |
| 5 | Cấm xám lạnh `slate-*`, `gray-*` | `DESIGN_RULES.md:9`, `AGENTS.md:169` | ✅ Web: 0 chỗ `slate/gray/zinc` | ❌ Mobile dùng xám lạnh, xem #16 |
| 6 | **Font giao diện Inter**, một họ cho cả thân và tiêu đề, web và mobile | `DESIGN_RULES.md:108` (Kiên chốt 2026-12-20, chưa commit), `AGENTS.md:173` (chưa commit) | ⚠️ Chưa commit: `index.css:9–17` (Inter cho sans/serif/display/heading), `index.html:37` (bỏ Playfair, Plus Jakarta, Lora). Còn 3 chỗ giao diện dùng Be Vietnam Pro: `workspaceDirectory.css:96,404` (tiêu đề màn chọn studio), `catalog-theme.css:21` (`--reader-display`), `home.css:10` (landing). Tên cũ `font-serif/display/heading` vẫn còn 66 file / 122 chỗ, giờ đều ra Inter | Mâu thuẫn đã biết "`--font-sans` là Be Vietnam Pro" **đã được sửa** trong thư mục làm việc, chỉ chưa commit |
| 7 | Font mono JetBrains Mono cho mã, số, trang kịch bản | `DESIGN_RULES.md:113` | ✅ `index.css:13` | — |
| 8 | Font chữ thoại (Be Vietnam Pro, Patrick Hand, Mali, Bangers…) là dữ liệu lettering, không dùng cho giao diện | `DESIGN_RULES.md:110–112` | ✅ `font-studio` 2 chỗ, `font-comic/handwriting` 3 chỗ, đều trên canvas chữ. `lettering/textStyle.ts` giữ Be Vietnam Pro | — |
| 9 | **Phẳng, không đổ bóng** | `DESIGN_RULES.md:24,25,97` (chốt 2026-12-21, chưa commit) | ⚠️ Chưa commit: `index.css:69–78,169–184` đặt mọi `--shadow-*` thành `0 0 0 transparent`; `v2.css:108–110,191–193` cũng vậy. Vì thế 135 file / 356 chỗ class `shadow-*` giờ không còn tác dụng (class chết). Bóng thật còn sót: `catalog-theme.css:158,762` (Reader). Bóng dạng vạch/viền (blur 0) được phép: `shadow-[inset…]` 5 chỗ | 🔀 `AGENTS.md:346` vẫn ghi "bóng nhẹ `shadow-xs`". `SYSTEM_DEFINITIONS…md:142` ghi "Cấm sửa token cốt lõi" trong khi chính quyết định này sửa token |
| 10 | Kính mờ chỉ ở header dính và lớp nền sau modal/drawer | `DESIGN_RULES.md:482` (§10 Q3, Kiên chốt 2026-12-08) | ⚠️ `backdrop-blur` 11 file / 11 chỗ; `backdrop-filter` trong 8 file CSS. Sai Q3: `FocusWorkspaceLayout.tsx:921` (nút nổi), 4 nhãn nhỏ trên ảnh (`PageDetailModal.tsx:112`, `BibleReferenceDrawer.tsx:365`, `SeriesImagePickerDialog.tsx:415`, `ChapterReaderModal.tsx:495`) | 🔀 `FEEDBACK_UI_AUDIT.md:27` chốt "không kính mờ" cho modal/alert/toast và đã bỏ blur nền modal, trái với Q3 |
| 11 | Góc bo: token 6 / 12 / 16px; nút và badge `rounded-full` | `DESIGN_RULES.md:96`, Q6 (`:485`) | ✅ `v2.css:104–106`, `Button.tsx:42`. `rounded-2xl/3xl` 43 file / 72 chỗ (2xl = 16px khớp token lg) | — |
| 12 | Viền: `line-card` cho thẻ, `line-soft` bên trong, `line-control` cho ô nhập | `DESIGN_RULES.md:31–35` | ✅ `Surface.tsx:287` dùng `border-studio-line-card` | 🔀 `AGENTS.md:169,346` vẫn ghi `border-stone-200/80` |
| 13 | Cỡ chữ tối thiểu 12px | `DESIGN_RULES.md:105`, `AGENTS.md:172` | ⚠️ `text-[9/10/11px]` trong TSX: 0 chỗ (lỗi `EmailTemplatesCard.tsx:231` mà bảng rà feedback ghi đã được sửa trong thư mục làm việc). CSS `font-size: 9–11px`: 7 file / 25 chỗ, nhiều nhất ở `home.css` (10), `catalog-theme.css` (5), `lucian-117.css` (3) | — |
| 14 | Icon chỉ dùng Lucide, 14px trong badge, 16px trong nút | `DESIGN_RULES.md:126–131` | ✅ Web: 337 file import `lucide-react`, không có thư viện icon khác | ⚠️ Mobile dùng Material `Icons.*` 239 chỗ, không có Lucide; tài liệu không nói mobile có theo luật này không |
| 15 | Header thẻ có điểm nhấn giấy kraft (`head-wash`, `kraft`, `sienna`, thanh mực cam 48×3px); ngân sách cam | `DESIGN_RULES.md:268–323` (§4.8, rà 2026-11-27) | ✅ Token có ở `v2.css:66–70`; `PageHeader`/`CardHeader` áp dụng | Đây là nơi "giấy ấm" còn lại sau khi nền trang thành trắng |
| 16 | Theme mobile: Tangerine `#F97316`, Paper `#FCF9F2`, Obsidian `#07080D`, Mint, Rose | `AGENTS.md:176`, `CODEBASE_MAP.md:58` | ❌ `lib/core/theme/app_theme.dart`: cam và Paper khớp (dòng 7, 13). Nền tối là `#13161F` "Obsidian Slate" (dòng 22), không phải `#07080D`. Chữ phụ `#6B7280`, `#9CA3AF` là gray-500/400 của Tailwind (dòng 18, 27). `ForgeColors` (dòng 322–330) dùng nền sáng `#F5F5F7`, chip `#EDEDF0`, viền `#DCDCE1`: xám lạnh kiểu iOS, khác `AppColors.lightBg`. Inter đã thay Plus Jakarta/Newsreader (chưa commit). `BoxShadow` 8 file / 11 chỗ, `elevation: 12` ở thanh điều hướng đáy (dòng 148, 272) | 🔀 Hai bảng màu trong cùng một file. Tài liệu ghi mã màu không còn đúng |
| 17 | Theme sidebar 4 preset `paper`, `ink`, `ocean`, `plum`, phải giữ bộ chuyển | `SYSTEM_DEFINITIONS…md:83–91` | ✅ `sidebarTheme.ts:1–11`, mặc định `ink` | ⚠️ `ocean` nhấn ngọc `#2DD4BF` (không có trong bảng màu); `plum` nhấn tím `#C4B5FD` mà tím đã dành cho AI (`DESIGN_RULES.md:16`) |
| 18 | Badge chỉ cho 3 việc, tối đa 1 trạng thái + 1 số đếm mỗi dòng | `DESIGN_RULES.md:368–391` (§4.11, chốt 2026-12-08, plan 23) | ⚠️ `BADGE_UI_AUDIT.md`: 181 giữ, 178 nên đổi (64 sang chấm + chữ, 58 sang chữ phụ " · ", 34 sang icon + chữ, 14 sang kicker, 8 bỏ). **Chờ Kiên duyệt §1–§3** | Bảng rà thêm `appearance='plain'` cho `Badge`, §4.11 chưa có |
| 19 | Modal / alert / toast | `DESIGN_RULES.md:182–245` (§4.1–4.5) | ✅ Đã phẳng theo `FEEDBACK_UI_AUDIT.md` (Kiên duyệt 2026-12-22). Nhánh `feature/feedback-ui` **đã merge** vào `trungkien` (`git merge-base --is-ancestor` đúng), dù dòng trạng thái của bảng rà vẫn ghi "chưa merge" | 🔀 `DESIGN_RULES.md:239` còn ghi toast có vạch trái `border-left: 4px`; bảng rà feedback chốt "không vạch dày trái". §4.2 còn mô tả Drawer cũ, giờ Drawer đã là `<dialog>` |
| 20 | Copywriting, chống AI-slop | `DESIGN_RULES.md:438–468` (§8, §9), `AGENTS.md:333–360` (§7.2), §10 | ✅ Có `copy:check`, `badge:check`, `ui:check`; tài liệu nhất quán với nhau | Nhỏ: `PRODUCT.md:21,33` còn nhắc "panel-level AI generation" dù Q45 đã gỡ sinh ảnh AI khỏi Artist |
| 21 | Gradient chỉ cho hoa văn, không dải tím/neon | `DESIGN_RULES.md:444`, `AGENTS.md:338` | ✅ 18 file / 89 chỗ, phần lớn là screentone (`workspaceShelf.css` 15) và landing/profile. `ArtistAuxiliaryRadialMenu.tsx` có 11 chỗ, nên xem lại | — |

---

## 2. Cần Kiên quyết

Mỗi điểm có các lựa chọn, những gì bị ảnh hưởng (số file là ước lượng theo cách đếm ở đầu file) và khuyến nghị.

### Q-A. Màu nút chính là mã nào?

Hiện có hai màu: `Button primary` là `#C2410C`, `.btn-cta-primary` là `#EA580C`. Tài liệu thì ghi `#EA580C` (DESIGN_RULES) hoặc `#F97316 / #EA580C` (AGENTS).

| Lựa chọn | Ảnh hưởng |
|---|---|
| **A1.** Nền nút `#C2410C`, hover `#9A3412` (theo token `--studio-action`). `#F97316` chỉ dùng cho nét mảnh: thanh mực, vạch, focus | Sửa `.btn-cta-primary` (`index.css:793`, 12 file đang dùng); sửa tài liệu `DESIGN_RULES.md:48`, `AGENTS.md:170,347`, `CODEBASE_MAP.md:50`, `AI_READING…:84`, `PRODUCT.md:40` |
| A2. Nền nút `#EA580C` | Chữ trắng chỉ 3,56:1, trượt AA cho chữ 12–14px. Phải sửa token `--studio-action` và test tương phản |
| A3. Nền nút `#F97316` | 2,8:1, trượt AA |

**Khuyến nghị A1.** Màu này đã là token, đạt AA (5,18:1) và vẫn là cam. Riêng 54 file / 119 chỗ `bg-orange-*` viết cứng thì để luồng gộp vào `Button` xử lý dần (DESIGN_RULES §4.9), không cần làm một đợt riêng.

### Q-B. "Giấy ấm" giờ nằm ở đâu, khi nền trang đã trắng?

Nền trang trắng (chốt 2026-12-23), nhưng bốn tài liệu agent vẫn bảo dùng `bg-[#FAF9F5]`. Ngoài ra `bg-studio-paper` (`#F3F0E9`) đang có ở 273 file, còn alias `--studio-surface-0` vẫn trỏ về giấy chứ không phải canvas.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **B1.** Giữ nền trắng. Giấy ấm chỉ còn ở đầu thẻ (head-wash, kraft, sienna, thanh mực §4.8), vùng `zone` và trang truyện. Sửa alias surface-0 thành canvas. Ghi rõ `bg-studio-paper` chỉ dùng cho vùng giếng/khối phụ | Sửa `v2.css:84`, xem 21 chỗ dùng surface-0. Sửa 4 tài liệu agent + `PRODUCT.md`. 273 file `bg-studio-paper` để nguyên, rà từng màn sau |
| B2. Quay lại nền giấy `#FAF9F5` | Đảo ngược 4 commit FE hôm nay; thẻ trắng lại nổi trên nền giấy mà không còn bóng |
| B3. Nền trắng, đổi luôn `--studio-paper` sang trắng | 1341 chỗ đổi màu cùng lúc, mất khối phụ; rủi ro cao |

**Khuyến nghị B1.** Hợp với quyết định phẳng: thẻ tách nhau bằng viền, không cần nền tối hơn. Tên "Warm Editorial & Tactile Paper" vẫn đúng nhờ đầu thẻ kraft. Riêng việc sửa alias surface-0 nên làm sớm, vì DESIGN_RULES và code đang nói hai điều khác nhau.

### Q-C. Phẳng đến mức nào: web, Reader, mobile?

Bóng đã tắt bằng token (chưa commit). Vẫn còn bóng thật ở Reader (`catalog-theme.css:158,762`), trên mobile (11 `BoxShadow`, `elevation: 12`), và còn 356 class `shadow-*` không còn tác dụng.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **C1.** Phẳng toàn web, kể cả Reader và landing. Chỉ giữ bóng blur 0 (focus, vạch trạng thái). Mobile làm sau, theo Q-F | 1 file CSS Reader; sửa `AGENTS.md:346`; thêm ngoại lệ "token được sửa khi Kiên chốt" vào `SYSTEM_DEFINITIONS…md:142` |
| C2. Phẳng ở màn làm việc; Reader/landing được giữ bóng cho bìa truyện | Phải ghi ngoại lệ vào DESIGN_RULES §1.7 |
| C3. Như C1, thêm một lượt xoá 356 class `shadow-*` chết | 135 file, đụng file của phiên Writer/feedback đang sửa |

**Khuyến nghị C1.** Class chết không gây hại vì token đã về trong suốt. Để chúng tự mất khi từng màn được sửa (có thể thêm luật vào `ui:check` để chặn class mới), không quét 135 file một lần trong lúc nhiều phiên đang sửa FE.

### Q-D. Kính mờ: giữ Q3 hay cấm hẳn?

Q3 (2026-12-08) cho phép blur ở header dính và lớp nền sau modal. Bảng rà feedback (2026-12-22) đã bỏ blur ở modal. Code còn 11 chỗ.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **D1.** Cấm hẳn. Header dính dùng nền đặc (`bg-studio-paper-pure`, bỏ `/95`) | 11 file TSX + 8 file CSS có `backdrop-filter`; sửa §10 Q3 |
| D2. Giữ Q3, chỉ sửa 5 chỗ sai (nút nổi `FocusWorkspaceLayout.tsx:921`, 4 nhãn trên ảnh) | 5 file; phải ghi vào §4.1 rằng nền modal không blur |

**Khuyến nghị D1.** Một luật dễ nhớ hơn và hợp với "phẳng". Nền 95% kèm blur trên header gần như không nhìn ra khác biệt so với nền đặc.

### Q-E. Inter có áp cho landing, Reader và màn chọn studio không?

Inter đã áp (chưa commit), nhưng vẫn còn 3 chỗ giao diện dùng Be Vietnam Pro làm font tiêu đề.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **E1.** Inter ở mọi nơi; Be Vietnam Pro chỉ còn trong dữ liệu lettering | `workspaceDirectory.css:96,404`, `catalog-theme.css:21`, `home.css:10` (3 file CSS) |
| E2. Cho Reader và landing một font tiêu đề riêng (Be Vietnam Pro) | Ghi ngoại lệ vào §2.1; giữ nguyên code |

Kèm một việc nhỏ: có đổi 122 chỗ `font-serif/display/heading` sang `font-sans` không. Đây chỉ là đổi tên, không đổi hình. **Khuyến nghị:** để nguyên alias như `index.css:9` đang làm, đổi dần khi sửa từng file.

**Khuyến nghị E1.** Đúng với câu "một font giao diện" Kiên đã chốt. Màn chọn studio là màn làm việc, không phải marketing.

### Q-F. Mobile theo bảng màu web hay có bản sắc riêng?

Mobile là app đọc truyện, mặc định tối, nền xanh than `#13161F` với chữ xám lạnh. Bảng màu sáng có hai bộ (`AppColors` ấm, `ForgeColors` xám iOS). Icon dùng Material. Tài liệu agent thì ghi `#07080D`.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **F1.** Mobile là ngoại lệ có ghi chép: giữ nền tối `#13161F`, cam, Inter. Gộp `ForgeColors` light về `AppColors` (ấm). Sửa mã màu trong `AGENTS.md:176`, `CODEBASE_MAP.md:58` cho đúng code. Ghi rằng mobile dùng Material Icons | 1 file theme + 2 tài liệu |
| F2. Mobile theo đúng web: cấm xám lạnh, đổi chữ phụ sang stone, đổi sang Lucide | Theme + 239 icon + các màn dùng `ForgeColors` |
| F3. Chưa động tới mobile, chỉ sửa tài liệu | 2 tài liệu |

**Khuyến nghị F1.** Reader trên điện thoại có lý do để tối. Cái cần sửa là hai bảng màu đánh nhau trong cùng một file và tài liệu ghi sai mã. Đổi 239 icon không đáng công lúc này.

### Q-G. Theme sidebar: giữ 4 preset?

`ocean` (nhấn ngọc) và `plum` (nhấn tím) dùng màu ngoài bảng hoặc màu đã dành riêng cho AI. `SYSTEM_DEFINITIONS` bắt buộc giữ bộ chuyển theme.

| Lựa chọn | Ảnh hưởng |
|---|---|
| G1. Giữ 4, đổi màu nhấn của `ocean` và `plum` sang cam | `sidebarTheme.ts:9–10`, `sidebar-theme.css:42–57` |
| **G2.** Chỉ giữ `paper` và `ink` | Hai file trên, `AppShell.tsx:1200`, `AppShellSidebar.tsx:549`, test sidebar; sửa `SYSTEM_DEFINITIONS…md:83`. Ai đã lưu `ocean`/`plum` trong localStorage thì quay về mặc định (`isSidebarTheme` đã lo phần này) |
| G3. Giữ nguyên | — |

**Khuyến nghị G2.** Hai preset sáng/tối đủ dùng, và không còn màu nào phá luật "một màu một nghĩa". Nếu Kiên muốn giữ quyền chọn cho người dùng thì G1.

### Q-H. Duyệt bảng rà badge

`BADGE_UI_AUDIT.md` §1–§3 đang chờ duyệt: 178 badge cần đổi, thêm `Badge appearance='plain'`. Bảng rà khớp với §4.11, chỉ thêm biến thể `plain` và luật `solid` chỉ dùng trên ảnh.

**Khuyến nghị:** duyệt. Sau đó bổ sung `plain` và luật `solid` vào §4.11, để tài liệu và code không lệch lại.

### Q-I. Đưa quy tắc phản hồi (modal/alert/toast) vào DESIGN_RULES

Code đã phẳng theo bảng rà feedback, nhưng DESIGN_RULES §4.5 vẫn ghi vạch trái 4px, §4.2 mô tả Drawer cũ, và §10 Q3 cho blur nền modal.

**Khuyến nghị:** khi viết bộ quy tắc chung (bước tiếp theo của phiên feedback-ui), thay §4.2, §4.4 và §4.5 bằng §1 của `FEEDBACK_UI_AUDIT.md`, sửa Q3 theo Q-D. Sửa luôn dòng trạng thái "chưa merge" ở đầu bảng rà.

### Q-J. Phần port từ Lucian UX/UI Prompt (lucianlabs.dev): xoá phần chết?

> **Đã xong 2026-12-23:** Kiên chọn gỡ toàn bộ (rộng hơn J1/J2), làm theo plan 35 / TASK-96. FE `trungkien` không còn CSS, token `--ux-*`, class `u###-*` hay skill Lucian; `ui:check` chặn tái phát. Số đo dưới đây là hiện trạng trước khi gỡ.

Đo ngày 2026-12-23 bằng script Node chạy một lần trên các file đã được git theo dõi trong `panelforge-fe/src` (bỏ `*.test.*`, tính cả thay đổi chưa commit). Với mỗi file CSS, script kiểm tra file nào import nó và class nào của nó xuất hiện trong TSX/TS. Các class có tên chung chung (`on`, `ok`, `active`, `delete`, `open`, `p`) được loại riêng, vì khớp nhầm với chữ thường trong code.

**Tổng quan.** 44 file mang dòng ghi nguồn Lucian, ứng với 35 phần tử (#011 … #472). CSS gồm 34 file trong `src/styles/modules/lucian/`, tổng 4.681 dòng. `src/styles/tokens/lucian-tokens.css` (79 dòng) được nạp qua `tokens/index.css:1`. Biến `--ux-*` được dùng 221 lần trong 26 file, gần như chỉ trong chính các file CSS Lucian.

**Đang dùng thật** (25 file CSS, mỗi file do một component import thẳng):

| Nhóm | Phần tử (file dùng) |
|---|---|
| Khung, điều hướng | #286, #417 sidebar (`AppShellSidebar`, `Sidebar`); #040c dải chương (`ChapterRail`, `ChapterFrame`); #430 `ChapterSwitcher` |
| Phản hồi | #072 `Alert` / `LucianInlineAlert`; #074 `NotificationBell`; #269 `ConfirmDialog` (dùng 2/13 class) |
| Dashboard | #090, #095, #163, #439, #440, #472 (biểu đồ, skeleton, empty state); #426 `Odometer`; #299 `StudioUsageChips`; #416 `SegTabs` |
| Màn khác | #178, #433 `TaskCard`, `AssignBar`; #093 `NeedsYouPanel`; #424 FAQ trang giá; #238 `SystemHealthView`; #011 menu tròn Artist; #031 `LucianPanelSelect` (Writer); #285 `SeriesMembersModal` (chỉ 2/27 class) |
| Component `shared/components/lucian/` | `TypeToConfirmModal` (Writer), `LucianInlineAlert` (`WorkspaceListView`, `Alert`) |

**Code chết** (9 file CSS, khoảng 1.441 dòng, cộng một component):

- `src/styles/modules/lucian/index.css` không được file nào import. Vì vậy 7 file chỉ được nạp qua nó thực ra không bao giờ chạy: #036 đồng hồ mật khẩu, #088 empty state thư mục, #091 banner offline, #104 minimap, #117 thước gutter, #122 thứ tự lớp, #250 thanh "chưa lưu".
- `lucian-444-ai-steps.css` không có ai import. DESIGN_RULES §3.4 vẫn nhắc #444 cho dải 4 bước AI, nên cần xem dải `AiChapterSteps` đang lấy style ở đâu.
- `CollapsibleNavRail.tsx` (108 dòng) chỉ được `src/app/AppShellRail.tsx` re-export, mà `AppShellRail` không ai import. Vì vậy `lucian-040.css` (334 dòng) cũng chết theo; chỉ còn `CollapsibleNavRail.test.tsx` chạy.

**Liên quan tới bản sắc.**
- Các phần tử Lucian còn sống mang theo bo góc, bóng và blur riêng (vd vòng focus 2 lớp ở `lucian-031-panel-select.css:33`, `lucian-430-chapter-switcher.css:73`). Đây là nơi dễ còn sót kiểu dáng cũ sau khi chuyển sang giao diện phẳng (Q-C, Q-D).
- DESIGN_RULES §1.7 yêu cầu `--ux-*` chỉ là alias của `--studio-*`, nên `lucian-tokens.css` cần được đối chiếu lại cùng lượt.

| Lựa chọn | Ảnh hưởng |
|---|---|
| **J1.** Xoá phần chết: 9 file CSS, `modules/lucian/index.css`, `CollapsibleNavRail` (component + test), `AppShellRail.tsx`, dòng re-export trong `shared/components/lucian/index.ts` | Khoảng 14 file. Không màn nào đổi giao diện, vì các file đó vốn không được nạp |
| J2. Xoá như J1, nhưng giữ #444 và nối lại cho `AiChapterSteps` nếu dải đó đang thiếu style | J1 + xem 1 component |
| J3. Giữ nguyên làm "kho mẫu" | Agent tiếp tục đọc nhầm các file không chạy như luật đang áp dụng |

**Khuyến nghị J2.** Phần chết làm agent và người đọc hiểu sai giao diện thật. Riêng #444 thì kiểm tra trước khi xoá, vì tài liệu vẫn trỏ tới nó. Nên làm sau khi các phiên Writer và feedback-ui commit xong, để không đụng file của họ.

---

## 3. Việc dọn tài liệu không cần quyết

Các chỗ này chỉ là tài liệu chưa theo kịp, sửa sau khi Kiên trả lời các điểm trên:

- `AGENTS.md:169,345–347`, `CODEBASE_MAP.md:50`, `AI_READING_AND_EDITING_GUIDE.md:84`: nền `#FAF9F5`, `bg-white`, `border-stone-200/80`, `shadow-xs` → token hiện hành (`canvas`, `raised`, `line-card`, không bóng).
- `PRODUCT.md:40`: nền giấy, tím `#8B5CF6`; `:21,33`: còn nhắc sinh ảnh AI cấp panel.
- `DESIGN_RULES.md:89`: bảng token ghi surface-0 = canvas, code lại trỏ về paper (Q-B).
- Đang chưa commit, cần Kiên commit: hub `DESIGN_RULES.md`, `AGENTS.md:173`; FE `index.css`, `v2.css`, `index.html`, `Surface.tsx` và các CSS bỏ bóng; mobile `app_theme.dart`, `bundled_fonts.dart`.

## 4. Quyết định của Kiên

_(Trống. Cập nhật sau khi Kiên trả lời.)_

| Điểm | Chọn | Ngày | Chỗ cần sửa sau |
|---|---|---|---|
| Q-A | | | |
| Q-B | | | |
| Q-C | | | |
| Q-D | | | |
| Q-E | | | |
| Q-F | | | |
| Q-G | | | |
| Q-H | | | |
| Q-I | | | |
| Q-J | Gỡ toàn bộ (rộng hơn J1/J2) | 2026-12-23 | Xong qua plan 35 / TASK-96 |
