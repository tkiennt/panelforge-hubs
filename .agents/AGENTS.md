# PANELFORGE MULTI-AGENT DEVELOPMENT ARCHITECTURE & SPECIFICATION

> **Dự án:** PanelForge Manga Production Platform (`SEP490_FA26SE251`)  
> **Kiến trúc hệ thống:** Multi-Repo gồm:  
> - Backend: .NET 9 Clean Architecture + CQRS MediatR + EF Core + PostgreSQL 16 + PanelForge.AI  
> - Web Frontend: React 19 + TypeScript + Tailwind CSS + Base UI (headless) + TanStack Query  
> - Mobile App: Flutter 3.44 + Dart 3.12 + Riverpod + GoRouter + Dio  
> **Quy chuẩn áp dụng:** Conventional Commits v1.0.0, Zero-Trust RBAC, Content-Addressed Storage (CAS SHA-256).

---

## 1. ĐỘI NGŨ SUB-AGENTS CHUYÊN BIỆT (SPECIALIZED DEV AGENTS)

Hệ thống trợ lý mã nguồn của PanelForge được chia thành 6 sub-agents chuyên trách, định nghĩa trong `.claude/agents/*.md` và được Lead gọi qua công cụ Agent của Claude Code (truyền ID task trong `note/plans/` và đường dẫn sandbox):

```mermaid
flowchart TD
    Lead["Lead Orchestrator (phiên Claude Code chính)"]
    
    subgraph MultiAgents ["Đội ngũ Multi-Agents chuyên môn"]
        BE["backend-expert<br/>(.NET 9 Clean Architecture & CQRS)"]
        FE["frontend-expert<br/>(React 19 & shared/ui)"]
        ME["mobile-expert<br/>(Flutter & Riverpod Mobile)"]
        DB["db-architect<br/>(PostgreSQL & EF Core Migrations)"]
        QA["qa-tester<br/>(xUnit, Vitest & Regression Testing)"]
        REV["architect-reviewer<br/>(Clean Architecture, Security & Commit Rules)"]
    end

    Lead -->|Yêu cầu Backend/API/CQRS| BE
    Lead -->|Yêu cầu Giao diện Web/Canvas/State| FE
    Lead -->|Yêu cầu Ứng dụng Mobile/Reader/Review| ME
    Lead -->|Yêu cầu Schema/Migration/Data| DB
    Lead -->|Kiểm thử tự động & Bắt lỗi| QA
    Lead -->|Thẩm định bảo mật & Kiến trúc| REV

    BE -.->|Bàn giao API Contracts| FE
    BE -.->|Bàn giao API Contracts| ME
    BE -.->|Yêu cầu tạo Migration| DB
    BE -.->|Gửi code kiểm thử| QA
    FE -.->|Gửi code kiểm thử| QA
    ME -.->|Gửi code kiểm thử| QA
    QA -.->|Báo cáo kết quả| REV
    REV -.->|Phê duyệt bàn giao| Lead
```

---

## 2. BẢNG PHÂN VAI & PHẠM VI TRÁCH NHIỆM

| Tên Sub-Agent | Phạm vi thư mục | Trọng tâm công nghệ | Tiêu chuẩn chất lượng / Lệnh kiểm tra (Pre-commit & Test) |
|---|---|---|---|
| **`backend-expert`** | `PanelForge_FA26SE251/src/PanelForge.*` | C# 13, .NET 9, Clean Architecture, MediatR CQRS, Domain Rules, CAS SHA-256 | `dotnet build PanelForge_FA26SE251/PanelForge.slnx`<br/>*(Test khi yêu cầu)*: `powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -Module <name> -Target backend` |
| **`frontend-expert`** | `panelforge-fe/src/*` | React 19, TypeScript, Vite, Tailwind CSS, Base UI (headless cho Popover/Menu/Select/Combobox/Tooltip, bọc trong `src/shared/ui/`), Fabric/Canvas, Zustand, `panelforge-hub/docs/spec/DESIGN_RULES.md` | `cd panelforge-fe && npm run typecheck`<br/>`cd panelforge-fe && npm run i18n:check`<br/>*(Test khi yêu cầu)*: `powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -Module <name> -Target frontend` |
| **`mobile-expert`** | `panelforge-mobile/lib/*` | Flutter 3.44, Dart 3.12, Riverpod, GoRouter, Dio, CachedNetworkImage, Mobile Reader & Review Canvas, `lib/theme/app_theme.dart` | `cd panelforge-mobile && flutter analyze`<br/>*(Test khi yêu cầu)*: `powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -Module <name> -Target mobile` |
| **`db-architect`** | `db/*`, `PanelForge_FA26SE251/src/PanelForge.Infrastructure/Persistence/Migrations/*` | PostgreSQL 16, EF Core Migrations, snake_case mapping, Data Safety | `dotnet ef migrations add`<br/>`powershell -File db/check_db_sync.ps1` |
| **`qa-tester`** | `PanelForge_FA26SE251/test/*`, `panelforge-fe/src/**/*.test.*`, `panelforge-mobile/test/*` | xUnit, Moq, FluentAssertions, Vitest, Edge cases, Role gate assertions | Viết/cập nhật test theo module; CHỈ chạy test module đang sửa + module liên quan theo `MODULE_TEST_EXECUTION_MATRIX.md`; CẤM chạy full test hệ thống |
| **`architect-reviewer`** | Toàn bộ dự án & PRs | Clean Architecture boundaries, RBAC zero-trust, API contracts, Commit conventions | Tuân thủ `note/GIT_COMMIT_CONVENTION.md` |

---

## 2B. NHÁNH LÀM VIỆC THEO MÁY (`{work-branch}`)

Mỗi thành viên push lên một nhánh riêng, nên nhánh làm việc **do người code chọn** và được **ghi nhớ trên từng máy**. Trong mọi quy tắc, tài liệu và brief, `{work-branch}` nghĩa là nhánh đã chọn của máy hiện tại — không bao giờ là một tên nhánh ghi cứng.

- **Nơi lưu:** khóa `panelforge.workBranch` trong `.git/config` của từng repo code (`PanelForge_FA26SE251`, `panelforge-fe`, `panelforge-mobile`). Chỉ tồn tại trên máy này, không commit, không ảnh hưởng máy khác.
- **Đầu phiên (bắt buộc, trước mọi lệnh git ghi):**
  ```powershell
  powershell -File panelforge-hub/.agents/scripts/work_branch.ps1 -Action get
  ```
  - Có giá trị và `Status = OK` → dùng nhánh đó, **không hỏi lại**.
  - `(chua chon)` → hỏi người dùng tên nhánh cá nhân (gợi ý nhánh repo đang đứng), rồi lưu:
    `powershell -File panelforge-hub/.agents/scripts/work_branch.ps1 -Action set -Branch <tên>`
    (thêm `-Repos panelforge-fe` … nếu mỗi repo dùng nhánh khác).
  - `Status = ⚠️ PROTECTED!` (repo đang ở `dev`, `stg`, `main`) → **DỪNG LẠI NGAY! CẤM SỬA HAY COMMIT CODE TẠI ĐÂY**. Chuyển về nhánh làm việc: `git -C <repo> checkout {work-branch}`.
  - `Status = KHAC` (repo đang ở nhánh khác) → báo người dùng và hỏi trước khi `git checkout {work-branch}`; không tự chuyển nhánh khi working tree còn thay đổi.
- **Đổi nhánh:** chỉ khi người dùng yêu cầu, bằng `-Action set`. Agent không tự sửa giá trị đã lưu.
- **Cấm:** commit/push trực tiếp lên `main`, `stg`, `dev`; push lên nhánh của người khác; thay `{work-branch}` bằng tên nhánh lấy từ tài liệu, lịch sử commit hay brief cũ; chọn `main`, `master`, `stg`, `staging`, `dev` làm `{work-branch}`.
- **Multi-agent:** worktree tách từ `{work-branch}` và merge về `{work-branch}`. `worktree_manager.ps1` tự đọc `panelforge.workBranch`; `-BaseBranch` chỉ để ghi đè một lần.
- **Agent ngoài Claude Code** (Antigravity `agy`, Codex…): brief giao việc phải ghi rõ tên nhánh lấy từ `work_branch.ps1 -Action get`.

---

## 2C. MÔ HÌNH PHÂN NHÁNH VÀ BẢO VỆ CÁC NHÁNH PROTECTED (`dev`, `stg`, `main`)

Dự án áp dụng mô hình thăng cấp 4 cấp độ nhánh nghiêm ngặt (chi tiết tại [docs/standards/GIT_BRANCHING_AND_PROMOTION_MODEL.md](../docs/standards/GIT_BRANCHING_AND_PROMOTION_MODEL.md)):

```mermaid
flowchart LR
    WB["Cấp 1: {work-branch}<br/>(Cá nhân / Feature)"]
    DEV["Cấp 2: dev<br/>(Tích hợp chung)"]
    STG["Cấp 3: stg<br/>(Staging / Pre-prod)"]
    MAIN["Cấp 4: main<br/>(Production Release)"]

    WB -->|Merge trực tiếp / promote_branch.ps1<br/>Gate 1: Fast Build / Typecheck (Không cần PR)| DEV
    DEV -->|Đóng Sprint / Lead duyệt<br/>Gate 2: Staging Gate| STG
    STG -->|Nghiệm thu UAT 100%<br/>Gate 3: Release Tag vX.Y.Z| MAIN
```

### 4 Quy tắc Bất Di Bất Dịch cho AI Agent (Zero-Tolerance Guardrails):
1. 🛡️ **TUYỆT ĐỐI CẤM code hoặc commit trực tiếp trên `stg`, `main`:**
   - Được bảo vệ vật lý qua Git hook `commit-msg`. Mọi lệnh `git commit` trực tiếp trên các nhánh này sẽ bị hook từ chối trừ khi là merge commit hợp lệ.
2. 🛡️ **Quy tắc đẩy mã nguồn lên `dev`, `stg`, `main`:**
   - **Nhánh `dev`:** Cho phép các thành viên và AI Agent merge trực tiếp từ `{work-branch}` vào `dev` và push lên `origin/dev` mà **KHÔNG CẦN mở Pull Request** (yêu cầu bắt buộc phải pass Fast Build Gate trước khi merge).
   - **Nhánh `stg`, `main`:** Được bảo vệ vật lý qua Git hook `pre-push`. Tuyệt đối không tự ý push trực tiếp lên `stg`, `main` mà phải qua quy trình promote nghiệm thu.
3. 🛡️ **TUYỆT ĐỐI CẤM force push (`--force`, `-f`):**
   - Không được phép dùng force push trên bất kỳ nhánh chia sẻ nào.
4. 🚀 **KHI NGƯỜI DÙNG YÊU CẦU MERGE / PROMOTE:**
   - **Gộp vào `dev`:** Cho phép merge trực tiếp từ `{work-branch}` vào `dev` (qua `promote_branch.ps1 -From <Nguon> -To dev -Push` hoặc Git CLI thủ công) mà không cần mở PR.
   - **Promote `dev -> stg` hoặc `stg -> main`:** Phải sử dụng script tự động hóa có thẩm định:
     ```powershell
     powershell -File panelforge-hub/.agents/scripts/promote_branch.ps1 -From <Nguon> -To <Dich> -Push
     ```
     Script sẽ tự động chạy pre-flight verification (`dotnet build`, `npm run typecheck`, `flutter analyze`), kiểm tra conflict, và tự động bật cờ an toàn khi push.


---

## 3. NGUYÊN TẮC HOẠT ĐỘNG VÀ HỢP TÁC (OPERATIONAL PROTOCOL)

1. **Quy tắc Multi-Repo (Multi-Repo Boundary Rule):**
   - Workspace gốc `Github/` là một folder tổng hợp, **KHÔNG PHẢI LÀ GIT REPO**.
   - Mọi thao tác git (`status`, `commit`, `push`, `diff`, `worktree`) phải được chạy bên trong từng thư mục repository tương ứng: `PanelForge_FA26SE251`, `panelforge-fe`, hoặc `panelforge-mobile`.

2. **Nguyên tắc Phụ thuộc tầng (Layer Integrity):**
   - `PanelForge.Domain` không phụ thuộc bất kỳ project nào.
   - `PanelForge.Application` chỉ dùng interface từ Domain và Contract.
   - `PanelForge.API` Controllers tuyệt đối không gọi trực tiếp `DbContext`.

3. **Nguyên tắc Bảo mật & RBAC Zero-Trust:**
   - Mọi quyền hạn (Producer, Writer, Artist, Letterer, Editor) phải được kiểm tra qua `WorkspaceRole`, `Assignment`, `PipelineStage` và trạng thái đóng băng `IsScriptFrozen` ở Backend. Frontend & Mobile chỉ phản chiếu để tối ưu UX.

4. **Nguyên tắc Toàn vẹn Dữ liệu:**
   - Không thực thi bất kỳ thao tác phá hủy dữ liệu (DROP, TRUNCATE, DELETE diện rộng).
   - Dữ liệu lịch sử Revision, Bible và Provenance luôn lưu theo cơ chế **Append-Only**.

5. **Quy chuẩn Git Commit bắt buộc:**
   - Định dạng: `<type>(<scope>): <description>` (tối đa 72 ký tự, không chấm cuối câu, động từ mệnh lệnh thì hiện tại).
   - Ví dụ: `feat(script): add chapter bible gate validation logic`

6. **Quy tắc Kiểm thử: CHIA NHỎ THEO MODULE & CHỈ CHẠY TEST LIÊN QUAN (Targeted Modular Testing Invariant):**
   - ❌ **TUYỆT ĐỐI CẤM CHẠY LẠI TOÀN BỘ TEST HỆ THỐNG:** Không bao giờ chạy `dotnet test` cả solution, `npx vitest run` toàn bộ frontend hay `flutter test` toàn bộ mobile. Việc chạy full-system test tiêu tốn hàng nghìn token ngữ cảnh, gây chậm trễ từ 2-5 phút và có nguy cơ timeout/file-lock vô ích.
   - 🎯 **CHỈ CHẠY TEST CỦA MODULE ĐANG SỬA VÀ CÁC THÀNH PHẦN LIÊN QUAN TRỰC TIẾP (IMPACT RADIUS):**
     - Khi sửa module nào, chỉ thực thi test suites của chính module đó và các module phụ thuộc trực tiếp theo ma trận tại [docs/standards/MODULE_TEST_EXECUTION_MATRIX.md](../docs/standards/MODULE_TEST_EXECUTION_MATRIX.md).
     - **Cách chạy chuẩn:** Sử dụng runner tự động:
       ```powershell
       powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -Module <script|bible|assignment|artwork|review|release|reader|auth|collaboration>
       ```
     - Hoặc tự động phát hiện module theo git diff:
       ```powershell
       powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -AutoDetect
       ```
   - ⏱️ **KHI NÀO ĐƯỢC CHẠY TEST RUNNER:**
     - **TUYỆT ĐỐI CẤM tự ý chạy test** sau mỗi prompt hay trước mỗi commit nhỏ thường ngày.
     - **CHỈ CHẠY TEST RUNNER KHI:** (1) Người dùng yêu cầu trực tiếp (*"chạy test"*, *"test tính năng này"*), HOẶC (2) Sau khi hoàn thành một bug-fix/tính năng phức tạp cần nghiệm thu chất lượng trong phạm vi module đó. Bình thường chỉ kiểm tra Fast Build / Typecheck tĩnh.

7. **Quy tắc Git Push: KHÔNG PUSH SAU MỖI LẦN LÀM (Push on Large Module Completion or User Demand Only):**
   - ❌ **TUYỆT ĐỐI CẤM tự ý push sau mỗi lần làm, sau mỗi prompt hay mỗi sub-task nhỏ.**
   - **CHỈ PUSH LÊN REMOTE GITHUB KHI:**
     1. Đã hoàn thành trọn vẹn **1 module lớn** (sau khi đã gộp vào nhánh chính và xác nhận hoàn chỉnh).
     2. **HOẶC khi Người dùng trực tiếp yêu cầu** (ví dụ: *"push code"*, *"push git"*, *"đẩy lên github"*).
   - Trong quá trình phát triển thường ngày: Chỉ commit cục bộ (`git commit`) trong worktree sandbox hoặc gộp cục bộ vào nhánh `{work-branch}`/`main` để lưu vết, tuyệt đối không chạy `git push` lên remote origin.

7. **Giao thức Bàn giao Hợp đồng (Handoff Artifacts Protocol):**
   - Khi `backend-expert` hoàn thành API/Feature: Cung cấp tóm tắt Endpoint, DTO Models (Request/Response) và ví dụ JSON để `frontend-expert` và `mobile-expert` triển khai ngay.
   - Khi `frontend-expert` / `mobile-expert` hoàn thành UI: Bàn giao danh sách component và file test tương ứng cho `qa-tester` nghiệm thu.

8. **Nguyên tắc Đồng bộ UI Design System & Đa ngôn ngữ (UI Consistency & i18n Guardrail):**
   - **Frontend UI:** Bắt buộc tuân thủ `panelforge-hub/docs/spec/DESIGN_RULES.md` ("UI Constitution") và hệ token `src/styles/tokens/studio-tokens.css`.
     - Nền trang trắng (`bg-studio-canvas`), không khung thẻ, không đổ bóng. Các mục tách nhau bằng tiêu đề, đường kẻ 1px và khoảng trắng (DESIGN_RULES §4.8.0).
     - Màu chỉ lấy từ token `studio-*`; không dùng class palette thô (`stone-*`, `gray-*`, `orange-*`…), mã hex, hay truyền class màu vào primitive. `npm run ui:debt` chặn chỗ mới.
     - Việc chính dùng `Button variant='primary'` (cam phẳng).
     - Màu ngữ nghĩa: Tím cho AI, Xanh ngọc (`studio-mint`) cho Duyệt/Xong, Hổ phách (`studio-amber`) cho Cảnh báo/Chờ duyệt, Đỏ (`studio-danger`) cho Lỗi/Sửa, Lam (`--studio-status-info`) cho Đang làm (DESIGN_RULES §1.5).
     - Cỡ chữ tối thiểu `text-xs` (12px), cấm dùng cỡ chữ siêu nhỏ `text-[10px]` hay `text-[11px]`.
     - Phông chữ chuẩn: `font-sans` (Inter) cho toàn bộ giao diện, kể cả tiêu đề; `font-mono` (JetBrains Mono) cho mã, số và trang kịch bản. Font chữ thoại trên trang truyện (`font-studio`, `font-comic`…) là dữ liệu lettering, không dùng cho giao diện.
     - Chỉ dùng icon họ **Lucide Icons** (`w-3.5` inline/badge, `w-4` button/nav).
   - **Chuẩn nền tảng web (Modern Web Guidance):** trước khi viết/sửa HTML/CSS/JS phía client, tra skill offline `panelforge-fe/.claude/skills/modern-web-guidance/` (bản cố định của GoogleChrome/modern-web-guidance). Mặc định bắt buộc và chính sách trình duyệt ở `panelforge-fe/CLAUDE.md` mục "Modern Web Guidance"; kế hoạch refactor ở `docs/note/plans/09_MODERN_WEB_PLAN.md` (`MWG`).
   - **Mobile UI:** Tuân thủ `panelforge-mobile/lib/theme/app_theme.dart` (Tangerine `#F97316`, Paper `#FCF9F2`, Obsidian `#07080D`, Mint `#10B981`, Rose `#EF4444`).
   - **Đa ngôn ngữ (i18n Parity):** Tuyệt đối không hardcode text tiếng Anh hoặc tiếng Việt trực tiếp vào view mới. Mọi chuỗi giao diện phải được khai báo song ngữ đồng thời vào cả 2 tệp:
     - `panelforge-fe/src/locales/vi/<namespace>.json`
     - `panelforge-fe/src/locales/en/<namespace>.json`
     - Kiểm tra bắt buộc qua lệnh: `npm --prefix panelforge-fe run i18n:check` trước khi commit để đảm bảo độ phủ song ngữ đạt 100%.

---

## 3B. KẾ HOẠCH TRIỂN KHAI DÙNG CHUNG (SHARED IMPLEMENT PLAN)

- Cả `backend-expert`, `frontend-expert`, `mobile-expert`, `db-architect`, `qa-tester` làm theo **một bộ plan duy nhất** ở `note/plans/` (plan tổng: `note/PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md`; đặc tả: `docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md`).
- Quy tắc phối hợp ở `note/plans/README.md` §2: nhận task ở §2 "Đang làm" của `docs/tracking/TEAM_WORKBOARD.md` trước khi code (commit + push hub ngay), worktree riêng theo ID task, mỗi agent chỉ làm sub-task có tiền tố repo của mình (`[BE]`/`[FE]`/`[MO]`/`[DB]`/`[QA]`), BE ghi Hợp đồng API vào task trước khi FE/MO nối API, merge từng repo vào `{work-branch}` của repo đó.
- Lead giao task cho sub-agent bằng ID task (vd `RDR-07 [BE]`) kèm đường dẫn sandbox.

## 3C. BACKLOG SSOT DÙNG CHUNG (BẮT BUỘC)

- **Nguồn duy nhất:** Toàn bộ Backlog.md của PanelForge nằm tại `panelforge-hub/backlog/`. Cấm tạo hoặc duy trì bản sao tại `SEP490/backlog/`, trong các repo code, hoặc trong worktree agent.
- **Đầu mỗi phiên:** Liệt kê resource của Backlog và đọc resource đầu tiên `backlog://workflow/overview`. Nếu client không đọc được resource, gọi `backlog.get_backlog_instructions()` với `instruction: overview`.
- **Trước khi thao tác task:** Tìm task hiện có trước. Đọc đúng guide `task-creation`, `task-execution` hoặc `task-finalization` trước khi tạo, thực thi hay hoàn tất task.
- **Cách thao tác:** Chỉ dùng Backlog MCP/CLI; không sửa trực tiếp các file Markdown trong `backlog/`. MCP/CLI phải chạy với project root/cwd là `panelforge-hub`, kể cả khi IDE được mở tại thư mục cha `SEP490`.
- **Git và đồng bộ nhóm:** Task, draft, document, milestone và `backlog/config.yml` là dữ liệu dùng chung, phải được commit trong repo `panelforge-hub`. Không commit `backlog/.locks/`. Chỉ push theo quy tắc Git Push hiện hành; khi user yêu cầu push backlog thì push nhánh làm việc của hub, tuyệt đối không push trực tiếp lên `main`, `stg`.
- **Hướng dẫn thiết lập:** Xem `docs/note/BACKLOG_WORKFLOW.md` để cấu hình MCP khi mở workspace cha hoặc mở riêng repo hub.

## 4. QUY CHUẨN TỐI ƯU CONTEXT & ĐỊNH VỊ 1-CHẠM (ZERO-EXPLORATION PROTOCOL)

Để AI Agent đọc và hiểu source code nhanh nhất, tránh hao tốn token và nhầm lẫn:
1. **Bắt buộc tra cứu Codebase Map & Index trước tiên:**
   - Mọi Agent khi nhận task nghiệp vụ phải mở và tham chiếu ngay [`.agents/CODEBASE_MAP.md`](CODEBASE_MAP.md) hoặc [`.agents/CODEBASE_INDEX.json`](CODEBASE_INDEX.json).
   - Có thể chạy nhanh công cụ: `powershell -File .agents/scripts/find_feature.ps1 -Feature <keyword>` để nhận đúng danh sách file trong 0.2s.
   - **Tuyệt đối không dùng recursive search (quét đệ quy toàn thư mục) nếu vị trí file đã được ánh xạ trong Codebase Map.**
2. **Quy chuẩn Đọc tệp có kiểm soát (Bounded File Reads):**
   - Với các file lớn hơn 200 dòng, tuyệt đối không đọc toàn bộ file nếu chỉ cần kiểm tra 1 hàm/class.
   - Dùng công cụ đọc file với giới hạn dòng (offset/limit) sau khi đã xác định vị trí symbol bằng tìm kiếm (Grep).
3. **Ghi nhớ quyết định:** Không có MCP `agentmemory`. Quyết định nghiệp vụ và kỹ thuật ghi vào plan module trong `note/plans/` (và bảng "Nhật ký quyết định" của spec nếu là quyết định nghiệp vụ do user chốt). Bộ nhớ riêng của Claude Code chỉ dùng cho sở thích làm việc của user.

---

## 5. QUY CHUẨN ĐIỀU PHỐI SANDBOX & WORKTREE THEO SỐ LƯỢNG AGENT

Nhằm tối ưu hóa tài nguyên máy và tốc độ xử lý mà vẫn đảm bảo tính an toàn:

1. **Khi làm việc với 1 Agent duy nhất (Single-Agent Mode - Mặc định):**
   - ❌ **TUYỆT ĐỐI KHÔNG TẠO SANDBOX / WORKTREE.**
   - Agent đọc, sửa mã nguồn, build và commit trực tiếp trên thư mục làm việc của repository (`PanelForge_FA26SE251`, `panelforge-fe`, `panelforge-mobile`, `panelforge-hub`) trên nhánh `{work-branch}` (hoặc nhánh task được user chỉ định).
   - Không sinh thêm thư mục sandbox ngoài `panelforge-agent-*`, tiết kiệm tài nguyên I/O và đơn giản hoá luồng làm việc.

2. **Khi có từ 2 Agent trở lên cùng làm việc song song (Multi-Agent Swarm / Concurrent Mode):**
   - ✅ **BẮT BUỘC TẠO SANDBOX WORKTREE RIÊNG CHO MỖI AGENT** để tránh xung đột file, tranh chấp file lock DLL/build và tranh chấp git head:
     ```powershell
     powershell -ExecutionPolicy Bypass -File ".agents\scripts\worktree_manager.ps1" -Action create -AgentRole <task-id> -Module "<task-id>" -Target <all|backend|frontend|mobile>
     ```
   - `<task-id>` là ID task trong `note/plans/` viết thường (vd `rdr-07`). Sandbox độc lập tại `D:\FPT-STUDY\10_FALL-2026\SEP490\panelforge-agent-<task-id>\`.
   - **Quy tắc Dịch chuyển Đường dẫn khi chạy Multi-Agent:**
     - Backend: `D:/FPT-STUDY/10_FALL-2026/SEP490/panelforge-agent-<task-id>/PanelForge_FA26SE251/`
     - Frontend: `D:/FPT-STUDY/10_FALL-2026/SEP490/panelforge-agent-<task-id>/panelforge-fe/`
     - Mobile: `D:/FPT-STUDY/10_FALL-2026/SEP490/panelforge-agent-<task-id>/panelforge-mobile/`

---

## 6. QUY CHUẨN COMMIT RÕ RÀNG & GỘP TRUNGKIEN TRƯỚC KHI PUSH (ZERO REMOTE EXTRA BRANCHES)

1. **Quy tắc Phân định Môi trường Code (Single-Agent vs Multi-Agent):**
   - **1 Agent:** Code trực tiếp tại repo chính trên nhánh `{work-branch}`, không tạo worktree sandbox.
   - **Từ 2 Agent trở lên:** Bắt buộc tạo worktree sandbox riêng cho từng agent theo lệnh:
     ```powershell
     powershell -ExecutionPolicy Bypass -File ".agents\scripts\worktree_manager.ps1" -Action create -AgentRole <task-id> -Module "<task-id>" -Target <all|backend|frontend|mobile>
     ```

2. **Quy chuẩn Conventional Commits v1.0.0 rõ ràng và chi tiết:**
   - Cấu trúc bắt buộc: `<type>(<scope>): <description>`
   - Tiêu đề tối đa **72 ký tự**, không kết thúc bằng dấu chấm (`.`), sử dụng động từ mệnh lệnh thì hiện tại viết thường (`add`, `fix`, `update`, `refactor`, `remove`, `enforce`).
   - Nội dung `<description>` **PHẢI RÕ RÀNG**, thể hiện chính xác thực thể và hành vi nghiệp vụ được thêm/sửa.
   - ❌ **CẤM COMMIT TỐI NGHĨA:** Tuyệt đối không commit các câu chung chung như: `fix bugs`, `update code`, `wip`, `temp`, `test`, `update`.
   - **Type hợp lệ:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`.
   - **Scope hợp lệ:**
     - Backend: `api`, `auth`, `assignment`, `canvas`, `script`, `asset`, `ai`, `bible`, `publisher`, `consistency`, `chapter`, `export`
     - Frontend: `ui`, `letterer`, `writer`, `artist`, `editor`, `publisher`, `producer`, `reader`, `bible`, `service`
     - Mobile: `mobile`, `reader`, `auth`, `review`, `canvas`, `monetization`, `security`
     - Meta/Docs: `tracker`, `notes`, `convention`, `deps`, `config`, `worktree`
   - **Ví dụ chuẩn:**
     - ✅ `feat(publisher): add publisher role, controller, and query workflows`
     - ✅ `fix(artist): lock active stage to true stage and prevent skipping ahead`
     - ✅ `docs(mobile): add claude agent guidelines`
     - ❌ `fix bugs`
     - ❌ `update frontend`

3. **Quy tắc Kiểm tra Tiền Commit (Fast Syntax Check Only - KHÔNG TỰ CHẠY FULL TEST):**
   - **TUYỆT ĐỐI CẤM chạy test runner toàn hệ thống** (`dotnet test` cả slnx, `vitest` toàn bộ FE, `flutter test` toàn bộ mobile) khi commit sau mỗi prompt.
   - Nếu cần kiểm tra an toàn cú pháp trước khi commit, chỉ chạy biên dịch tĩnh nhanh:
     - Backend: `dotnet build <sandbox>/PanelForge_FA26SE251/PanelForge.slnx`
     - Frontend: `npm --prefix <sandbox>/panelforge-fe run typecheck`
     - Mobile: `flutter --prefix <sandbox>/panelforge-mobile analyze`
   - **Khi cần chạy test:** Chỉ chạy test theo module được phân công và các thành phần liên quan bằng `powershell -File panelforge-hub/.agents/scripts/run_module_tests.ps1 -Module <module>` khi người dùng yêu cầu hoặc sau khi nghiệm thu xong module.

4. **BẮT BUỘC GỘP VÀO `{work-branch}` TRƯỚC KHI PUSH & QUY TẮC PUSH THEO MODULE (Zero Remote Extra Branches & Batch Push Invariant):**
   - ❌ **TUYỆT ĐỐI CẤM PUSH SAU MỖI LẦN LÀM:** Không tự ý chạy `git push` sau mỗi task nhỏ, sau mỗi lượt làm việc hay sau mỗi prompt. Mọi thay đổi bình thường chỉ dừng lại ở commit cục bộ và gộp cục bộ vào nhánh `{work-branch}`.
   - ❌ **TUYỆT ĐỐI CẤM PUSH NHÁNH PHỤ / FEATURE LÊN REMOTE GITHUB:** Không chạy `git push origin feature/...` lên remote repository nhằm tránh rác nhánh và làm phân mảnh lịch sử git trên GitHub.
   - 🚀 **ĐIỀU KIỆN ĐƯỢC PHÉP PUSH LÊN REMOTE:** Chỉ chạy `git push origin {work-branch}` khi:
     1. **Đã hoàn thành trọn vẹn 1 module lớn** (toàn bộ các sub-task của module đã được kiểm tra, build xanh và gộp đầy đủ).
     2. **HOẶC khi Người dùng trực tiếp yêu cầu** (ví dụ: *"push code"*, *"push lên github"*, *"đẩy lên remote"*).
   - **Quy trình gộp và đẩy chuẩn (Chuẩn 5 bước):**
     1. **Commit trong Worktree:** Commit toàn bộ mã nguồn rõ ràng bên trong sandbox worktree.
     2. **Kiểm tra & Gộp cục bộ vào `{work-branch}`:**
        - Quay về thư mục gốc của repository (`PanelForge_FA26SE251`, `panelforge-fe`, hoặc `panelforge-mobile`).
        - Chuyển sang nhánh `{work-branch}`: `git checkout {work-branch}`
        - Kéo code mới nhất từ remote: `git pull origin {work-branch}`
        - Gộp nhánh feature từ worktree vào `{work-branch}`:
          ```powershell
          git merge feature/<module>-<scope> -m "<type>(<scope>): <mo-ta-nghiep-vu-ro-rang>"
          ```
     3. **Chạy kiểm thử nghiệm thu:** Xác nhận build và kiểm tra cú pháp thành công trên nhánh `{work-branch}`.
     4. **Dọn dẹp Worktree cục bộ:** Thu hồi sandbox và xóa nhánh feature cục bộ đã gộp xong:
        ```powershell
        powershell -ExecutionPolicy Bypass -File ".agents\scripts\worktree_manager.ps1" -Action remove -AgentRole <task-id>
        ```
     5. **Đẩy lên Remote (CHỈ THỰC HIỆN KHI XONG MODULE LỚN HOẶC USER YÊU CẦU):**
        - Nếu **chưa** xong module lớn và user **chưa** yêu cầu: Giữ nguyên ở nhánh `{work-branch}` cục bộ, **KHÔNG PUSH**.
        - Nếu **đã hoàn thành 1 module lớn** hoặc **User yêu cầu**:
          ```powershell
          git push origin {work-branch}
          ```
   - **Lệnh tự động 1-chạm:** Có thể chạy action hoàn tất tự động (mặc định chỉ merge và dọn dẹp cục bộ; chỉ thêm `-Push` khi hoàn thành module lớn hoặc khi user yêu cầu):
     ```powershell
     powershell -ExecutionPolicy Bypass -File ".agents\scripts\worktree_manager.ps1" -Action finish -AgentRole <task-id> -Target <all|backend|frontend|mobile> -Message "<type>(<scope>): <mo-ta>" [-Push]
     ```

---

## 7. QUY CHUẨN CHỐNG AI-SLOP TRONG LOGIC & GIAO DIỆN (ANTI-SLOP QUALITY GATE)

> **Mục tiêu tối thượng:** Mọi dòng code, cấu trúc logic và giao diện do AI hỗ trợ xây dựng phải đạt chất lượng của một **kỹ sư và nhà thiết kế chuyên nghiệp (Artisan Craftsmanship)**, loại bỏ triệt để các dấu hiệu cẩu thả, rập khuôn vô hồn đặc trưng của AI ("AI-slop").

### 7.1. Chống AI-Slop trong Kiến Trúc & Logic Nghiệp Vụ (Code & Logic Quality Gate)

1. **Cấm Over-Engineering & Wrapper vô nghĩa (Zero Useless Abstraction):**
   - Tuyệt đối không tạo các file helper/utils chỉ để bọc các hàm có sẵn của ngôn ngữ (ví dụ: `isEmptyString()`, `addNumbers()`, `isValidEmail()` sơ sài bằng 1 dòng regex copypaste).
   - Tuyệt đối không tạo interface khi một class chỉ có duy nhất một implementation cục bộ (trừ khi ranh giới Clean Architecture / DI của Application & Infrastructure bắt buộc).
   - Không sinh thêm code "phỏng đoán tương lai" (YAGNI): Chỉ code đúng và đủ chức năng được yêu cầu; không tự ý thêm export CSV, cache ảo, analytics giả lập, hay các method chưa dùng tới.

2. **Cấm Tautological Comments (Comment Slop):**
   - Tuyệt đối cấm viết comment lặp lại tên hàm/biến rõ nghĩa:
     - ❌ `// Get user by id` trên hàm `GetUserByIdAsync(Guid id)`
     - ❌ `// Set active tab to overview` trên dòng `setActiveTab('overview')`
     - ❌ `// Return ok result` trên dòng `return Ok(response)`
   - Chỉ được viết comment giải thích **TẠI SAO (WHY)** khi có quy tắc nghiệp vụ đặc thù, ràng buộc phức tạp, hoặc giải pháp kỹ thuật ngoại lệ. Nếu code tự thể hiện rõ ràng, hãy giữ code sạch và không để lại comment rác.
   - Cấm để lại code chết bị comment (`// dead code...`) hoặc comment kiểu `// TODO: implement later` trong các module đã bàn giao.

3. **Cấm Xử Lý Lỗi Ảo & Nuốt Exception (No Defensive Error Swallowing):**
   - Tuyệt đối không viết các khối `try...catch` rỗng hoặc chỉ có `catch (Exception ex) { Console.WriteLine(ex); }` / `catch (e) { console.log(e); }` để nuốt lỗi và cho luồng chạy tiếp với dữ liệu rỗng.
   - Khi có lỗi nghiệp vụ: Ném `DomainException` hoặc trả về `Result.Failure(...)` chuẩn mực.
   - Khi có lỗi ngoài dự kiến: Để lỗi nổi lên Global Exception Handler / Error Boundary để ghi log và phản hồi đúng mã HTTP status code (400, 403, 404, 409, 500).
   - Không dùng fallback ảo (magic fallback defaults) để che giấu sự bất đồng bộ giữa backend DTO và frontend interface.

4. **Trọn vẹn Nghiệp vụ Domain (Rich Domain Model over Anemic Slop):**
   - Không biến Domain Entity thành những túi chứa dữ liệu vô tri (anemic property bags) rồi dồn toàn bộ logic kiểm tra vào Controller hay Service phình to.
   - Các bất biến nghiệp vụ (như trạng thái đóng băng `IsScriptFrozen`, kiểm tra chỉ số trang kịch bản, quota trang) phải được đóng gói và xác thực ngay tại Domain Entity / Value Object.

---

### 7.2. Chống AI-Slop trong Thiết Kế & Giao Diện Người Dùng (UI/UX Anti-Slop Gate)

1. **Cấm Cliché & Phấn son vô nghĩa (Zero Gratuitous Eye-Candy):**
   - ❌ **Cấm dải màu tím/hồng ma mị của AI SaaS:** Không tự ý thêm background gradient tím-xanh, đốm sáng mờ ảo (gradient orbs), viền phát sáng neon chỉ để trông "hiện đại".
   - ❌ **Cấm icon lấp lánh (Sparkles) vô tội vạ:** Chỉ dùng icon tia sáng / tím cho những tính năng tích hợp AI thực sự (PanelForge.AI, Consistency Check, Script Generation). Tuyệt đối không gắn vào các nút bấm hoặc tiêu đề thông thường.
   - ❌ **Cấm Metric ảo:** Không sinh ra các thẻ thống kê kiểu `+12.4% so với tuần trước` hay biểu đồ đường uốn lượn khi không có backend telemetry hoặc dữ liệu thực tế tương ứng.
   - ❌ **Cấm Glassmorphism dày đặc:** Không lạm dụng `backdrop-blur-md` trên mọi thẻ card gây nặng GPU và suy giảm độ tương phản đọc chữ.

2. **Tuân thủ Triệt để Bản sắc Studio (nền trắng, mực cam):**
   - Mọi giao diện web phải tuân thủ nghiêm ngặt `panelforge-hub/docs/spec/DESIGN_RULES.md`:
     - Nền trang trắng, nội dung nằm thẳng trên nền; không khung thẻ, không đổ bóng.
     - Điểm nhấn duy nhất là mực cam, qua token `studio-accent*` và `Button variant='primary'`.
   - Mọi giao diện mobile phải tuân thủ `panelforge-mobile/lib/theme/app_theme.dart`.

3. **Chống Bố Cục Lười Biếng (No Lazy Centered Cards & Empty Voids):**
   - Tránh việc đặt 1 chiếc card đơn độc trơ trọi giữa một màn hình desktop rộng lớn với hàng nghìn pixel trống không mục đích.
   - Giao diện làm việc (Studio Workbench) của Writer, Artist, Letterer, Editor phải mang tính **Workspace**: Mật độ thông tin hợp lý (information density), các panel công cụ rõ ràng, thanh tác vụ gãy gọn, ưu tiên không gian cho Canvas và kịch bản.

4. **Chống Văn Phong AI Sáo Rỗng (No Copywriting Slop):**
   - Tuyệt đối cấm sử dụng các từ ngữ rập khuôn AI trong placeholder, thông báo, modal và nút bấm:
     - ❌ *Cấm:* "Delve", "Tapestry", "Revolutionize", "Seamless experience", "Elevate your workflow", "Unlock the power of...", "Trải nghiệm đỉnh cao", "Khai phá tiềm năng vô tận".
     - ✅ *Chuẩn:* Dùng ngôn từ chuẩn xác, thực tế của studio xuất bản: "Lưu bản thảo", "Gửi duyệt phân cảnh", "Khóa kịch bản tập 3", "Kiểm tra tính nhất quán nhân vật", "Xuất file in".

5. **Kích hoạt Bộ Kỹ Năng Anti-Slop Khi Làm Giao Diện:**
   - Khi xây dựng giao diện mới hoặc refactor UI, Agent tự động nạp và kiểm tra chéo với các kỹ năng trong `.agents/skills/`:
     - `@skill:antislop`: Bộ lọc mục đích cốt lõi (Purpose Test) - Mọi yếu tố hiển thị phải có mục đích rõ ràng.
     - `@skill:antislop-ui`: Kiểm tra tỷ lệ tương phản, nhịp điệu typography, loại bỏ card rác.
     - `@skill:antislop-code`: Dọn comment thừa (comment lặp tên hàm, kể bước, TODO mơ hồ, banner). Skill này không sửa logic.
     - `@skill:antislop-copywriting`: Đảm bảo từ ngữ tự nhiên, giàu tính ngữ cảnh biên kịch/họa sĩ.
     - `@skill:antislop-layoutmobile`: Đảm bảo touch targets ≥ 44x44px, không tràn ngang và thích ứng tự nhiên trên màn hình nhỏ.
   - Các skill trên là bản chung. Luật nào mâu thuẫn với bản sắc PanelForge thì theo bảng ghi đè `docs/spec/DESIGN_RULES.md` §10 (chốt 2026-12-08).

---

## 8. QUY CHUẨN BẤT BIẾN ĐỊNH NGHĨA HỆ THỐNG & COMPONENT DÙNG CHUNG (SYSTEM IMMUTABILITY INVARIANT)

> 🚨 **QUY TẮC CỐT LÕI:** Chi tiết đầy đủ tại `panelforge-hub/docs/standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md`.  
> Mọi AI Agent khi thực thi công việc trên bất kỳ repository nào (`PanelForge_FA26SE251`, `panelforge-fe`, `panelforge-mobile`) **BẮT BUỘC** tuân thủ 4 điều khoản bất biến:

1. **Bất biến Định nghĩa Hệ thống:**
   - Tuyệt đối KHÔNG tự chế vai trò mới ngoài 6 core roles (`PRODUCER`, `WRITER`, `ARTIST`, `LETTERER`, `EDITOR`, `PUBLISHER`) + `ADMIN` / `READER`.
   - Tuyệt đối KHÔNG thay đổi các máy trạng thái (State Machines), điều kiện cổng duyệt (Approval Gates) và hợp đồng DTO dùng chung.
2. **Bất biến UI Primitives & Component Dùng chung:**
   - Mọi view, modal, form trong Frontend BẮT BUỘC tái sử dụng các primitive chuẩn tại `src/shared/ui/` (`Surface.tsx` [PageHeader, SectionHeader, Card, CardHeader, CardBody], `SidebarItem`, `Button`, `Badge`, `Tone`).
   - Tuyệt đối KHÔNG tự code thẻ `div` với style riêng rẽ thay thế component có sẵn.
   - Khi cần mở rộng component dùng chung: BẮT BUỘC tuân thủ nguyên tắc Open-Closed (OCP) bằng cách thêm optional props kèm default value; KHÔNG được tạo breaking changes cho consumers cũ.
3. **Bảo toàn Giao diện Theme & Biến Scoped (No Style Trampling):**
   - Theme Sidebar (`paper`, `ink`, `ocean`, `plum`) được điều khiển qua scoped CSS tokens `--sb-*` và các class `pf-sb-*`.
   - Tuyệt đối KHÔNG đặt các class cố định (`bg-white`, `border-[#E7E5E4]`, `!important`) đè lên `.pf-sidebar` và các thẻ con bên trong.
   - Khi merge code, bảo đảm giữ nguyên bộ chuyển theme `SIDEBAR_THEMES`, `onChangeTheme` và menu người dùng dạng popover.
4. **Quy trình 5 Bước Trước khi Commit:**
   - Tra cứu SSOT $\rightarrow$ Quét component sẵn có $\rightarrow$ Mở rộng không phá vỡ $\rightarrow$ Chạy Targeted Tests (`run_module_tests.ps1`) & i18n check (`npm run i18n:check`) $\rightarrow$ Build Verification & Commit cục bộ.


