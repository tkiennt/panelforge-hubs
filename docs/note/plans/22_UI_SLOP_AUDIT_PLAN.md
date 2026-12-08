# 22 · KIỂM TRA GIAO DIỆN THEO SKILL CHỐNG AI-SLOP (`SLA`)

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` · `.agents/AGENTS.md` §7.2 · skill trong `.agents/skills/`: `antislop`, `antislop-ui`, `antislop-human`, `antislop-layoutmobile`, `antislop-code`, `antislop-copywriting`, `checklist-design`, `impeccable`, `ux-microcopy`.
> **Nối tiếp:** [08_UI_QUALITY_PLAN.md](08_UI_QUALITY_PLAN.md) (`UIQ`). Plan này làm phần **đo và kiểm tra** mà UIQ-07 (chốt chặn, `slop_scan.ps1`) và UIQ-08 (kiểm định cuối) còn bỏ ngỏ.
> **Song hành:** [20](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (`VHC`, tầng nền và tương phản) và [21](21_UI_COPY_SKILL_REFACTOR_PLAN.md) (`UXC`, chữ). Lỗi badge chuyển sang [23](23_UI_BADGE_DIET_PLAN.md) (`BDG`).
> - SLA **không sửa màn**. SLA tìm lỗi, ghi lại, rồi chuyển từng lỗi sang đợt VHC/UXC/UIQ đang phụ trách màn đó.
> - Ngoại lệ duy nhất: tài liệu và script kiểm tra.
>
> **Lập ngày:** 2026-12-08 · **Đo trên:** `panelforge-fe` `trungkien` `da0c3dc2`, không tính `*.test.*`.
> **Trạng thái:** Q1–Q8 (§6) Kiên chốt theo đề xuất 2026-12-08. SLA-01 xong.

---

## 1. Hiện trạng

### 1.1. Các skill mâu thuẫn với chuẩn của dự án

Đã đọc hết 8 skill (2026-12-08):
- Chỉ `ux-microcopy` được viết cho PanelForge. 7 skill còn lại là bản chung của bên thứ ba.
- Vài luật trong các skill đó **phạt đúng bản sắc đã chốt** của PanelForge (*Warm Editorial & Tactile Paper*).
- Agent nào chạy skill nguyên văn sẽ đề xuất sửa ngược DESIGN_RULES.

| Chủ đề | Skill nói | DESIGN_RULES / plan nói | Hệ quả nếu để nguyên |
|---|---|---|---|
| Icon | `antislop` R-04, `antislop-ui`: icon "kiểu Lucide" là dấu hiệu slop | Chỉ dùng Lucide (§2.3) | Agent đòi đổi bộ icon |
| Phông và tông màu | `impeccable` `new-work.md`: Playfair, Plus Jakarta, nền kem + serif + cam đất là "cụm AI" | Đúng bộ phông và màu của PanelForge | Agent đòi đổi bản sắc |
| Cỡ chữ tối thiểu | `impeccable` (`typeset`, `harden`, `adapt`): thân chữ ≥ 16px | Thân 14px, chữ phụ ≥ 12px | Báo lỗi hàng loạt sai |
| Gạch dài "—" | `antislop` R-02: cấm trong mọi chữ | Ô bảng trống ghi "—" (skill `ux-microcopy` §3, DESIGN_RULES §9) | Hai skill cãi nhau |
| Eyebrow, chữ hoa giãn | `impeccable` craft-floor, `antislop` R-06: cấm | Eyebrow sienna, header bảng chữ hoa (DESIGN_RULES §4.8.2, §4.8.5); plan 20 dùng | 127 chỗ bị báo |
| Sọc trái màu | craft-floor: cấm `border-left` > 1px | `border-l-4` (§1.2), sọc cam 3px "tới lượt bạn" (plan 20) | 56 chỗ bị báo |
| Kính mờ | `antislop` R-10: tối đa 1–2 phần tử | Header dính, modal, toolbar nổi (DESIGN_RULES §1.2); plan 20 bỏ kính | Ba nguồn ba ý |
| Nút viên thuốc | `antislop` R-11: cấm `rounded-full` khắp nơi | CTA, badge `rounded-full` (§1.5) | Báo sai toàn bộ nút |
| Số màu | `antislop` R-29: 2–3 màu + 1 nhấn | 6 màu ngữ nghĩa + 8 tông screentone (§4.10) | Báo sai |
| Thẻ đều nhau | craft-floor, R-14: tránh lưới thẻ đều | Thẻ cùng chiều cao (§3.2) | Cần chốt cho từng loại màn |
| Tooltip `?` | `antislop-layoutmobile`: hover phải có bản chạm | Giải thích đặt trong tooltip hover | Mobile không đọc được |
| `100vh` | `antislop-layoutmobile`: dùng `dvh` | `h-[calc(100vh-4rem)]` (§3.4) | Lỗi thanh địa chỉ mobile |
| Chữ lớn khi tính tương phản | `antislop`, `antislop-human`, `contrast-check.py`: "18px+" | WCAG: 24px, hoặc 18,66px đậm | Skill cho qua chữ đáng ra trượt |

Lỗi tài liệu và skill cần sửa, không cần chốt:
- DESIGN_RULES §1.4 ghi `stone-900` là `#171717` (đúng là `#1C1917`) và `stone-600` là `#555555` (đúng là `#57534E`).
- DESIGN_RULES §7 bắt chạy `npm run quality` (full vitest) sau mỗi lô, trái AGENTS §3.6.
- AGENTS §7.2.5 tả `antislop-code` là "giữ code logic ngắn gọn", nhưng skill này chỉ dọn comment.
- `antislop` R-26 cho phép `// TODO` kèm nhãn "Coming soon", trái AGENTS §7.1.2.
- `impeccable` ghi lệnh dạng `.agent/skills/impeccable/scripts/…`. Đây là đường dẫn dự phòng: skill tự thay bằng thư mục chứa `SKILL.md`, nên không phải lỗi. Nhưng thư mục `scripts/` không có binary, nên launcher sẽ tải từ GitHub. **Không chạy.**
- `antislop` hỏi chế độ mỗi phiên, đọc `%APPDATA%`, ghi `anti-slop/audit-NNN.md`, cần `DESIGN.md`/`antislop.md` (không có).
- `checklist-design` dùng công cụ Figma MCP (không có); thiếu file LICENSE.
- `panelforge-fe/PRODUCT.md` ghi React 18 (thực tế 19), nền `#FAF8F5` (DESIGN_RULES `#FAF9F5`; plan 20 sẽ đổi tầng nền ở VHC-08).
- Plan 20 dùng nhãn *"Mở trình soạn"*, trong khi sổ nhãn (plan 21) chốt *"Viết kịch bản"*.

Luật trùng ở nhiều nơi, cần chọn **một nơi giữ**:
- Tương phản: token test của plan 20.
- Chữ đệm, từ sáo, Title Case: `copy:check`.
- Số liệu bịa, Sparkles, kính, gradient, emoji: script `ui:check` mới (SLA-02).
- 44px, focus, `aria-label`: kiểm tra Playwright (SLA-03) và primitive `IconButton`.

### 1.2. Số đo mã FE (2026-12-08)

So với mốc 2026-11-11 trong plan 08 §2. Đo bằng `git grep` ở HEAD, chưa trừ báo nhầm.

| Chỉ số | Plan 08 (11-11) | Nay | Ghi chú |
|---|---|---|---|
| Chữ < 12px (`text-[8..11.5px]`) | 1209 / 122 file | 20 / 11 file | gần xong |
| Màu lệch bảng (zinc, slate, gray, neutral, indigo, pink, purple, sky, cyan, fuchsia, red) | rất nhiều | 276 / 70 file | `neutral-*` 123 chỗ ở màn đọc truyện, `ArtistCanvaSidebar` |
| Hex viết cứng trong className | — | 364 / 73 file | nhiều mã xám lạnh kiểu VS Code (`#171717`, `#18181B`, `#3E3E42`, `#007ACC`) |
| File dùng `backdrop-blur` | 81 | 22 | |
| `Sparkles` | 15 file | 56 file / 125 chỗ | 30 file nằm ngoài đường dẫn AI, cần rà tay |
| Eyebrow chữ hoa giãn | — | 127 / 60 file | chờ Q4 |
| Sọc trái `border-l-2/4` | — | 56 / 36 file | chờ Q5 |
| Overlay tự dựng `fixed inset-0` | — | 10 / 7 file | trái mặc định `<dialog>` của FE |
| `console.*` | — | 82 / 36 file | `ScriptEditorView` 11 |
| Emoji trong `.tsx` / locale vi | — | 45 / 21 file · 53 | |
| `.tsx` > 600 dòng / > 400 dòng | 29 file > 840 | 86 / 127 | lớn nhất `ArtistDeskView` 4330 |
| View/modal không dùng `useTranslation` | 212 / 227 | 16 / 167 | |
| Số liệu bịa kiểu "99.4% AI Continuity" | có | 0 | UIQ-01 đã gỡ |

Chưa đo được bằng grep: vùng chạm, cuộn ngang ở 390px, focus nhìn thấy được, nút icon thiếu `aria-label`, tương phản thực tế trên màn.

---

## 2. Định nghĩa

### 2.1. Thứ tự ưu tiên khi skill mâu thuẫn
1. Business rules, bảo mật, dữ liệu.
2. `DESIGN_RULES.md` và các plan đã chốt (20, 21). Đây là **"brief"** mà `antislop` R-37 và `impeccable` nói "brief thắng".
3. `ux-microcopy` (skill duy nhất viết cho PanelForge).
4. Các skill chung còn lại, sau khi áp bảng ghi đè §2.2.

### 2.2. Bảng ghi đè cho PanelForge (SLA-01)
Một mục mới trong DESIGN_RULES (§10) liệt kê luật nào của skill chung **không áp dụng** hoặc **áp dụng có điều kiện**, theo các quyết định ở §6. AGENTS §7.2.5 trỏ về mục này. **Không sửa nội dung skill bên thứ ba**, chỉ sửa đường dẫn hỏng của `impeccable`, để sau này còn cập nhật bản gốc được.

### 2.3. Ba lớp kiểm tra
| Lớp | Công cụ | Bắt được | Khi chạy |
|---|---|---|---|
| Mã | `npm run ui:check` (SLA-02) + `copy:check` | Màu, cỡ chữ, hex, kính, gradient, emoji, Sparkles ngoài AI, overlay tự dựng, div bấm được, `100vh`, file quá dài | Mỗi commit, CI. Luật cứng chặn chuỗi/chỗ mới, cái cũ nằm trong baseline |
| Màn chạy thật | Playwright `e2e/audit/ui-audit.spec.ts` (SLA-03) | Cuộn ngang ở 390px, vùng chạm < 44px, nút icon thiếu tên, ảnh thiếu kích thước, tương phản chữ thực tế | Mỗi đợt VHC/UXC, không chạy mỗi commit |
| Mắt người | Bảng kiểm từng màn (SLA-04) theo `antislop` (purpose test), `antislop-ui`, `checklist-design` (audit), `impeccable` (critique), ảnh 1440 + 390 | Một tiêu điểm mỗi màn, khối vô mục đích, thẻ lồng thẻ, ngân sách màu cam, eyebrow lặp tiêu đề, trạng thái rỗng/lỗi/loading, chữ tự nhiên | Một lần cho toàn bộ màn, sau đó theo từng đợt |

### 2.4. Mức độ lỗi
- **P0, trung thực:** số liệu bịa, nút "AI" không gọi AI, báo thành công giả, mã nội bộ lộ ra.
- **P1, dùng được:** không bấm được trên mobile, cuộn ngang, focus mất, tương phản dưới AA, thiếu trạng thái lỗi/rỗng.
- **P2, bản sắc:** sai token, màu lệch bảng, kính/gradient/glow, Sparkles ngoài AI, emoji.
- **P3, gọn:** khối trùng, chữ dài, eyebrow thừa, thẻ lồng thẻ.

---

## 3. Kế hoạch theo đợt

#### SLA-01 · Bảng ghi đè và sửa tài liệu — Hub · ✅ 2026-12-08 (trừ nhãn plan 20) · ưu tiên 1
- [x] [Hub] DESIGN_RULES §10 "Skill chung ở PanelForge": bảng ghi đè §2.2 theo Q1–Q8, thứ tự ưu tiên §2.1.
- [x] [Hub] Sửa lỗi tài liệu §1.1: mã hex §1.4, dòng `npm run quality` §7 → test hẹp theo AGENTS §3.6, `100vh` → `dvh` §3.4 (Q7), kính mờ ở Level 3 và toolbar nổi → nền đặc (Q3), tooltip mở bằng chạm (§9.6, skill `ux-microcopy` §11), AGENTS §7.2.5 tả đúng `antislop-code` và trỏ về §10, ngưỡng "chữ lớn" WCAG ghi trong §10.
- [x] [Hub] `impeccable`: không sửa skill (đường dẫn `.agent/…` là dự phòng hợp lệ); DESIGN_RULES §10 ghi "không chạy launcher, chỉ đọc `reference/`". `antislop` chạy chế độ audit chỉ đọc, không hỏi chế độ, không ghi `anti-slop/` (§10).
- [ ] [Hub] Plan 20: nhãn nút theo sổ nhãn (*"Viết kịch bản"*). Plan 20 đang có thay đổi chưa commit của phiên VHC, nên **phiên VHC sửa** khi làm VHC-04/UXC-03.
- [x] [FE] `PRODUCT.md`: React 19, màu nền và mực đúng, trỏ về DESIGN_RULES (FE `a556ba91`, nhánh `feature/uxc-01-fe`).

#### SLA-02 · `ui:check`: chốt chặn trong mã — FE · ❌ · ưu tiên 2 · **Phụ thuộc:** SLA-01 · thay UIQ-07 `slop_scan.ps1`
- [ ] [FE] `scripts/check-ui.mjs` + `npm run ui:check`, cùng kiểu `copy:check`: baseline (`ui-baseline.json`), allowlist có lý do, `--list`, `--prune`.
  - **Chặn:** chữ < 12px; `slate/gray/zinc/neutral-*`; icon ngoài Lucide; `bg-clip-text`/chữ gradient; glow `shadow-[0_0_…]`; `<div|span onClick>`; overlay `fixed inset-0` ngoài `shared/ui`; emoji trong `.tsx` và locale; số liệu dạng `+12%` trong locale.
  - **Cảnh báo:** hex trong className ngoài bảng token; `backdrop-blur` ngoài chỗ Q3 cho phép; `Sparkles`/`Wand2` ngoài danh sách thư mục AI; eyebrow, sọc trái (theo Q4, Q5); `100vh`; `animate-pulse/bounce/ping` ngoài Skeleton/Spinner; `outline-none` không kèm `focus-visible:`; `console.*`; `.tsx` > 600 dòng.
- [ ] [FE] Gộp vào ESLint hay chạy riêng: gọi trong `npm run quality` và CI, **không** gắn vào `i18n:check`.
- [ ] Ghi số đo vào §1.2 (cột "baseline").

#### SLA-03 · Kiểm tra màn chạy thật bằng Playwright — FE + QA · ❌ · ưu tiên 3 · **Phụ thuộc:** SLA-01
- [ ] [QA] `e2e/audit/ui-audit.spec.ts`: đăng nhập từng vai bằng tài khoản seed, mở danh sách màn §3.1, ở 1440 và 390:
  - `scrollWidth > clientWidth` (cuộn ngang);
  - phần tử bấm được < 44×44 ở 390;
  - `button`/`a` không có tên truy cập;
  - `img` thiếu `width`/`height`/`aspect-ratio`;
  - chữ có tương phản tính được < 4,5 (3 với chữ lớn theo WCAG);
  - chụp ảnh vào `docs/audit/ui-slop-2026-12/shots/`.
- [ ] Kết quả xuất JSON + bảng Markdown. Không thêm dependency (axe-core cần hỏi Kiên, Q8).
- [ ] Chỉ chạy khi cần (`npx playwright test e2e/audit`), không vào CI mặc định.

#### SLA-04 · Kiểm tra bằng mắt từng màn — QA (agent + Kiên) · ❌ · ưu tiên 3 · **Phụ thuộc:** SLA-03 (dùng ảnh của nó)
- [ ] Bảng kiểm một màn (rút từ các skill, đã áp ghi đè §2.2), mỗi mục đạt / lỗi Px / không áp dụng:
  1. Một tiêu điểm, một hành động chính (antislop purpose test, `impeccable` critique).
  2. Không khối trùng việc, không khối vô mục đích, không thẻ lồng thẻ.
  3. Màu cam chỉ cho hành động chính và "tới lượt bạn"; violet chỉ cho AI/Bible.
  4. Không kính, glow, gradient, emoji trang trí; Sparkles chỉ ở chức năng AI thật.
  5. Số liệu có nguồn từ API; không trạng thái hay thành công giả.
  6. Đủ trạng thái loading / rỗng / lỗi / không có quyền.
  7. Form: nhãn luôn hiện, lỗi dưới ô; bảng: header 1–2 từ, ô trống "—" (`checklist-design` audit cho form, table, modal, empty state).
  8. Bàn phím: focus nhìn thấy, Esc đóng modal, thứ tự tab hợp lý.
  9. 390px: không tràn, nút đủ lớn, tooltip mở được bằng chạm.
  10. Chữ: kết quả `copy:check` của các key màn dùng (chuyển sang UXC).
- [ ] Danh sách màn theo vai (khoảng 40 màn): Guest/Landing, Reader, Producer, Writer, Artist, Letterer, Editor, Publisher, Admin, màn chung (Việc của tôi, Thông báo, Hồ sơ). Mỗi màn một dòng trong `docs/audit/ui-slop-2026-12/REPORT.md`.
- [ ] Agent chấm trước bằng ảnh + mã. Kiên duyệt các lỗi P0/P1 và 5 màn mẫu.

#### SLA-05 · Báo cáo và chuyển lỗi — Hub · ❌ · ưu tiên 4 · **Phụ thuộc:** SLA-02..04
- [ ] `REPORT.md`: tổng theo mức, theo vai, top 10 màn tệ nhất, đề xuất thứ tự.
- [ ] Mỗi lỗi gán về một nơi sửa: đợt VHC (màu, tầng, primitive), đợt UXC (chữ, khối trùng), UIQ-01 (trung thực), UIQ-03/ART-12 (file lớn), hoặc task mới. Không mở task trùng.
- [ ] Cập nhật plan 08 §2 bằng số mới; đánh dấu UIQ-07 chuyển sang SLA-02.

### 3.1. Thứ tự
```
Q1–Q8 ─► SLA-01 ─┬─► SLA-02 ─────────────┐
                 └─► SLA-03 ─► SLA-04 ───┴─► SLA-05
```
SLA-02 và SLA-03 làm song song được (khác file). SLA-04 nên chạy **sau VHC-04 và UXC-03** để không chấm lại màn sắp sửa; các màn khác chấm ngay.

### 3.2. Ước lượng
| Đợt | Công | Ghi chú |
|---|---|---|
| SLA-01 | 0,5 ngày | tài liệu |
| SLA-02 | 1 ngày | dùng lại khung `check-copy.mjs` |
| SLA-03 | 1–1,5 ngày | cần seed đủ tài khoản các vai |
| SLA-04 | 2 ngày agent + 0,5 ngày Kiên | ~40 màn |
| SLA-05 | 0,5 ngày | |

---

## 4. Rủi ro
- **R1. Agent chạy skill nguyên văn** và sửa ngược DESIGN_RULES (đổi Lucide, đổi phông, bỏ "—"). Chặn bằng SLA-01 trước mọi đợt khác.
- **R2. Báo nhầm nhiều làm người ta bỏ qua script.** Luật chưa chắc thì để cảnh báo; luật cứng phải gần 0 báo nhầm, có allowlist.
- **R3. Chấm màn đang được VHC/UXC sửa** thì phí công. Theo thứ tự §3.1.
- **R4. Thiếu tài khoản seed cho Editor, Publisher** (plan 21 đã gặp). SLA-03 kiểm seed trước.
- **R5. Launcher `impeccable` tải binary từ mạng.** Cấm chạy; chỉ đọc tài liệu tham chiếu.

## 5. Kiểm tra
- SLA-01: DESIGN_RULES §10 có đủ Q1–Q8; AGENTS §7.2.5 trỏ về §10.
- SLA-02: `ui:check` thoát 0 trên HEAD với baseline; thêm một chỗ `text-[10px]` mới thì thoát 1.
- SLA-03: spec chạy xanh trên dữ liệu seed, xuất đủ ảnh 1440 + 390.
- SLA-04/05: mỗi màn trong danh sách có một dòng; mỗi lỗi P0/P1 có nơi sửa.

---

## 6. Câu hỏi đã chốt

Kiên chốt cả 8 câu theo đề xuất ngày 2026-12-08. Bảng ghi đè ở DESIGN_RULES §10.

| # | Câu hỏi | Quyết định |
|---|---|---|
| Q1 | Dấu "—" | Giữ cho ô bảng trống và khoảng ngày; cấm trong câu văn. `antislop` R-02 không áp cho ô bảng |
| Q2 | Lucide, bộ phông, tông kem–cam bị skill gọi là "dấu hiệu AI" | Giữ nguyên theo DESIGN_RULES. Bỏ qua `antislop` R-04 và phần "AI cluster" của `impeccable` |
| Q3 | Kính mờ | Chỉ ở header dính và nền sau modal. Thẻ, toolbar nổi, panel: nền đặc (khớp plan 20) |
| Q4 | Eyebrow và chữ hoa giãn | Giữ header cột bảng chữ hoa và eyebrow sienna ở `PageHeader`. Bỏ eyebrow trang trí lặp lại tiêu đề trong thẻ (rà 127 chỗ) |
| Q5 | Sọc trái màu | Chỉ khi báo trạng thái: "tới lượt bạn", cảnh báo, lỗi, AI. Không dùng để trang trí |
| Q6 | Cỡ chữ và nút tròn | Giữ thân 14px, phụ 12px, CTA/badge `rounded-full`. Bỏ ngưỡng 16px của `impeccable` và `antislop` R-11 |
| Q7 | `100vh` và tooltip trên mobile | Đổi sang `dvh`. Tooltip `?` phải mở được bằng chạm và focus (sửa ở primitive `Tooltip`) |
| Q8 | Thêm `@axe-core/playwright` cho SLA-03? | Chưa thêm. Tự viết các kiểm tra ở SLA-03; axe xét lại sau khi có kết quả đầu |

---

## 7. Changelog
| Ngày | Ghi chú |
|---|---|
| 2026-12-08 | Lập plan. Rà 8 skill, ghi 13 mâu thuẫn và 9 lỗi tài liệu (§1.1); đo lại mã FE (§1.2). Q1–Q8 chờ Kiên chốt. |
| 2026-12-08 | Kiên chốt Q1–Q8 theo đề xuất. SLA-01 xong: DESIGN_RULES §10, sửa §1.2, §1.4, §3.4, §7, §9.6; AGENTS §7.2.5; `PRODUCT.md`. Sửa nhận định sai: đường dẫn `.agent/…` của `impeccable` là dự phòng hợp lệ. |
