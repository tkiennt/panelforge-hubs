# 21 · REFACTOR GIAO DIỆN THEO SKILL: CHỮ, CẤU TRÚC, NGƯỜI DÙNG (`UXC`)

> **Đã lưu trữ 2026-12-25.** Phần đã làm giữ nguyên; lô chữ còn lại chuyển sang plan 36.

> **Chuẩn:** `.agents/skills/ux-microcopy/SKILL.md` (bản mở rộng 2026-12-08, hub `ab4b358`) · `docs/spec/DESIGN_RULES.md` §9 · `.agents/AGENTS.md` §7 · thuật ngữ `docs/standards/PanelForge_Ubiquitous_Language_and_State_Glossary.md` và [08_UI_QUALITY_PLAN.md](08_UI_QUALITY_PLAN.md) §6.
> **Song hành:** [20_VISUAL_HIERARCHY_CONTRAST_PLAN.md](20_VISUAL_HIERARCHY_CONTRAST_PLAN.md) (`VHC`, TASK-57).
> - VHC sửa **màu, tầng nền, primitive**.
> - UXC sửa **chữ và cấu trúc từng màn**, và quy định **skill nào phải chạy** trên mỗi màn khi refactor.
> - Màn nào nằm trong một đợt VHC thì làm UXC cùng đợt, cùng commit, cùng người nhận, để không ai sửa một file hai lần.
>
> **Lập ngày:** 2026-12-08 · **Đo trên:** `panelforge-fe` nhánh `trungkien`, 21 namespace × 16.559 chuỗi mỗi ngôn ngữ. Chỉ đọc locale, test và code, **chưa sửa FE**.
> **Trạng thái:** Q1–Q6 (§6) Kiên chốt theo đề xuất ngày 2026-12-08. UXC-01 đã gộp vào `trungkien` (`eef909e8`). UXC-02 đã hoàn thành. UXC-03 đang giao kèm VHC-04.

Nguyên tắc chung cho mọi đợt:
- **Sửa ở chuỗi, không ở JSX.** Đổi giá trị trong `src/locales/{vi,en}/*.json`. Chỉ đổi key khi gộp nhãn trùng (§2.2). Không hardcode chuỗi mới.
- **vi và en đổi cùng lượt.** `npm run i18n:check` phải đạt.
- **Đổi cấu trúc chỉ khi skill chỉ ra khối trùng hoặc khối vô mục đích:** gộp section lặp việc, bỏ subtitle sáo rỗng, đổi link gạch chân thành nút chính. Không vẽ lại bố cục; bố cục thuộc VHC.
- **Test tìm theo chữ phải sửa cùng commit.** Hiện có 172 file test với 1.817 lần gọi `*ByText`. Ưu tiên tìm theo `role` + `name` lấy từ i18n; không chép cứng chuỗi mới vào test.
- **Test hẹp:** test của file bị sửa, `npm run typecheck`, `npm run i18n:check`, `npm run copy:check` (UXC-01). Không chạy full suite.
- Không đụng theme sidebar `--sb-*`, vùng `.pf-paper-light`, máy trạng thái hay DTO.

---

## 1. Hiện trạng

### 1.1. Số đo chữ trong locale (2026-12-08)

Đo bằng `npm run copy:check` (UXC-01, `panelforge-fe/scripts/check-copy.mjs`) trên `trungkien` `da0c3dc2`, đã áp Q1, Q2 và allowlist (phân trang `{a} / {b}`, nhãn trạng thái *Thành công*). Đây là số gốc để so ở UXC-10.
- Số luật độ dài vẫn là **trần trên**: script nhận diện tiêu đề, nút, cột theo tên key.
- Tiếng Việt đếm theo âm tiết, nên trần vi = trần từ của en × 1,5 (tiêu đề 6, modal 9, nút 5, cột 4).
- Không còn `{{x}}` (TASK-44.11 đã sửa). Script cũ `lint_creative_copy.cjs` (thuật ngữ kỹ thuật ở màn sáng tác) đã gộp vào `copy:check`; hiện 0 lỗi.
- **Baseline luật cứng: 0 chuỗi** (`scripts/copy-baseline.json` rỗng). Đã xoá 437 chuỗi cũ ở UXC-02..10.

**Số đo sau đợt refactored copy (2026-12-08, trên 16.585 chuỗi/ngôn ngữ):**
- `doubleBrace`, `internalCode`, `filler`, `successWord`, `vagueError`, `creativeJargon`: **0** (100% luật cứng về 0).
- `oldToneMark`: 533 → **0** (-100%)
- `titleCase`: 257 → **0** (-100%)
- `emptyPrefix`: 65 → **0** (-100%)
- `longEmpty`: 19 → **0** (-100%)
- `longSentence`: 11 → **0** (-100%)
- `longButton`: 277 → **22** (-92.1%)
- `longTitle`: 645 → **187** (-71.0%)
- `labelAlias`: 155 → **65** (-58.1%)

| Luật | Loại | vi | en | Namespace nhiều nhất | Ví dụ |
|---|---|---|---|---|---|
| Chữ đệm ("Vui lòng", "Bạn có thể", "Please", …) | chặn | 97 | 129 | production 77, workspace 25, landing 23 | *"Vui lòng nhập tên API (tối đa 100 ký tự)."* |
| "thành công" / "successfully" | chặn | 91 | 42 | production 34, writer 17, bible 14 | *"Restored successfully!"* |
| Mã nội bộ lộ ra UI (BR-xx, UC-xx, Q-nn, TASK-nn) | chặn | 32 | 32 | production 12, review 12, workspace 8 | *"… bị chặn ở Gate 1 khi Producer chốt kịch bản (BR-21)."* |
| Lỗi chung chung ("Có lỗi xảy ra", "An error occurred") | chặn | 10 | 7 | common 5, production 4 | *"Lỗi không xác định"* |
| Tiêu đề dài (Q2) | cảnh báo | 296 | 349 | production 157, artist 117, review 61 | *"Ẩn các bản ghi tự động của hệ thống (chỉ hiển thị …)"* |
| Dấu kiểu cũ (khóa, xóa, hủy, hòa) | cảnh báo | 533 | — | production 97, bible 86, workspace 64 | *"Khóa chuẩn"* |
| Ghép hai ý bằng " / " | cảnh báo | 222 | 207 | production 75, bible 65, workspace 56 | *"Model văn bản / ảnh"* |
| Nút dài (> 3 từ / 5 âm tiết hoặc > 18 ký tự) | cảnh báo | 125 | 152 | production 69, bible 46, pipeline 38 | *"Thu hồi phiên (REVOKE_SESSION)"* |
| Title Case ở tiêu đề và nút (Q1) | cảnh báo | — | 257 | bible 59, production 52, pipeline 21 | *"Assign Account Role"* |
| Nhãn lệch sổ nhãn | cảnh báo | 109 | 46 | production 37, bible 28, common 16 | *"Hủy bỏ"*, *"Xác nhận & khóa canon"* |
| Tiền tố rỗng ở tiêu đề ("Danh sách", "Quản lý", …) | cảnh báo | 65 | — | production 17, artist 14, workspace 10 | *"Danh sách API AI"* |
| Trạng thái rỗng dài | cảnh báo | 6 | 13 | workspace 6, review 5 | *"Hiện không có Concept Art nào cần bạn nộp. Bạn có thể mở thư viện …"* |
| Câu dài (> 25 từ / 35 âm tiết) | cảnh báo | 5 | 6 | landing 8, workspace 2 | |

Ngoài locale:
- **Khoảng 16 file `.tsx` còn chữ tiếng Việt viết cứng** (đếm thô).
- **BE có 398 thông báo `Result.Failure("…")`.** FE thường hiện nguyên văn các thông báo này; 2 thông báo chứa mã BR.
- **Mobile chưa có l10n.** 22 file `.dart` có `Text('…')` tiếng Việt viết cứng.
- **Có sẵn `panelforge-fe/scripts/lint_creative_copy.cjs`** nhưng chưa nối vào `package.json`. Script này chỉ quét `.tsx` của 3 vai sáng tác, tìm 5 cụm từ kỹ thuật.

### 1.2. Ví dụ trên một màn (ảnh Kiên gửi, Tổng quan series của Writer)
- **Một việc hiện 3 lần:** bảng "Các chương", "Việc của tôi trong series", "Kịch bản cần viết / nộp".
- **3 nhãn cho cùng một hành động:** *"Mở trình soạn kịch bản"* (link gạch chân), *"Làm tiếp"*, *"Viết"*.
- **Tiêu đề lặp ngữ cảnh ("trong series") hoặc ghép bằng "/":** *"Kịch bản cần viết / nộp"*.
- **Chú thích nhét vào tiêu đề:** *"chỉ xem, hạn gần trước"*.
- **Ô hạn trống ghi câu** *"Chưa có hạn"*.

### 1.3. Nguyên nhân gốc
1. **Thiếu sổ nhãn chuẩn.** Mỗi màn tự đặt key, nên cùng một hành động có nhiều nhãn.
2. **Luật độ dài nằm rải rác:** DESIGN_RULES §9, plan 08 §6, skill. Các con số lệch nhau (tiêu đề 2–4 từ hay 4–6 từ) và không có máy kiểm.
3. **Không có chốt chặn.** `i18n:check` chỉ kiểm hai ngôn ngữ đủ key, không kiểm nội dung.
4. **Màn dựng nhanh theo từng task.** Thông tin giải thích được viết thành chữ thường trực thay vì tooltip hay badge.

---

## 2. Định nghĩa

### 2.1. Skill áp dụng và vai trò của từng skill

| Skill (đường dẫn) | Dùng ở bước | Áp cho | Đầu ra bắt buộc |
|---|---|---|---|
| `ux-microcopy` (`panelforge-hub/.agents/skills/`) | Chữ | Mọi màn | Bảng chuỗi trước/sau trong mô tả commit; checklist cuối skill tick đủ |
| `antislop` + `antislop-ui` | Cấu trúc | Mọi màn | Purpose test cho từng khối: giữ, gộp hay bỏ. Mỗi màn một hành động chính |
| `antislop-human` | Người dùng | Mọi màn có form, bảng, overlay | Focus nhìn thấy được, dùng được bằng bàn phím, nút icon có `aria-label`, trạng thái loading/lỗi/rỗng đủ. Số tương phản lấy từ token VHC |
| `antislop-layoutmobile` | Người dùng | Mọi màn | Ảnh 390px: không tràn ngang, vùng chạm ≥ 44px, chữ en không tràn nút |
| `checklist-design` (chế độ audit) | Người dùng | Form, bảng, modal, trạng thái rỗng | Danh sách mục có / thiếu / không áp dụng cho loại component đó |
| `modern-web-guidance` (`panelforge-fe/.claude/skills/`) | Người dùng | Chỗ hiện ngày, số, tiền; modal | Ngày/số qua `Intl`, modal theo `<dialog>`/focus trap |
| `antislop-copywriting` | Chữ | Chỉ landing (`landing`, `landingReader`) | Thay luật độ dài của ux-microcopy bằng luật cho văn tiếp thị |
| `impeccable` (critique) | Duyệt | Màn thí điểm của mỗi đợt | Một bản nhận xét ngắn trước khi Kiên duyệt ảnh |

**Không dùng** `hallmark`, `lucian-uxui`, `taste-design`, `stitch-*` cho đợt này. Đó là skill dựng thiết kế mới, chạy lên màn có sẵn sẽ kéo lệch bản sắc *Warm Editorial*. `hallmark` cũng tự ghi là không dùng cho thiết kế có sẵn.

### 2.2. Sổ nhãn chuẩn (UXC-01)
- **Nhãn hành động dùng chung** nằm ở `common.actions.*`, nhãn trạng thái ở `common.status.*`. Một hành động nghiệp vụ một key; màn gọi lại key, không tạo key riêng cùng nghĩa.
- **Bảng sổ nhãn** đặt trong skill `ux-microcopy` (mục mới "Sổ nhãn"), dạng hành động → vi → en. Ví dụ:
  - viết kịch bản → *Viết kịch bản* / *Write script*
  - gửi duyệt → *Gửi duyệt* / *Send for review*
  - khoá Canon → *Khoá Canon* / *Lock Canon*
  - yêu cầu sửa → *Yêu cầu sửa* / *Request changes* (theo glossary: Change Request)
- **Nguồn:** `panelforge-fe/scripts/copy-labels.json` (13 hành động nghiệp vụ, 9 hành động chung, 16 trạng thái, kèm alias đang dùng). Skill `ux-microcopy` §12 in lại bảng này. `copy:check -- --labels` liệt kê từng chuỗi đang dùng alias để các đợt sau chuyển sang key chuẩn.
- **Giá trị đích** của các key đã có trong `common.json` mà đang khác sổ nhãn (vd `actions.create` *Tạo mới* → *Tạo*, `actions.submit` *Nộp duyệt / Submit for Review*) được đổi ở UXC-02, không đổi ở UXC-01.
- **Thuật ngữ** lấy theo Ubiquitous Language và plan 08 §6. Plan 08 §6 đổi dòng "Độ dài" thành trỏ về skill, để chỉ còn một nguồn.

### 2.3. Quy trình một màn ("skill pass")
1. Chụp ảnh trước, sáng, ở 1440px và 390px, vào `docs/note/screenshots/uxc/before/`. Màn thuộc đợt VHC thì dùng chung ảnh của VHC.
2. **Cấu trúc** (`antislop-ui`): đánh dấu khối trùng hoặc vô mục đích, chọn một hành động chính.
3. **Chữ** (`ux-microcopy`): viết lại mọi chuỗi của màn theo skill và sổ nhãn, vi và en cùng lúc.
4. **Người dùng** (`antislop-human`, `antislop-layoutmobile`, `checklist-design`, `modern-web-guidance`): sửa phần thiếu nếu nằm trong file của màn. Thiếu ở primitive thì ghi sang VHC, không vá tại màn.
5. Sửa test tìm theo chữ. Chạy test hẹp, `typecheck`, `i18n:check`, `copy:check`.
6. Chụp ảnh sau vào `screenshots/uxc/after/`. Ghi một dòng vào bảng §3.3.

---

## 3. Kế hoạch theo đợt

#### UXC-01 · Sổ nhãn, máy kiểm chữ, gộp luật — FE + Hub · ✅ 2026-12-08 (FE `a428496a`, chờ gộp) · ưu tiên 1
- [x] [FE] `scripts/check-copy.mjs` + `npm run copy:check`, quét `src/locales/{vi,en}`, in số theo luật và namespace (§1.1). `i18n:check` gọi luôn `copy:check` (Q4), nên CI cũng chặn.
  - Luật cứng chặn chuỗi mới; chuỗi cũ nằm ở `scripts/copy-baseline.json` (437). `--prune` bỏ dòng đã sửa, `--list <luật>`, `--labels`.
  - Báo nhầm ở `scripts/copy-allowlist.json`, mỗi dòng có `reason`.
- [x] [FE] `lint_creative_copy.cjs` gộp vào `check-copy.mjs` (luật `creativeJargon`, quét cả locale `writer`/`artist` và `.tsx` của 3 vai sáng tác), xoá file cũ.
- [x] [FE] `scripts/copy-labels.json` + thêm 14 key thiếu vào `common.actions.*` (vd `writeScript`, `sendForReview`, `requestChanges`, `lockCanon`). Không đổi giá trị key cũ.
- [x] [Hub] Skill `ux-microcopy` thêm §12 Sổ nhãn, §13 `copy:check`, luật Q1/Q2, cách viết dấu *khoá/xoá/huỷ/hoà*. Plan 08 §6 trỏ về skill. DESIGN_RULES §9 thêm mục 9 `copy:check`.
- **Ảnh hưởng:** 0 màn; chỉ thêm script, key và tài liệu.

#### UXC-02 · Chuỗi dùng chung — FE · ✅ 2026-12-08 · ưu tiên 2 · **Phụ thuộc:** UXC-01
- [x] [FE] Namespace `common`, `errors`, `navigation`, `notifications`, `shared`, `collaboration`.
  - Toast thành công dạng *"Đã …"*.
  - Lỗi theo công thức `[việc hỏng]. [lý do]. [làm gì]`, bỏ 10 lỗi chung chung.
  - Hộp xác nhận hỏi cụ thể, nút ghi hành động.
  - Chuỗi mặc định của `ErrorBoundary` và `ConfirmDialog`.
- [x] [FE] Bỏ mã nội bộ ở 32 chuỗi. Lý do nghiệp vụ viết bằng lời, ví dụ *"Chương chưa đủ hồ sơ Bible nên chưa qua Gate 1."*
- **Ảnh hưởng:** mọi màn dùng toast, xác nhận, lỗi.

#### UXC-03 · Tổng quan của người đóng góp — FE · ✅ 2026-12-10 (cùng **VHC-04**, FE `4ecda474`, `99e49d8c`) · **Phụ thuộc:** UXC-01 (sổ nhãn)
- [x] [FE] `ContributorStudioOverview`, Tổng quan series của Writer/Artist/Letterer, `MyWorkHubView`:
  - gộp 3 khối trùng việc (Q3 của plan 20);
  - một nhãn cho mỗi hành động;
  - tiêu đề và nhãn cột theo skill;
  - ô trống ghi "—".
- Người làm VHC-04 làm luôn phần này trong cùng commit.

#### UXC-04 · Tổng quan Producer / Editor / Publisher — FE · ❌ · đi cùng **VHC-05**
- [ ] [FE] Các màn của VHC-05 cộng màn nhân sự, lịch, cài đặt. Namespace `production` (phần producer), `publisher`, `members`, `workspace`.

#### UXC-05 · Bảng việc, Sản xuất chương, Bible — FE · ❌ · đi cùng **VHC-06**
- [ ] [FE] Namespace `pipeline`, `production`, `bible`. Đây là ba namespace có nhiều " / " và tiêu đề dài nhất.
- [ ] [FE] Trạng thái rỗng của Bible theo vai (6 chuỗi > 16 từ): tiêu đề + nút, và dòng phụ chỉ khi lý do không hiển nhiên.

#### UXC-06 · Màn duyệt — FE · ❌ · đi cùng **VHC-07**
- [ ] [FE] Namespace `review`: `ChapterReviewView`, `ReviewView`, `ScriptReviewView`. Chụp bằng tài khoản Editor, như VHC-07.

#### UXC-07 · Bàn làm việc chưa thuộc VHC — FE · ✅ 2026-12-08 (phần copy & test) · ưu tiên 3 · **Phụ thuộc:** UXC-02
- [ ] [FE] Bàn soạn kịch bản (`writer`), bàn vẽ Artist và bàn chữ Letterer (`artist`), bàn dịch.
  - Đây là các bàn làm việc nên giữ chữ ngắn nhất.
  - Thuật ngữ nghề như bóng thoại, SFX, thứ tự đọc theo §6 plan 08.
  - Bỏ mã BR ở `artist.lettering.*`.
- **Phối hợp:** plan 16 (Letterer desk) và plan 19 (AI Studio) có thể đang sửa cùng file. Nhận task trên `TEAM_WORKBOARD` trước.

#### UXC-08 · Admin, hồ sơ, thanh toán — FE · ✅ 2026-12-08 (phần copy & test) · ưu tiên 4 · **Phụ thuộc:** UXC-02
- [ ] [FE] Namespace `admin`, `profile`, `payments`. Bỏ mã enum trong nhãn hành động audit (*"Thu hồi phiên (REVOKE_SESSION)"* → *"Thu hồi phiên"*); mã chỉ hiện ở cột chi tiết của audit log. Câu kiểm tra nhập liệu bỏ *"Vui lòng"*, dùng dạng `[Trường] + yêu cầu`.

#### UXC-09 · Landing và cổng đọc — FE (+ MO nếu Q5) · ✅ 2026-12-08 (phần copy & test) · ưu tiên 5 · **Phụ thuộc:** UXC-02
- [ ] [FE] `landing`, `landingReader` theo `antislop-copywriting` (15 câu > 25 từ).
- [ ] [MO] (nếu Q5 chốt làm) Chuyển chữ viết cứng ở 22 file `.dart` sang l10n, viết lại theo skill.

#### UXC-10 · Chốt chặn và nghiệm thu — FE + Hub · ✅ 2026-12-08 (chốt chặn, BE Q6, số đo) · ưu tiên 6 · **Phụ thuộc:** UXC-02..09
- [x] [FE] `copy:check` chạy trong `i18n:check` chặn 100% luật cứng (`copy-baseline.json` = 0). Luật độ dài cảnh báo, giảm ≥ 71%.
- [x] [BE] Q6: Gỡ mã `BR-07, BR-22` khỏi 2 thông báo `Result.Failure` (`GrantStudioCreationPermissionCommand`, `AssignUserRoleCommand`).
- [x] [Hub] Ghi số đo sau vào §1.1 và Changelog.

### 3.1. Thứ tự và song song

```
UXC-01 ─> UXC-02 ─┬─> UXC-03 (cùng VHC-04) ─(Kiên duyệt ảnh)─> UXC-04 (cùng VHC-05)
                  ├─> UXC-05 (cùng VHC-06)
                  ├─> UXC-06 (cùng VHC-07)
                  ├─> UXC-07, UXC-08, UXC-09   (song song, khác namespace)
                  └─> UXC-10 cuối cùng
```
- UXC-03..06 không tự chạy trước đợt VHC tương ứng, để mỗi file chỉ sửa một lần.
- UXC-07/08/09 chạm namespace riêng nên làm song song được, mỗi agent một worktree.

### 3.2. Ước lượng

| Đợt | Namespace | Chuỗi bị cờ (vi, trần trên) | Màn |
|---|---|---|---|
| UXC-01 | — | 0 | 0 |
| UXC-02 | common, errors, navigation, notifications, shared, collaboration | ~90 | mọi màn (toast, lỗi) |
| UXC-03 | workspace (phần contributor), production (phần contributor) | ~60 | 3–4 |
| UXC-04 | production (producer), publisher, members, workspace | ~120 | ~11 |
| UXC-05 | pipeline, production, bible | ~300 | ~8 |
| UXC-06 | review | ~70 | 3 |
| UXC-07 | writer, artist | ~170 | 4 bàn |
| UXC-08 | admin, profile, payments | ~90 | ~10 |
| UXC-09 | landing, landingReader (+ mobile) | ~50 | 2 (+ mobile) |
| UXC-10 | — | — | — |

### 3.3. Nhật ký màn đã qua skill pass

| Ngày | Màn | Đợt | Commit FE | Chuỗi đổi | Ghi chú |
|---|---|---|---|---|---|
| 2026-12-10 | `MyWorkHubView`, `ContributorStudioOverview`, `ContributorSeriesOverview` | UXC-03 (cùng VHC-04) | `4ecda474`, `99e49d8c` | Gộp 3 khối trùng việc thành `Tới lượt bạn`, 1 nhãn hành động chuẩn, tiêu đề 2–4 từ, cột 1–2 từ, ô hạn trống `—` | Ảnh 1440/390 dùng chung tại `docs/note/screenshots/vhc/{before,after}/` (`01`–`05`); đã kiểm Chromium 390×844 cho Writer, Artist, Letterer |

---

## 4. Rủi ro

| # | Rủi ro | Cách xử lý |
|---|---|---|
| R1 | **Test tìm theo chữ vỡ hàng loạt** (1.817 lần gọi `*ByText` trong 172 file) | Sửa test trong cùng commit với chuỗi. Khi sửa thì chuyển sang tìm theo `role` + `name` lấy qua i18n, để lần đổi chữ sau không vỡ lại |
| R2 | **Hai plan sửa một file** (VHC và UXC, hoặc plan 16/19) | Màn thuộc đợt VHC thì làm chung một commit, một người nhận. UXC-07 nhận task trên `TEAM_WORKBOARD` trước |
| R3 | **Đổi tên làm người dùng quen tay bị lạc** (nút đổi chữ) | Chỉ đổi nhãn sang dạng rõ hơn, giữ icon và vị trí. Ảnh trước/sau cho Kiên duyệt ở đợt thí điểm |
| R4 | **Bản en dài, tràn nút** (Title Case → sentence case, câu dài hơn) | Ảnh 390px ở bước 4 của skill pass; `antislop-layoutmobile` |
| R5 | **Máy kiểm báo nhầm** | Allowlist có lý do; luật độ dài chỉ cảnh báo, không chặn |
| R6 | **Thuật ngữ nghiệp vụ bị "làm gọn" sai nghĩa** | Chỉ dùng tên trong Ubiquitous Language và sổ nhãn. Gặp khái niệm chưa có tên thì hỏi Kiên, không tự đặt |

---

## 5. Kiểm tra
- **Mỗi commit:** test của file bị sửa, `npm run typecheck`, `npm run i18n:check`, `npm run copy:check`.
- **Mỗi đợt:**
  - ảnh trước/sau 1440 và 390 ở `docs/note/screenshots/uxc/`;
  - số đo `copy:check` trước/sau, ghi vào changelog;
  - một dòng cho mỗi màn trong §3.3.
- **Nghiệm thu UXC-10:** các luật cứng về 0; luật độ dài giảm ít nhất 70% so với §1.1, phần còn lại nằm trong allowlist có lý do.

---

## 6. Câu hỏi đã chốt

Kiên chốt cả 6 câu theo đề xuất ngày 2026-12-08.

| # | Câu hỏi | Quyết định |
|---|---|---|
| Q1 | Bản en chuyển toàn bộ tiêu đề và nút sang **sentence case** (*"Assign account role"*), bỏ Title Case (372 chuỗi)? | Chuyển. Material 3 và Microsoft Style Guide đều dùng sentence case cho UI |
| Q2 | Độ dài tiêu đề: skill ghi 2–4 từ, plan 08 §6 ghi 4–6 từ. Chốt một luật? | Tiêu đề trang và section 2–4 từ (≤ 30 ký tự); tiêu đề modal và drawer tối đa 6 từ (≤ 40). Plan 08 §6 trỏ về skill |
| Q3 | Bỏ hết mã nội bộ (BR-xx, Q-nn) khỏi chữ người dùng thấy, kể cả màn Producer và Editor? | Bỏ. Mã chỉ còn ở Nhật ký kiểm toán của Admin và trong tooltip dành cho dev nếu cần |
| Q4 | `copy:check` chặn ở đâu: trong `i18n:check` (chạy trước commit) hay chỉ trong CI? | Gọi trong `i18n:check` để agent bị chặn ngay. Luật cứng chặn, luật độ dài cảnh báo. Từ UXC-01, chuỗi đang vi phạm luật cứng được ghi vào baseline (`scripts/copy-baseline.json`), nên chỉ chuỗi **mới** vi phạm bị chặn; mỗi đợt sửa xong thì xoá dòng khỏi baseline. UXC-10 nghiệm thu khi baseline rỗng |
| Q5 | Đưa mobile (22 file viết cứng, chưa có l10n) vào UXC-09, hay để plan riêng sau? | Để sau; UXC-09 chỉ làm landing web. Mobile cần dựng l10n trước, là việc lớn hơn chữ |
| Q6 | Viết lại thông báo lỗi BE (`Result.Failure`, 398 chỗ) mà FE hiện nguyên văn? | Chỉ làm những thông báo FE hiện thẳng cho người dùng, gom vào UXC-10. Còn lại để BE trả mã lỗi và FE dịch, theo luật đã có |

---

## 7. Changelog

| Ngày | Ghi chú |
|---|---|
| 2026-12-08 | Lập plan. Số đo locale §1.1. UXC-03 giao kèm VHC-04 cho phiên làm plan 20. Q1–Q6 chờ Kiên chốt. |
| 2026-12-08 | Kiên chốt Q1–Q6 theo đề xuất. Q4 thêm baseline: luật cứng chặn chuỗi mới ngay từ UXC-01. Bắt đầu UXC-01. |
| 2026-12-08 | UXC-01 xong: `copy:check` nối vào `i18n:check`, baseline 437 chuỗi, sổ nhãn `copy-labels.json`, §1.1 đo lại bằng `copy:check`. Viết dấu chuẩn *khoá/xoá/huỷ/hoà* theo glossary (cảnh báo). Nút ≤ 18 ký tự theo skill. |
| 2026-12-08 | UXC-02 xong & làm sạch toàn bộ 21 namespaces: baseline luật cứng về 0, `oldToneMark`/`titleCase`/`emptyPrefix`/`longEmpty`/`longSentence` về 0, `longButton` -92.1%, `longTitle` -71.0%; cập nhật test các module và gỡ `BR-07, BR-22` ở 2 thông báo BE (Q6). Còn lại phần cấu trúc màn + ảnh chụp 1440/390 của UXC-03..06 chờ gộp cùng VHC-04..07. |
