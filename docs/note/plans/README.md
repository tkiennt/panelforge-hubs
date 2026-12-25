# BỘ KẾ HOẠCH TRIỂN KHAI THEO MODULE — PANELFORGE

> **Nguồn đặc tả:** [`docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md`](../../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md) — bản SSOT duy nhất trong `panelforge-hub`. Bộ plan trong `docs/note/plans/` được quản lý tập trung trong `panelforge-hub` và push lên GitHub cùng `docs/tracking/TEAM_WORKBOARD.md`.
> **Plan tổng (đối chiếu codebase, quyết định đã chốt, changelog chung):** [`note/PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md`](../PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md).
> **Lập ngày:** 2026-11-12. Thay thế toàn bộ plan cũ: `SCRIPT_FLOW_REFACTOR_PLAN.md`, `SERIES_BIBLE_REDESIGN_PLAN.md`, `ANTI_SLOP_REFACTOR_PLAN.md`, `archive/IMPLEMENTATION_PLAN_V2_5.md`, `archive/implement-plan/**`. Phần còn giá trị tham khảo của chúng đã được chép vào plan module tương ứng.

---

## 1. Danh sách module

Cập nhật 2026-12-25 theo mã trên `trungkien`. Trạng thái chi tiết ở khối "Rà ngày 2026-12-25" đầu mỗi file. Việc còn lại theo dõi ở task cha **PLR** (TASK-97) trong backlog.

### 1.1. Đang dùng

| # | File | Prefix | Phạm vi | Còn lại |
|---|---|---|---|---|
| 01 | [01_SCRIPT_PLAN.md](01_SCRIPT_PLAN.md) | `SCR` | Kịch bản, khoá kịch bản ở Gate 1 | Luồng xong. Còn tìm-thay, thống kê, xuất file |
| 02 | [02_BIBLE_PLAN.md](02_BIBLE_PLAN.md) | `BIB` | Series Bible, thời kỳ, Canon | Luồng xong. Còn 3 việc giao diện, 3 ca test |
| 03 | [03_ASSIGNMENT_PLAN.md](03_ASSIGNMENT_PLAN.md) | `ASG` | Lưới việc, giao việc, bàn giao | Còn ASG-04 |
| 04 | [04_ARTWORK_PLAN.md](04_ARTWORK_PLAN.md) | `ART` | Bàn vẽ, đặt chữ, tải ảnh | Còn ART-13, ART-17 |
| 05 | [05_REVIEW_PLAN.md](05_REVIEW_PLAN.md) | `REV` | Gate 2, trả sửa | Còn REV-06; REV-05 chờ Kiên |
| 06 | [06_RELEASE_PLAN.md](06_RELEASE_PLAN.md) | `REL` | Gate 3, ấn bản, phát hành | Còn REL-02, 05, 08, 11 |
| 07 | [07_READER_PLAN.md](07_READER_PLAN.md) | `RDR` | Độc giả, Ví, thống kê đọc | Phần chính xong. Phần còn lại tạm giữ (SCP-1) |
| 09 | [09_MODERN_WEB_PLAN.md](09_MODERN_WEB_PLAN.md) | `MWG` | Chuẩn nền tảng web, bàn phím | Còn MWG-02, 05–08, 11, 14 |
| 10 | [10_PLATFORM_OPS_PLAN.md](10_PLATFORM_OPS_PLAN.md) | `OPS` | Vận hành nền tảng, hạn mức, tiền | Theo trạng thái trong file; tiền mới bị đóng băng (SCP-1) |
| 11 | [11_TRANSLATION_PLAN.md](11_TRANSLATION_PLAN.md) | `TRN` | Dịch theo trang, ấn bản | Theo trạng thái trong file |
| 12 | [12_SFX_MULTILINGUAL_PLAN.md](12_SFX_MULTILINGUAL_PLAN.md) | `SFX` | SFX đa ngôn ngữ | Xong, sót kiểm chồng theo góc xoay |
| 29 | [29_DEMO_DASHBOARD_SEED_PLAN.md](29_DEMO_DASHBOARD_SEED_PLAN.md) | `DSD` | Dữ liệu demo | Còn nghiệm thu và bù chỗ trống |
| 30 | [30_V3_MASTER_PLAN.md](30_V3_MASTER_PLAN.md) | `V3` | Plan tổng V3 | P0, P1, hợp tác Writer–Studio xong |
| 31 | [31_V3_UNHAPPY_CASE_PLAN.md](31_V3_UNHAPPY_CASE_PLAN.md) | `UHC` | Tình huống hỏng | Một phần xong, phần lớn tạm giữ |
| 32 | [32_V3_STORYLINE_PLAN.md](32_V3_STORYLINE_PLAN.md) | `STY` | Cốt truyện | Xong trừ STY-07, 08 (Q62) |
| 33 | [33_V3_UI_REDESIGN_PLAN.md](33_V3_UI_REDESIGN_PLAN.md) | `RDS` | Hệ giao diện | B0 xong; bỏ Figma, viết lại theo giao diện đã chốt 2026-12-25 |
| 34 | [34_V3_MIGRATION_PLAN.md](34_V3_MIGRATION_PLAN.md) | `MIG` | Chuyển sang V3 | P0, P1 xong; P2, P3 chưa mở |
| 36 | [36_MICROCOPY_PLAN.md](36_MICROCOPY_PLAN.md) | `MIC` | Chữ trên giao diện | MIC-01..03 xong; đang làm phần còn lại |
| 37 | [37_UI_COPY_AI_RULES_RESEARCH.md](37_UI_COPY_AI_RULES_RESEARCH.md) | `—` | Luật cho AI viết chữ giao diện | Đang nghiên cứu, chờ Kiên trả lời Q1–Q11 |
| 38 | [38_ASSIGNMENT_UNHAPPY_CASE_RESEARCH.md](38_ASSIGNMENT_UNHAPPY_CASE_RESEARCH.md) | — | Nghiên cứu luồng chia việc và tình huống hỏng | Đề xuất, chờ Kiên duyệt |
| 39 | [39_MERGE_PLAN_2026_12_25.md](39_MERGE_PLAN_2026_12_25.md) | — | Thứ tự gộp nhánh vào `trungkien`, `tam`, `dev` | Đang gộp ở máy, push và promote chờ Kiên |

### 1.2. Đã lưu trữ

Nằm trong [`archive/`](archive/). Đầu mỗi file ghi lý do. Không nhận task từ các file này.

- **Đã làm xong:** 13, 14, 15, 16, 17, 18, 19, 22, 24, 25, 26, 28, 35, `FEEDBACK_UI_AUDIT`, `UI_LIBRARY_REVIEW`, `briefs/`.
- **Không còn hợp hướng hiện tại:** 08, 20, 21, 23, 27, `BADGE_UI_AUDIT`, `IDENTITY_REVIEW`. Thay bằng `DESIGN_RULES.md`, plan 33 và plan 36.

---

## 2. Quy tắc phối hợp: một bộ plan cho cả BE, FE, Mobile

> Đây là **nguồn quy tắc duy nhất** cho mọi agent và thành viên làm ở `PanelForge_FA26SE251` (BE), `panelforge-fe` (FE), `panelforge-mobile` (MO). `CLAUDE.md` của từng repo chỉ trỏ về đây; nếu có chỗ khác nhau thì theo mục này.

### 2.1. Nguồn sự thật

| Loại | Vị trí duy nhất | Ghi chú |
|---|---|---|
| Đặc tả nghiệp vụ | `panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md` | Bản SSOT duy nhất trên GitHub. Chỉ đổi khi user chốt quyết định (ghi vào bảng "Nhật ký quyết định" Q-n). Không giữ bản sao ở các repo code BE/FE/Mobile. |
| Plan tổng | `panelforge-hub/docs/note/PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md` | Đối chiếu codebase, quyết định đã chốt, changelog chung. |
| Task | `panelforge-hub/docs/note/plans/0X_*.md` | Một task chỉ nằm ở **một** plan module. Không tạo file plan trong các repo code; plan cũ đã xong chuyển vào `docs/note/plans/archive/`. |

### 2.2. Cấu trúc một task dùng chung nhiều repo

1. **ID:** `<PREFIX>-<nn>` (vd `ASG-03`); ghi chú "cũ …" giữ ID cũ (`P1-03`, `S2-01`, `GĐ6`…) để tra lịch sử commit.
2. **Dòng tiêu đề ghi repo tham gia:** `— DB + BE + FE + MO`. Trạng thái: ✅ xong · 🟡 có một phần / lệch đặc tả · ❌ chưa có · ⏸️ hoãn · 🔍 chưa xác minh kỹ (đọc code xác nhận trước khi sửa) · 🔄 đang làm (xem §2.4).
3. **Sub-task gắn tiền tố repo:** `- [ ] [BE] …`, `- [ ] [FE] …`, `- [ ] [MO] …`, `- [ ] [DB] …`, `- [ ] [QA] …`. Task cũ chưa có tiền tố: agent nhận task thêm tiền tố khi bắt đầu.
4. **Hợp đồng API trước:** task có cả BE và FE/MO phải có khối `**Hợp đồng API:**` (endpoint, request/response DTO, mã lỗi) do BE ghi vào task **trước khi** FE/MO bắt đầu phần gọi API. FE/MO không tự đặt tên trường; thiếu thì hỏi BE qua task.
5. **Phụ thuộc:** dòng `**Phụ thuộc:**` liệt kê task phải xong trước (xem sơ đồ §3).

### 2.3. Thứ tự làm và merge

1. **[DB] → [BE]:** migration + domain + handler + endpoint + test, build xanh, merge cục bộ vào `{work-branch}` của BE, ghi Hợp đồng API vào task. (Chỉ push lên remote khi hoàn thành module lớn hoặc khi user yêu cầu).
2. **[FE] và [MO] song song** sau khi BE đã có trên `{work-branch}` (hoặc làm phần UI không gọi API trước, nối API sau).
3. Mỗi repo merge vào `{work-branch}` **của chính repo đó**; không đẩy nhánh feature lên remote (`.agents/AGENTS.md` §6).
4. Đổi hợp đồng API sau khi FE/MO đã dùng: BE ghi rõ thay đổi vào task, đánh `[ ]` lại các sub-task FE/MO bị ảnh hưởng.

### 2.4. Nhận task để không đụng nhau

1. **Trước khi code**, thêm một dòng vào §2 "Đang làm" của [`TEAM_WORKBOARD.md`](../../tracking/TEAM_WORKBOARD.md) (người/phiên, repo, ID task, nhánh, file chính dự kiến), đổi trạng thái task sang 🔄, rồi commit cục bộ `docs(tracker): start …`. Workboard là bảng nhận task duy nhất (§5 dưới đây chỉ trỏ về đó). Một phần repo của một task chỉ có **một** người nhận; BE và FE của cùng task có thể do hai người khác nhau.
2. **Không nhận** task mà cột "File chính" đụng file đang có ở §2 workboard của task khác; chờ hoặc phối hợp với người đang giữ.
3. **Worktree / Sandbox theo số lượng Agent:**
   - **Khi 1 Agent làm việc đơn lẻ:** **KHÔNG tạo sandbox**, làm việc và commit trực tiếp trong repository chính ở nhánh `{work-branch}`.
   - **Khi có từ 2 Agent trở lên chạy song song:** Tạo sandbox riêng cho từng agent qua lệnh: `powershell -ExecutionPolicy Bypass -File .agents\scripts\worktree_manager.ps1 -Action create -AgentRole <task-id viết thường> -Module <task-id viết thường> -Target <backend|frontend|mobile|all>`. Dùng ID task làm `AgentRole` để mỗi task có sandbox riêng (`panelforge-agent-<task-id>`). Sau khi tạo, kiểm tra `git branch --show-current` đúng `feature/<task-id>-be|fe|mobile`.
4. **Xong sub-task:** Nếu làm trên sandbox worktree thì merge cục bộ vào `{work-branch}` và dọn worktree; nếu làm trực tiếp 1 agent thì commit rõ ràng vào `{work-branch}`. Đổi trạng thái task, ghi Changelog (mục 2.5); chuyển dòng trong `TEAM_WORKBOARD.md` sang "Đã xong" kèm thay đổi API/DB, commit `docs(tracker): finish …`. **KHÔNG push sau mỗi lần làm; chỉ push remote khi hoàn thành trọn vẹn 1 module lớn hoặc khi user yêu cầu.**

### 2.5. Sửa file plan an toàn (`docs/` của `panelforge-hub`, chia sẻ qua GitHub)

0. `git -C panelforge-hub pull` trước khi sửa; sửa xong commit cục bộ `docs(<scope>): …`. Không push sau mỗi lần sửa nhỏ; chỉ push khi hoàn thành module lớn hoặc khi user yêu cầu.
1. Đọc lại file ngay trước khi sửa; chỉ sửa **khối task của mình** và **thêm dòng** vào Changelog/bảng §5. Không viết lại cả file, không sắp xếp lại task của người khác.
2. Task đã xong không xoá, không di chuyển; giữ làm lịch sử.
3. Việc mới phát sinh: thêm task mới (ID tiếp theo) vào plan module đúng mảng, kèm tiền tố repo; quyết định cần user chốt thì ghi vào mục "Còn mở" của plan tổng, không tự quyết.
4. Ghi Changelog ở **plan module** và **plan tổng** (ngày, task, repo, nhánh/commit).

### 2.6. Kiểm tra & chất lượng

1. Chỉ `dotnet build` / `npm run typecheck` / `npm run i18n:check` / `flutter analyze`. Không chạy test runner trừ khi user yêu cầu, nhưng **phải viết/cập nhật test** cho mọi đổi luật nghiệp vụ.
2. Agent: BE = `backend-expert`, FE = `frontend-expert`, MO = `mobile-expert`, DB = `db-architect`, QA = `qa-tester`, REV = `architect-reviewer` (nên chạy trước khi merge task nhiều repo).
3. UI mới phải qua checklist [08_UI_QUALITY_PLAN.md §5](archive/08_UI_QUALITY_PLAN.md#5-checklist-kiểm-định-mỗi-màn-hình) và thuật ngữ §6; Mobile theo `panelforge-mobile/lib/theme/app_theme.dart`.

---

## 3. Thứ tự & phụ thuộc

Sơ đồ phụ thuộc cũ (SCR S0–S6, REL-01, ASG-01…) đã bỏ vì mọi mục trong đó đã xong hoặc đã huỷ. Việc còn lại nằm ở task cha **PLR** (TASK-97) trong backlog:

- PLR-1 (BE), PLR-2 (Producer), PLR-3 (Writer, Bible, Editor), PLR-4 (chuẩn web) và plan 36 sửa các file khác nhau. Hai phiên FE cùng chạy thì mỗi phiên một worktree.
- PLR-3 chạy sau PLR-2. PLR-4 chạy sau cùng ở FE vì quét nhiều file.
- PLR-5 (dữ liệu demo, nghiệm thu theo vai) làm sau khi các đợt trên đã gộp.

## 4. Những gì đã bỏ khỏi plan cũ (không làm)

| Nguồn cũ | Hạng mục | Lý do bỏ |
|---|---|---|
| `SCRIPT_END_TO_END_REFACTOR_MASTER_PLAN.md`, `PAGE_BASED_SCRIPT_EDITOR_AND_DYNAMIC_ENTITY_LINKING_PLAN.md` | Toàn bộ | Bị thay bởi `01_SCRIPT_PLAN.md` (thiết kế mới có `ScriptStatus`, `ScriptLineKind`, Scene ẩn) |
| `LUCIAN_UXUI_ENHANCEMENT_INTEGRATION_PLAN.md` | #017 thanh trượt nghiêng, #020 hiệu ứng mực dâng, #280 mô phỏng khử nhiễu AI, #093 hạt mừng hoàn thành, #255 thẻ kéo nghiêng | Trang trí, trái AGENTS.md §7.2 (anti-slop). Các mục có chức năng thật được giữ trong plan module |
| `IMPLEMENTATION_PLAN_V2_5.md` | Phase 1–2 | Đã xong; phần còn lại (Phase 3) chuyển vào `03_ASSIGNMENT_PLAN.md` |
| `archive/implement-plan/completed/*` (13 file) | Toàn bộ | Đã hoàn thành; quy chuẩn màu/chữ đã nằm trong `panelforge-hub/docs/spec/DESIGN_RULES.md`. Bảng thuật ngữ và checklist còn mở chép vào `08_UI_QUALITY_PLAN.md` |
| `panelforge-fe/docs/implement-plan/ongoing/editor-review-screens.md` | Phần "Next" | Chép vào REV-06 và REL-03. Đã gỡ khỏi repo (FE `9b4577b`) cùng việc đổi quy trình tài liệu sang `note/plans/` |
| `PanelForge_FA26SE251/docs/superpowers/plans/2026-10-31-native-dotnet-panel-splitter.md` | Task 5–6 | Chép vào ART-13. Đã gỡ khỏi repo (BE `c74649d`) |

---

## 5. Đang làm (bảng nhận task — §2.4)

Gộp vào §2 "Đang làm" của [`docs/tracking/TEAM_WORKBOARD.md`](../../tracking/TEAM_WORKBOARD.md) từ 2026-11-12 để chỉ còn một bảng nhận task.
