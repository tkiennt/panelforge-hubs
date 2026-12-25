# Rà lớp phản hồi giao diện (modal · alert · banner · toast)

> **Đã lưu trữ 2026-12-25.** Đã làm xong, giữ để tra cứu.

> Ngày: 2026-12-22 · Repo: `panelforge-fe` · Nhánh: `feature/feedback-ui` (worktree `panelforge-fe/.worktrees/feedback-ui-fe`, tách từ `trungkien` @ `bd2edd8f`)
> Trạng thái: **Kiên duyệt toàn bộ 2026-12-22; đã sửa xong trên `feature/feedback-ui`** (kết quả ở §6). Chưa merge vào `trungkien`.
> Nguồn: bài về modal trên dev.to (Prateeksha), bài về alert UI của Eleken, guide `persistent-toast-notifications` + `dialog` của Chrome Modern Web Guidance (bản offline `panelforge-fe/.claude/skills/modern-web-guidance/`), `DESIGN_RULES.md` §4.1–4.5.

## 1. Quy tắc chọn loại phản hồi

Mức gián đoạn tăng dần: **không gì < inline < toast < banner < modal**. Chọn mức thấp nhất đủ để người dùng không bỏ sót.

| Tình huống | Dùng | Không dùng |
|---|---|---|
| Kết quả đã thấy ngay trên màn (lưu ô, kéo thả, đổi tab, mở mục) | **Không gì** | Toast "Đã chọn…", "Đã vào…" |
| Lỗi/cảnh báo gắn với một trường hay một khối | **Alert inline / lỗi trường**, đặt sát chỗ đó | Toast |
| Tải dữ liệu thất bại | **Alert inline** tại vùng dữ liệu, có nút **Thử lại** | Toast bật lúc mở trang |
| Tình trạng kéo dài cả trang/khối (chỉ đọc, bản nguồn đã đổi, cấu hình thiếu) | **Banner** = `Alert` đặt đầu vùng, không tự ẩn | Modal, toast |
| Xác nhận một hành động vừa làm mà kết quả nằm chỗ khác (gửi duyệt, mời thành viên, xuất file) | **Toast tự ẩn** (success/info/neutral, 5 s, dừng khi rê chuột/focus) | Modal "Thành công" |
| Lỗi của hành động nền, không gắn khối nào | **Toast bền** (danger: không tự ẩn, có nút đóng; có **Thử lại** khi làm lại được) | Toast tự ẩn |
| Hành động phá huỷ, không hoàn tác, ảnh hưởng người khác | **ConfirmDialog** (`danger` / `type-to-confirm`) | `Modal` tự dựng nút xác nhận, `window.confirm` |
| Tác vụ ngắn, độc lập, phải xong trước khi tiếp (form tạo, chọn, đăng nhập) | **Modal** | Trang riêng |
| Tác vụ dài, cần tham chiếu trang phía sau (lịch sử, chi tiết, bình luận) | **Drawer** hoặc trang riêng | Modal |

**Nội dung.** Nói chuyện gì xảy ra, vì sao (nếu biết), việc cần làm. Tiêu đề ≤ 6 từ, câu thân ≤ 2 câu. Nút là động từ cụ thể ("Xoá chương", "Thử lại", "Gửi duyệt"), không "OK", "Đồng ý", "Xác nhận". Không câu chung chung kiểu "Đã có lỗi xảy ra" khi biết lý do. Không chữ viết cứng; mọi chuỗi có vi + en.

**Màu/icon theo mức độ** (luôn kèm chữ, màu không là tín hiệu duy nhất): `success` emerald + `CheckCircle2`; `info` blue + `Info`; `warning` amber + `AlertTriangle`; `danger` rose + `AlertCircle`; `neutral` stone + `Info`. Tone phải truyền rõ, không đoán từ chữ.

**Hình thức.** Phẳng: không bóng, không kính mờ, không vạch dày trái. Viền 1px theo tone, nền tint nhạt, bo `--studio-radius-md`. Font Inter (kể cả tiêu đề modal), chữ ≥ `text-xs`.

**Đóng, Esc, focus.**
- Modal/Drawer: `<dialog>` + `showModal()` qua primitive; Esc và nút X đóng; bấm nền đóng trừ form đang dở (`dismissible={false}`). Focus vào điều khiển chính, ConfirmDialog focus nút Huỷ; đóng thì trả focus về nút mở.
- Toast: không bao giờ lấy focus; nút đóng luôn có; đang focus trong toast thì không tự ẩn.
- Alert: chỉ có nút X khi tình trạng không còn quan trọng; lỗi chưa xử lý thì không cho đóng.

**Trợ năng (aria-live).** Toast nằm trong một vùng `role="region"` có tên, popover `manual` ở top layer. Toast danger `role="alert"`, còn lại `role="status"`. Alert danger/warning hiện sau khi trang đã tải: `role="alert"`; alert có sẵn lúc tải trang: không live role. Không lồng `role="alert"` hai lần.

**Không chồng, không tự bật.**
- Tối đa một modal + một ConfirmDialog trên nó; không mở drawer trên modal.
- Tối đa 3 toast; trùng nội dung trong 2,5 s thì bỏ.
- Không toast/modal tự bật khi mở trang (trừ phản hồi cho chuyển hướng do hệ thống gây ra). Không hiện cùng một lỗi ở cả toast lẫn alert.

## 2. Kiểm kê tổng quát

| Loại | Primitive | Số nơi dùng | Ghi chú |
|---|---|---|---|
| Modal | `shared/ui/Modal.tsx` (`<dialog>` + `showModal`) | 78 file | 11 chỗ tự dựng hộp xác nhận bằng `Modal` |
| Xác nhận | `ConfirmDialog`, `useConfirm()` (`ConfirmContext`), `TypeToConfirmModal` | 8 file trực tiếp, 17 file / ~34 lần `confirm()` | `window.confirm` chỉ còn là fallback khi thiếu provider |
| Drawer | `shared/ui/Drawer.tsx` (div `fixed inset-0`, không phải `<dialog>`) | 12 file | Không ở top layer, khoá cuộn CSS `html:has(dialog:modal)` không áp |
| Alert | `shared/ui/Alert.tsx` (+ `LucianInlineAlert`) | ~105 file / ~234 chỗ | ~120 khối callout tự dựng bằng `bg-*-50 border` ngoài primitive |
| Toast | `ToastContext` + `ToastStack` (popover manual) | `useToast` 30 file / ~183 lần; `onShowToast` truyền prop 37 file / ~155 lần | Phần lớn `onShowToast` không truyền tone, `inferType` đoán từ chữ, không khớp thì ra **xanh "thành công"** |
| Toast admin | `useAdminToast` + `ToastPortal` | 14 file / ~60 lần | Hệ thứ hai, portal vào `body`, **bị che dưới modal** |
| Overlay tự dựng | — | 6 chỗ | Xem P-9…P-12 |

## 3. Primitive (sửa trước, giữ API cũ)

| ID | File | Vấn đề | Đề xuất |
|---|---|---|---|
| P-1 | `shared/ui/Modal.tsx` | `shadow-[--studio-shadow-3]`, `backdrop-blur-xs`, tiêu đề `font-serif`; thêm `role="dialog"` + `aria-modal` dư (native đã có) | **Giữ (sửa):** bỏ bóng, bỏ blur nền, tiêu đề Inter `font-semibold`; bỏ role/aria-modal dư |
| P-2 | `shared/ui/ConfirmDialog.tsx` + `lucian-269.css` | Nút nguy hiểm ghi cứng `bg-red-600`; ô nhập có bóng | **Giữ (sửa):** dùng `Button variant="danger"` (rose token), bỏ bóng ô nhập |
| P-3 | `shared/ui/Drawer.tsx` | Div `fixed inset-0` tự dựng, không top layer, không inert trang, có bóng | **Giữ (sửa):** chuyển sang `<dialog>` + `showModal()` như Modal (giữ props, testid), bỏ bóng |
| P-4 | `shared/ui/Alert.tsx` + `lucian-072.css` | Bo 14px, vạch trái 3.5px, vòng `inset` giả viền | **Giữ (sửa):** phẳng: viền 1px tone 25%, nền tint 6%, bo `radius-md`, bỏ vạch trái |
| P-5 | `shared/ui/Toast.tsx` + `lucian-070.css` | Bóng nhiều lớp, `backdrop-blur-md`, `rounded-2xl`, viền trái 5px, chip icon có bóng; `role="status"` đi cùng `aria-live="assertive"` (mâu thuẫn) | **Giữ (sửa):** phẳng như Alert (viền 1px, icon trơn màu tone); danger `role="alert"`, còn lại `role="status"` |
| P-6 | `shared/context/ToastContext.tsx` `inferType` | Không khớp từ khoá thì mặc định **success** (xanh) | **Giữ (sửa):** mặc định **neutral**; tone rõ ở các lỗi thì sửa theo S-* |
| P-7 | `ToastPortal` + `useAdminToast` (14 file admin) | Hệ toast thứ hai, nằm dưới modal | **Đổi sang `useToast`:** `useAdminToast` gọi `useToast` bên trong (giữ chữ ký `show(msg, type)`), xoá `<ToastPortal>` ở 14 file và xoá `ToastPortal` |
| P-8 | `LucianInlineAlert`, `TypeToConfirmModal` | Vỏ mỏng, mỗi cái 1 nơi dùng | **Giữ** (đổi theo P-2/P-4 tự động) |

## 4. Theo màn hình

Vai trò: A = Admin, Ar = Artist, E = Editor, L = Letterer, P = Producer, Pu = Publisher, R = Reader, G = Guest, W = Writer, * = dùng chung.

### 4.1. Bỏ (phản hồi thừa)

| ID | File:dòng | Vai | Hiện tại | Lý do |
|---|---|---|---|---|
| B-1 | `App.tsx:789,814,823,831` | * | Toast tiếng Anh viết cứng "Member Provisioned", "Serialization Created", "Entered Studio Workspace", "Returned to Workspaces" | Kết quả đã thấy (chuyển trang); chuỗi không i18n |
| B-2 | `app/GlobalModals.tsx:73` | * | Toast "Entity Selected" | Kết quả đã thấy |
| B-3 | `app/routes.tsx:684` | * | Toast "Series Bible" khi mở mục Bible | Kết quả đã thấy |
| B-4 | `App.tsx:917,949` | G | Toast đăng nhập thành công rồi chuyển trang | Chuyển trang đã là phản hồi |
| B-5 | `shared/views/StudioOverviewView.tsx:399` | P | Toast lỗi tải **cùng lúc** `loadError` alert | Trùng; giữ alert |

### 4.2. Đổi toast lỗi tải → Alert inline có Thử lại

| ID | File:dòng | Vai |
|---|---|---|
| S-1 | `roles/publisher/views/PublisherSeriesCatalogView.tsx:70` (toast trong `useEffect` khi lỗi) | Pu |
| S-2 | `roles/publisher/views/PublisherSeriesDetailView.tsx:165,185` | Pu |
| S-3 | `roles/publisher/views/PublisherDeskView.tsx:167` | Pu |
| S-4 | `roles/letterer/views/LettererChapterSelectionView.tsx:72` | L |
| S-5 | `roles/artist/views/ArtistChapterSelectionView.tsx:92` | Ar |
| S-6 | `shared/features/chapter-reader/ChapterReaderView.tsx:119` | * |
| S-7 | `shared/features/language-edition/ChapterLanguageEditions.tsx:83,116` | E/L |
| S-8 | `roles/producer/modals/SeriesMembersModal.tsx:216` | P |
| S-9 | `shared/views/StudioOverviewView.tsx:672` (nhật ký) | P |
| S-10 | `roles/admin/views/AdminAuditLogView.tsx:128` | A |
| S-11 | `roles/admin/views/modules/ai-config/AiUsageReportsPanel.tsx:89` | A |

Giữ: `LettererDeskView.tsx:249` (toast cảnh báo khi hệ thống chuyển hướng vì chương không có việc: người dùng cần biết vì sao bị đưa đi).

### 4.3. Đổi hộp xác nhận tự dựng bằng `Modal` → `ConfirmDialog`

Giữ ô lý do (nếu có) qua `children`. Focus nút Huỷ, nút nguy hiểm màu rose, nhãn động từ cụ thể.

| ID | File:dòng | Vai | Mục đích |
|---|---|---|---|
| C-1 | `roles/admin/views/modules/StorageReconcileCard.tsx:255,278` | A | Áp dụng đối soát; xoá tệp mồ côi |
| C-2 | `roles/admin/views/modules/ai-config/AiProvidersPanel.tsx:671` | A | Xoá nhà cung cấp |
| C-3 | `roles/admin/views/modules/details/EmailVerificationCard.tsx:99` | A | Xác thực email (có lý do) |
| C-4 | `roles/editor/views/review-shared/CanvasChangedConfirmModal.tsx` | E | Trang đã đổi, chấp nhận hay trả về |
| C-5 | `roles/reader/views/ReaderPricingView.tsx:595` | R | Xác nhận mua gói |
| C-6 | `shared/features/series-collaboration/CollaborationInboxPanel.tsx:220,261` | W/P | Nhận / từ chối hợp tác |
| C-7 | `shared/features/language-edition/ChapterLanguageEditions.tsx:541` | E | Mở lại bản dịch |
| C-8 | `shared/features/script-review/ScriptCommentCard.tsx:345` | W/E | Mở lại góp ý |
| C-9 | `shared/features/language-edition/AssignTranslationButton.tsx:140` | E/P | Mở nhiều bản dịch |

### 4.4. Đổi callout tự dựng → `Alert`

~120 khối `rounded + bg-{rose,amber,emerald,blue,sky,red}-50 + border` ngoài primitive. Đổi theo lô từng thư mục, mỗi khối sang `Alert tone=…` (giữ testid). Các cụm nặng:

| ID | File | Vai | Ghi chú |
|---|---|---|---|
| A-1 | `roles/editor/views/production/PageReviewPanel.tsx:518–592` | E | 5 hộp lỗi tải xếp chồng → **gộp 1 Alert** liệt kê phần lỗi + Thử lại |
| A-2 | `shared/modals/StartProductionModal.tsx:436–693` | P | 7 hộp (6 `role=alert`) → Alert; lỗi chặn đứng đầu, cảnh báo sau |
| A-3 | `roles/guest/views/LoginPage.tsx:436,446`, `RegisterPage.tsx:352,362` | G | Alert |
| A-4 | `roles/editor/views/ReviewView.tsx:1204–1332`, `ChapterReviewView.tsx:2518,2639,3008` | E | Alert |
| A-5 | `shared/features/ai-agents/AiAssistPanel.tsx:1001–1547` | * | Alert (giữ xác nhận inline 1167 vì nằm đúng ngữ cảnh) |
| A-6 | `shared/features/language-edition/TranslationDeskView.tsx`, `ChapterLanguageEditions.tsx:440,450` | E/L | Alert |
| A-7 | Producer/Admin/Bible/Story/Collaboration còn lại theo danh sách kiểm kê | * | Alert |
| A-8 | `shared/modals/ChapterReviewsModal.tsx:156` | E | Trạng thái trống tô đỏ như lỗi → **`EmptyState`** |

**Để sau (phiên khác đang sửa):** callout trong `roles/writer/**` (`ScreenplayBody`, `ScriptConsistencyDrawer`, `ScriptVersionsDrawer`) và modal tạo series của Writer (`CreatePersonalSeriesModal`), vì phiên Writer polish/unslop/Series trống đang sửa. Chỉ đổi qua primitive (P-1, P-4), không sửa file.

### 4.5. Modal/overlay khác

| ID | File:dòng | Vai | Vấn đề | Đề xuất |
|---|---|---|---|---|
| M-1 | `roles/editor/views/ChapterReviewView.tsx:3342` lịch sử bản nộp | E | Modal chỉ để đọc, cần đối chiếu trang | **Đổi sang Drawer** |
| M-2 | `shared/modals/ReviewHandoffModal.tsx` | E | Ghi đè nền tối cứng | **Giữ (sửa):** bỏ theme tối riêng |
| M-3 | `shared/modals/ElementConflictModal.tsx` | * | Nút hành động nằm trong thân, footer chỉ "Đóng" | **Giữ (sửa):** đưa hành động xuống footer |
| M-4 | `shared/features/collaboration/ArtworkPanel.tsx:319` | * | Lightbox tự dựng `fixed`, không focus trap | **Đổi sang `ImageViewerLightbox`** (đã có, dùng ở Bible) |
| M-5 | `shared/features/chapter-reader/ChapterReadingMode.tsx:120` | * | Toàn màn hình tự dựng `role=dialog`, không trap | **Đổi sang `Modal size="full"`** |
| M-6 | `shared/features/ai-agents/AiAssistPanel.tsx:848` | * | Panel phải tự dựng, `shadow-2xl` | **Giữ (sửa):** bỏ bóng; panel không chặn trang (MWG Rule 2) nên không đổi sang Drawer |
| M-7 | `shared/features/task-board/AssignBar.tsx:48` | P | Dock `popover=manual`, `shadow-lg` | **Giữ (sửa):** bỏ bóng |
| M-8 | `roles/writer/.../ScreenplayFlowEditor.tsx:1232`, `BibleRefFloatingMenu.tsx` | W | Popover tự dựng, có bóng | **Để sau** (phiên Writer) |
| M-9 | `app/AppShell.tsx:1268` lớp bắt click `fixed inset-0` cho menu người dùng | * | Overlay tự dựng | **Để sau** (phiên sidebar); hướng: popover `auto` |
| M-10 | `RenumberChapterModal`, `InviteResultModal` | P | Có trạng thái kết quả trong modal | **Giữ:** có danh sách lỗi/liên kết cần đọc ngay trong ngữ cảnh |

### 4.6. Tone toast

| ID | Phạm vi | Đề xuất |
|---|---|---|
| T-1 | ~75 khối `catch` chỉ gọi `onShowToast(title, desc)` không tone | Trong các file đã sửa ở trên: truyền `{ tone: 'danger' }` rõ. Phần còn lại nhờ P-6 không còn hiện xanh sai. |

## 5. Ngoài phạm vi, ghi nhận

- `ui:check` trên `trungkien` đang báo 2 vi phạm cứng không thuộc phiên này: `EmailTemplatesCard.tsx:231` (`text-[11px]`), `SubmittedScriptPane.tsx:345` (`div onClick`).
- Phần badge và bộ quy tắc chung (toast/modal/alert/badge/copywriting) làm ở bước sau, cùng nhánh.

## 6. Kết quả (2026-12-22)

Commit trên `feature/feedback-ui` (chưa push, chưa merge):

| Commit | Nội dung |
|---|---|
| `f3982914` | P-1..P-7: Modal, Drawer (`<dialog>` gốc), Alert, Toast phẳng; bỏ `ToastPortal` và `lucian-070.css`; admin dùng toast chung |
| `cf577902` | Lỗi API không có mã: đổi theo HTTP status sang câu tiếng Việt/Anh; thêm `NETWORK_UNREACHABLE`. Khoảng 190 chỗ hiện `err.message` hết lộ "Request failed with status code 409" |
| `e6bf801c` | Giá trị `ToastContext` ổn định giữa các lần render (trước đó mỗi toast làm effect phụ thuộc gọi lại API) |
| `5bf38d59` | Áp §4: B, S, C, A, M, T theo màn hình |
| `3bf29b63` | Toast lỗi màn duyệt chương nêu rõ thao tác thất bại thay vì "Lỗi" |

Kiểm tra: `typecheck` sạch; `i18n:check` không có chuỗi mới vi phạm; `ui:check` chỉ còn 2 vi phạm có sẵn trên `trungkien` (`EmailTemplatesCard.tsx:231` `text-[11px]`, `SubmittedScriptPane.tsx:345` `div onClick`); vitest chạy riêng file test cạnh từng file đã sửa đều xanh.

Giữ nguyên, có lý do:

- **C-5, C-6, C-8** (ReaderPricingView, CollaborationInboxPanel, ScriptCommentCard): giữ lỗi trong hộp và cho thử lại; `ConfirmDialog` chỉ nhận một lần bấm mỗi lần mở. Giữ `Modal`.
- **C-9** AssignTranslationButton: form nhiều trường, không phải xác nhận.
- **CanvasChangedConfirmModal**: 3 hành động, giữ `Modal`; danh sách đổi thành `Alert` cảnh báo.
- **M-4** ArtworkPanel: khung phóng to vẽ vùng yêu cầu sửa lên ảnh, `ImageViewerLightbox` không có chỗ cho lớp này. Thêm bẫy focus, bỏ blur và bóng.
- **M-5** ChapterReadingMode: bố cục đọc tối toàn màn hình, `Modal` sẽ chèn nền giấy và header. Thêm bẫy focus.
- Form đổi màu nền (yêu cầu sửa trong ChapterReviewView ~2518, TaskGridWorkCards ~1008, ReopenStageTaskForm ~124): là form, không phải thông báo; bọc `role=alert` sai.
- WorkspaceAuditModal (S-9): modal không có chỗ hiện lỗi inline, nên khi modal đang mở vẫn báo bằng toast danger.

Ngoài nhánh này: `SeriesMembersModal.test.tsx` hỏng 9/10 test ngay trên `trungkien` (mock thiếu `getSeriesCandidates`).

