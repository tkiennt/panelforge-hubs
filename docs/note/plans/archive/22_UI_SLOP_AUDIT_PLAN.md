# 22 · KIỂM TRA GIAO DIỆN THEO SKILL CHỐNG AI-SLOP (`SLA`)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` · `.agents/AGENTS.md` §7.2 · skill trong `.agents/skills/`: `antislop`, `antislop-ui`, `antislop-human`, `antislop-layoutmobile`, `antislop-code`, `antislop-copywriting`, `checklist-design`, `impeccable`, `ux-microcopy`.
> **Nối tiếp:** [08_UI_QUALITY_PLAN.md](08_UI_QUALITY_PLAN.md) (`UIQ`). Plan này làm phần **đo và kiểm tra** mà UIQ-07 (chốt chặn, `slop_scan.ps1`) và UIQ-08 (kiểm định cuối) còn bỏ ngỏ.
> **Song hành:** [20](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (`VHC`, tầng nền và tương phản) và [21](21_UI_COPY_SKILL_REFACTOR_PLAN.md) (`UXC`, chữ). Lỗi badge chuyển sang [23](23_UI_BADGE_DIET_PLAN.md) (`BDG`).
> - SLA **không sửa màn**. SLA tìm lỗi, ghi lại, rồi chuyển từng lỗi sang đợt VHC/UXC/UIQ đang phụ trách màn đó.
> - Ngoại lệ duy nhất: tài liệu và script kiểm tra.
>
> **Lập ngày:** 2026-12-08 · **Đo trên:** `panelforge-fe` `trungkien` `da0c3dc2`, không tính `*.test.*`.
> **Trạng thái:** SLA-01..05 hoàn thành (2026-12-08). Xem báo cáo [docs/audit/ui-slop-2026-12/REPORT.md](../../../audit/ui-slop-2026-12/REPORT.md).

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

#### SLA-02 · `ui:check`: chốt chặn trong mã — FE · ✅ 2026-12-08 · ưu tiên 2 · **Phụ thuộc:** SLA-01 · thay UIQ-07 `slop_scan.ps1`
- [x] [FE] `scripts/check-ui.mjs` + `npm run ui:check`, cùng kiểu `copy:check`: baseline (`ui-baseline.json`, 403 vi phạm luật cứng), allowlist (`ui-allowlist.json`), `--list`, `--prune`, `--write-baseline`, `--json`.
- [x] [FE] Gắn vào `npm run quality` và `.github/workflows/ci.yml`, không gắn vào `i18n:check`.
- [x] Ghi số đo baseline vào plan 08 §2.

#### SLA-03 · Kiểm tra màn chạy thật bằng Playwright — FE + QA · ✅ 2026-12-08 · ưu tiên 3 · **Phụ thuộc:** SLA-01
- [x] [QA] `e2e/audit/ui-audit.spec.ts`: quét 47 màn ở 1440×900 và 390×844 cho đủ 9 vai trò, xuất `docs/audit/ui-slop-2026-12/audit-results.json`, `audit-table.md` và 94 ảnh trong `shots/`.
- [x] Không thêm dependency; chỉ chạy khi gọi `npx playwright test e2e/audit` (loại trừ khỏi CI mặc định).

#### SLA-04 · Kiểm tra bằng mắt từng màn — QA · ✅ 2026-12-08 · ưu tiên 3 · **Phụ thuộc:** SLA-03
- [x] Chấm đủ 47 màn theo bảng kiểm 10 mục + số đo Playwright + `copy:check`; ghi mỗi màn 1 dòng vào `docs/audit/ui-slop-2026-12/REPORT.md`.

#### SLA-05 · Báo cáo và chuyển lỗi — Hub · ✅ 2026-12-08 · ưu tiên 4 · **Phụ thuộc:** SLA-02..04
- [x] `REPORT.md`: tổng theo mức, theo vai, top 10 màn tệ nhất, phân công mọi P0/P1 về VHC/UXC/UIQ/BDG/ART-12 và task mới `SLA-F1`.
- [x] Cập nhật plan 08 §2 và UIQ-07 trỏ sang SLA-02.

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
| 2026-12-08 | Hoàn thành SLA-02 (`npm run ui:check` + baseline 403 + CI), SLA-03 (`e2e/audit/ui-audit.spec.ts` đo 47 màn, 94 ảnh), SLA-04/05 (`REPORT.md`, cập nhật plan 08 §2 & UIQ-07, tạo task `SLA-F1`). |
