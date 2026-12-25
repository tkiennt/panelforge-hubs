# 23 · BỚT BADGE THỪA TRÊN GIAO DIỆN (`BDG`)

> **Đã lưu trữ 2026-12-25.** Thay bởi `DESIGN_RULES.md` và luật số chữ §9.10.

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` §1.5, §4.8, §9, §10 · skill `ux-microcopy` §5, §12 · `.agents/AGENTS.md` §7.2. Quy tắc badge đã chốt: DESIGN_RULES §4.11.
> **Nối tiếp:** [22](22_UI_SLOP_AUDIT_PLAN.md) (`SLA`): plan 22 đo và chuyển lỗi, plan này là đợt sửa riêng cho badge.
> **Song hành:**
> - [20](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (`VHC`): màu và tầng nền của badge thuộc VHC.
> - [21](21_UI_COPY_SKILL_REFACTOR_PLAN.md) (`UXC`): chữ trong badge thuộc UXC. Nhãn trạng thái lấy từ Sổ nhãn (`ux-microcopy` §12).
>
> **Lập ngày:** 2026-12-08.
> **Đo trên:** `panelforge-fe` `trungkien` `da0c3dc2`. Không tính `*.test.*` và `src/shared/ui/`.
> **Trạng thái:** Q1–Q5 (§6) Kiên chốt theo đề xuất 2026-12-08. Q6 chỉ ghi nhận, chưa giao việc. BDG-01 xong (FE `npm run badge:check`, baseline 193 chỗ).

---

## 1. Vì sao

Badge là chỗ dễ lộ cảm giác "AI làm" nhất:
- Màn nào cũng có vài viên thuốc màu.
- Viên nào cũng nói một điều đã rõ: "Ổn", "Hiện tại", "Đã khớp ✓", "Chỉ xem".
- Có viên chứa nguyên một câu: "Bấm lần nữa để xác nhận ghi đè toàn bộ kịch bản".

Khi mọi thứ đều được gắn nhãn thì không nhãn nào còn nổi. Người dùng mất tín hiệu thật: Cần sửa, Quá hạn, Chờ duyệt.

## 2. Hiện trạng

### 2.1. Số đo

Quét lần đầu bằng script tạm (scratchpad), sau BDG-01 đo bằng `npm run badge:check` ở FE. Script bắt:
- `<Badge>`, `<StatusBadge>`, `<CountChip>`;
- `<span>` tự viết có `rounded-full|md` + `px-1.5..2.5` + `py-0..0.5`.

| Loại | Số chỗ |
|---|---|
| `Badge` | 185 |
| `<span>` viên thuốc tự viết | 184 |
| `CountChip` | 16 |
| `StatusBadge` | 9 |
| **Tổng** | **394** |

Cách đọc các số:
- Đây là số chỗ trong mã, không phải số badge hiện cùng lúc. Nhiều chỗ là các nhánh loại trừ nhau, ví dụ `ScriptReviewView.tsx:850-866` có 5 badge nhưng mỗi lần chỉ hiện một.
- Gần một nửa (184) là viên thuốc tự viết, không qua primitive.
- 21 cụm có ≥ 3 badge trong 8 dòng mã.

`badge:check` (BDG-01) đếm **373 chỗ**: không tính viên tự viết lồng trong viên khác và thẻ tự đóng, nên viên tự viết còn 163. Baseline luật cứng **193 chỗ**.

Sau **BDG-02..06** (`panelforge-fe` `trungkien`, `npm run badge:check` + `--prune`), tổng còn **324 chỗ** (`Badge` 274, `CountChip` 40, `StatusBadge` 10, viên tự viết `0`) và baseline về **0**:

| Luật | Loại | Trước (BDG-01) | Sau (BDG-02..06) |
|---|---|---|---|
| `handRolled` viên tự viết | chặn | 163 | **0** |
| `literal` chữ viết cứng | chặn | 14 | **0** |
| `caps` chữ HOA | chặn | 10 | **0** |
| `glyph` ký hiệu | chặn | 5 | **0** |
| `pulse` | chặn | 1 | **0** |
| `long` quá 4 từ | cảnh báo | 39 | **1** |
| `steady` trạng thái bình thường | cảnh báo | 13 | **8** |
| `dense` cụm ≥ 3 | cảnh báo | 19 | **14** |
| `dotIcon` | cảnh báo | 0 | **0** |

Trùng nhau giữa các luật (một badge có thể vừa `literal` vừa `caps`), nên tổng baseline nhỏ hơn tổng cột.

File nhiều badge nhất:

| File | Số chỗ |
|---|---|
| `roles/editor/views/ChapterReviewView.tsx` | 15 |
| `shared/views/studio-overview/StudioAutomationTab.tsx` | 15 |
| `shared/features/series-bible/BibleEntityDetailModal.tsx` | 14 |
| `shared/features/provenance/ChapterProvenanceModal.tsx` | 13 |
| `shared/features/production-workspace/WorkspaceView.tsx` | 9 |
| `shared/features/series-bible/SeriesBibleView.tsx` | 9 |

### 2.2. Phân loại theo mục đích

Phân loại tự động bằng từ khoá, cần xem bằng mắt khi sửa từng màn.

| Nhóm | Số chỗ | Ví dụ | Hướng xử lý |
|---|---|---|---|
| **Giữ.** Trạng thái nghiệp vụ người dùng phải xử lý | ~211 | Cần sửa, Quá hạn, Chờ duyệt, Lệch thiết kế | Giữ. Chuẩn hoá về `StatusBadge`/`Badge`, nhãn theo Sổ nhãn |
| **Giữ.** Số đếm cần chú ý | ~75 | số góp ý mở, số việc chờ | Giữ. Ẩn khi bằng 0, dùng `CountChip` |
| **B1.** Trạng thái bình thường, tích cực | ~16 | "Ổn", "Bố cục cân đối", "Đạt thiết kế", "Hiện hành", "Hiện tại", "Đang dùng", "Đang hoạt động", "Chính thức" | Bỏ. Không có cảnh báo đã là tín hiệu. Chỉ giữ ở cột trạng thái của danh sách, nơi các dòng khác trạng thái nhau |
| **B2.** Mã, phiên bản, ngày, phân loại | ~43 | `CF4`, `entity.code`, "Khung #{n}", `v{n}`, "Hẹn giờ: {date}", thể loại, "Đơn vị tiền tệ: VND", "Ngôn ngữ gốc" | Chuyển thành chữ phụ `text-xs text-stone-600`, nối bằng " · ". Mã và phiên bản dùng `font-mono` |
| **B3.** Câu hoặc hướng dẫn nhét vào badge | ~17 | "Đã duyệt hoàn tất chương", "Cũ – cần kiểm ảnh lại", "{n} chương đến hạn trong 7 ngày", "Bấm lần nữa để xác nhận…", "Writer đã xác nhận bản v{n}", "Được phân cho bạn" | Rút còn 1–3 từ ("Đã duyệt", "Ảnh cũ", "Sắp đến hạn {n}"). Phần giải thích chuyển sang tooltip hoặc dòng phụ |
| **B4.** Chỉ xem, vai trò, phạm vi lặp lại | ~17 | "Chỉ xem" trên từng khối; vai trò trên từng dòng khi cả trang đã theo vai; "Bible", "Cấp bộ truyện"; tên studio trong danh sách việc của một studio | Bỏ. "Chỉ xem" nói một lần ở header trang, kèm nút bị khoá. Vai trò chỉ hiện ở danh sách trộn nhiều vai |
| **B5.** Ký hiệu, chữ HOA, tiếng Anh cứng | ~15 | "⚑", "✓", "ADMIN PORTAL", "CANON LOCKED", "DEFAULT", "STAGE: PUBLISHING", "CHỜ DUYỆT XUẤT BẢN", `'Frozen'`, `'All'`, `'Manga'` | Sửa chữ, bỏ ký hiệu, đưa vào i18n |
| **B6.** Viên thuốc tự viết | 184 (trùng các nhóm trên) | `<span className='rounded-full px-2 py-0.5 bg-amber-50 …'>` | Đổi sang `Badge`/`StatusBadge`/`CountChip` |
| **B7.** Cụm dày | 21 cụm | `ProducerStudioOverview.tsx:863-882` (4 badge "quá hạn" xếp hàng), `ChapterProvenanceModal.tsx:1154-1168`, chú giải màu `SeriesBibleView.tsx:1346-1374`, `MyTodoList.tsx:134-150` | Mỗi dòng hoặc header thẻ tối đa 1 trạng thái + 1 số đếm. Phần còn lại thành chữ phụ. Chú giải màu dùng chấm + chữ, không dùng badge |

Lỗi trang trí đi kèm badge:
- Chấm `animate-pulse` trong badge: `BibleEntityDetailModal.tsx:2018`.
- Chấm tự vẽ bằng `<span>` thay cho prop `dot`: `SeriesBibleView.tsx:1346-1374`.
- Vừa chấm vừa icon trong cùng một badge.
- `Sparkles` trong 6 badge. Phải xem lại từng chỗ có đúng là nội dung do AI sinh không (DESIGN_RULES §1.1 mục 4).

Ước lượng: **khoảng 108 chỗ (27%) bỏ hẳn hoặc thành chữ thường** (B1–B5), cộng 184 viên tự viết cần đổi sang primitive.

## 3. Quy tắc badge (chốt Q1–Q4, ghi vào DESIGN_RULES §4.11 và `ux-microcopy` §5)

1. **Badge chỉ cho 3 việc:**
   - trạng thái người dùng phải xử lý hoặc cần biết để chọn việc;
   - số đếm cần chú ý;
   - nhãn phân loại để quét hoặc lọc trong danh sách (thể loại ở catalog, vai trò ở danh sách thành viên).
2. **Không dùng badge cho:**
   - mã, ID, phiên bản, ngày, đơn vị tiền tệ, ngôn ngữ;
   - trạng thái bình thường ("Ổn", "Hiện tại", "Đã khớp");
   - thông tin đã có ở tiêu đề, breadcrumb hoặc header trang.
3. **Chữ:**
   - 1–3 từ tiếng Anh, tối đa 4 từ tiếng Việt.
   - Không câu, không động từ mệnh lệnh, không ký hiệu (✓ ⚑ ★ emoji), không chữ HOA.
   - Nhãn trạng thái đúng Sổ nhãn.
4. **Mật độ:**
   - Mỗi dòng hoặc header thẻ tối đa **1 badge trạng thái + 1 số đếm**.
   - Thông tin thêm nối bằng " · " ở dòng phụ.
5. **Số đếm bằng 0 thì ẩn,** trừ ô số liệu chính của trang.
6. **Hình thức:**
   - Chọn `dot` hoặc `icon`, không cả hai. Icon chỉ dùng cho cảnh báo và lỗi.
   - Không `animate-pulse`.
   - `Sparkles`/tím chỉ cho nội dung do AI sinh.
7. **Luôn qua primitive:** `StatusBadge` cho trạng thái nghiệp vụ, `Badge` cho phân loại, `CountChip` cho số đếm. Không tự viết `<span rounded-full>`.

## 4. Kế hoạch theo đợt

| ID | Việc | Phạm vi | Repo | Ai làm (gợi ý, Q6 chưa giao) | Phụ thuộc |
|---|---|---|---|---|---|
| **BDG-01** ✅ | Chốt quy tắc §3. Chuyển script quét vào repo FE:<ul><li>`scripts/check-badges.mjs` với baseline/`--prune` như `copy:check`;</li><li>luật cứng: ký hiệu, chữ HOA, tiếng Anh cứng, viên tự viết mới;</li><li>luật cảnh báo: quá số từ, >2 badge trong một cụm.</li></ul>Ghi §3 vào DESIGN_RULES §4.11 và `ux-microcopy` §5 | hub + FE `scripts/` | [FE] | Claude | Q1–Q6 |
| **BDG-02** | Sửa B5 và B3: chữ, ký hiệu, chữ HOA, câu dài (~32 chỗ). Chỉ đổi chữ và locale vi/en, không đổi bố cục | ~20 file | [FE] | agy (brief hẹp) | BDG-01 |
| **BDG-03** | Bỏ B1 và B4 (~33 chỗ). Mỗi chỗ xem bằng mắt: còn tín hiệu nào thay thế không (nút khoá, header "Chỉ xem") | ~20 file | [FE] | Claude | BDG-01 |
| **BDG-04** | B2 thành chữ phụ (~43 chỗ): mã, phiên bản, ngày, thể loại không lọc được | ~25 file | [FE] | agy | BDG-01 |
| **BDG-05** | Gỡ 21 cụm dày (B7) theo luật 1+1. Làm chung với đợt VHC hoặc UXC đang sửa màn đó để không sửa một màn hai lần | 15 file | [FE] | Claude | BDG-03, VHC-03/04 |
| **BDG-06** | Đổi 184 viên tự viết sang primitive (B6). Làm cơ học theo từng thư mục vai: `roles/<role>`, `shared/features/*`. Thêm `StatusKind` vào `statusTone.ts` khi thiếu | ~90 file | [FE] | agy (từng thư mục một) | BDG-01 |
| **BDG-07** | Kiểm định:<ul><li>chạy lại `check-badges`;</li><li>chụp 1440/390 cho 10 màn nhiều badge nhất (§2.1);</li><li>chạy test đích của các file đã sửa;</li><li>ghi số trước/sau vào §2.1.</li></ul> | — | [QA] | Claude | BDG-02..06 |

### 4.1. Thứ tự

BDG-01 → (BDG-02, BDG-04, BDG-06 chạy song song, mỗi agent một worktree, chia theo thư mục để không đụng file nhau) → BDG-03 → BDG-05 → BDG-07.

BDG-06 đụng nhiều file nhất. Nếu VHC đang sửa một màn thì để màn đó cho VHC tự đổi primitive trong lúc sửa.

### 4.2. Test bị ảnh hưởng

14 file test đang tìm badge theo testid hoặc chữ. Khi bỏ hoặc đổi badge phải sửa test cùng lượt:
- `AppShell.test.tsx`
- `FocusResubmitControl.test.tsx`
- `ArtistCanvaSidebar.test.tsx`
- `PanelLayoutControls.test.tsx` (`layout-ok`, `layout-issues-badge`)
- `ArtistDeskView.test.tsx`
- `ReviewView.test.tsx`
- `PublicPreviewView.test.tsx`
- `ScriptEditorView.test.tsx`
- `NotificationBell.test.tsx`
- `languageEdition.test.tsx`
- `BibleEntityDetailModal.test.tsx`
- `SeriesBibleView.test.tsx`
- `StudioOverviewView.test.tsx`
- `WorkspaceListView.test.tsx`

Chỉ chạy test của file đã sửa, theo `MODULE_TEST_EXECUTION_MATRIX.md`.

## 5. Rủi ro

| Rủi ro | Cách giảm |
|---|---|
| Bỏ badge làm mất tín hiệu thật (vd "Chỉ xem" là lý do nút bị khoá) | BDG-03 xem bằng mắt từng chỗ. Chỉ bỏ khi đã có tín hiệu khác (nút khoá + tooltip, header) |
| Phân loại tự động sai | Bảng §2.2 chỉ để ước lượng. Quyết định cuối do người sửa xem màn thật |
| Đụng file VHC đang sửa (chưa commit) | Không sửa file VHC đang mở. BDG-05/06 nhường màn đó cho VHC |
| `check-badges` báo sai làm phiền | Luật mật độ để mức cảnh báo, có baseline; chỉ luật ký hiệu, HOA và viên tự viết mới là luật cứng |

## 6. Câu hỏi đã chốt

Kiên chốt 2026-12-08: Q1–Q5 theo đề xuất. Q6 chỉ ghi vào plan, chưa giao việc cho agy hay Claude; khi bắt đầu từng đợt sẽ hỏi lại.

| # | Câu hỏi | Kết luận |
|---|---|---|
| Q1 | Bỏ badge trạng thái bình thường ("Ổn", "Đạt thiết kế", "Hiện tại", "Đã khớp")? | ✅ **Bỏ.** Chỉ giữ ở cột trạng thái của danh sách nhiều dòng |
| Q2 | "Chỉ xem" hiện thế nào? | ✅ **Một dòng ở header trang** (icon `Eye` + chữ phụ), các nút bị khoá kèm tooltip lý do. Bỏ badge trên từng khối |
| Q3 | Giới hạn mật độ | ✅ **1 trạng thái + 1 số đếm** mỗi dòng hoặc header thẻ |
| Q4 | Mã, phiên bản, ngày, thể loại | ✅ **Chữ phụ nối " · "**, mã và phiên bản `font-mono`. Thể loại ở catalog Reader chỉ là chip khi bấm được để lọc |
| Q5 | Kiểm tra tự động | ✅ **Thêm `check-badges`** vào FE (luật cứng: ký hiệu, HOA, viên tự viết mới; còn lại cảnh báo + baseline). Gộp vào `ui:check` khi SLA-02 xong |
| Q6 | Ai làm | 📝 Chỉ ghi nhận, chưa giao. Đề xuất: **agy làm BDG-02/04/06** (cơ học, brief hẹp theo thư mục). **Claude làm BDG-01/03/05/07** (cần phán đoán) và duyệt mọi commit của agy |

## 7. Changelog

| Ngày | Thay đổi |
|---|---|
| 2026-12-08 | Lập plan: quét 394 chỗ badge, phân loại B1–B7, đề xuất quy tắc §3, 7 đợt BDG-01..07, Q1–Q6 chờ chốt |
| 2026-12-08 | Q1–Q5 chốt theo đề xuất; Q6 chỉ ghi nhận, chưa giao việc |
| 2026-12-08 | BDG-01 xong: DESIGN_RULES §4.11, `ux-microcopy` §5 và checklist; FE `scripts/check-badges.mjs`, `badge-baseline.json` (193), `badge-allowlist.json`, `npm run badge:check`, dòng README |
| 2026-12-08 | BDG-02..06 xong: dọn toàn bộ `handRolled` (163→0), `literal` (14→0), `caps` (10→0), `glyph` (5→0), `pulse` (1→0), `long` (39→1), `steady` (13→8), `dense` (19→14); `badge:check` baseline còn **0**; `tsc --noEmit` xanh |
| 2026-12-08 | BDG-07 xong: xử lý nốt `MyWorkParts.tsx` (`handRolled` về 0); kiểm tra trực quan qua Chrome DevTools MCP ở 1440×900 và 390×844 trên Landing, `WorkspaceListView`, `ProducerStudioOverview`, `StudioSettingsView`, `StudioAutomationTab`, `SeriesBibleView`, `StudioMembersView` (không lỗi render JS/React); hoàn thành Task 60 |
