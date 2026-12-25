# 36 · CHỮ TRÊN GIAO DIỆN: ĐÚNG VIỆC, RÕ HÀNH ĐỘNG, MỘT GIỌNG (`MIC`)

> **Chuẩn:** `docs/spec/DESIGN_RULES.md` §9 (kể cả §9.10) · skill `ux-microcopy` · `panelforge-fe/scripts/check-copy.mjs`, `copy-labels.json`.
> **Nối tiếp:** [21](archive/21_UI_COPY_SKILL_REFACTOR_PLAN.md) (`UXC`), [25](archive/25_UI_COPY_ANTISLOP_FLOW_PLAN.md) (`UCA`) và hai đợt cắt chữ thừa (`d5f6c3b8`, `0e9fdb78`). Không làm lại phần đã xong ở đó.
> **Lập ngày:** 2026-12-24 · **Đo trên:** `panelforge-fe` `trungkien` `0e9fdb78`, 17.752 khoá mỗi ngôn ngữ. **Sau MIC-01** (HEAD `07997172`): 11.721 khoá.
> **Trạng thái:** MIC-01 (`7ddace5b`) và MIC-02 (`5933235a`) đã xong. MIC-10 đợt một nằm trong `5933235a`, đợt hai ở `a92de117`. MIC-05 xong phần tên vai (`de3004d8`) và Series (`ad20fcdb`). Tất cả đã push lên `trungkien`. Các đợt còn lại chờ Kiên duyệt; chưa tạo task Backlog.

---

## 1. Tóm tắt

Hai đợt trước đã xử lý chữ đệm, chữ sáo và số chữ mỗi màn. Phần còn lại là chữ sai việc:

1. **Màn duyệt của Editor còn hiện chữ của máy:** `Open`, `Resolved`, `Verified`, `Pencil`, `Ink`, "Lưới V3". `copy:check` không thấy trạng thái in từ biến. Đợt gộp giao diện `07997172` đã sửa phần `Approved` và "EDITOR".
2. **Một việc có nhiều tên.** Ngay trên Tổng quan series của Writer, cùng Chương 1 có nút "Làm tiếp" ở khối trên và "Viết kịch bản" ở bảng dưới.
3. **Hộp xác nhận chưa nói đúng hậu quả.** "Khoá Canon" không báo là không mở lại được. Câu xoá series nói xoá toàn bộ dữ liệu, trong khi backend chỉ xoá mềm.
4. **Tên vai và thuật ngữ lệch giữa các màn.** Letterer có 7 cách ghi tiếng Việt.
5. **6.141 khoá không nơi nào gọi.** Đã xoá ở MIC-01. Cảnh báo "/" của `copy:check` (sau khi trừ allowlist) giảm từ 155 xuống 76 ở bản vi.

Đề xuất 9 đợt nhỏ (§5). MIC-01, 02, 03 đã xong; tiếp theo là MIC-04, 06, 07, 08.

## 2. Hai bài tham khảo

| Bài | Đọc được? | Dùng vào đâu |
|---|---|---|
| [S] [How to Write Microcopy in UI](https://supercharge.design/blog/how-to-write-microcopy-in-ui), Andrija Prelec, supercharge.design | Trọn bài | Nguyên tắc S1–S9 dưới đây |
| [U] [Microcopy: an essential guide…](https://uxdesign.cc/microcopy-an-essential-guide-to-becoming-a-more-literate-designer-2472d02b4eb8), uxdesign.cc | **Không.** Trang trả HTTP 403 | Chưa dùng gì từ bài này |
| [D] [UX writing: microcopy for components…](https://www.designsystemscollective.com/ux-writing-microcopy-for-components-that-guide-and-engage-users-c1e714019b6e), designsystemscollective.com, Kiên gửi thêm | **Không.** Trang trả HTTP 403 | Chưa dùng gì từ bài này |

Vì vậy mọi nguyên tắc lấy từ bài viết trong plan này đều thuộc bài [S]. Phần còn lại dựa trên luật PanelForge và chữ đo được trong code. Kiên dán nội dung [U] và [D] thì bổ sung vào §3 và xem lại §6.

Nguyên tắc rút từ [S], diễn đạt lại:

| # | Nguyên tắc |
|---|---|
| S1 | Ngắn và rõ, dùng từ đơn giản |
| S2 | Ưu tiên câu chủ động: nói ai làm gì |
| S3 | Cho đủ ngữ cảnh: người dùng biết mình sắp làm gì và kết quả ra sao |
| S4 | Nói theo hướng làm được, thay cho chỉ báo cấm |
| S5 | Cùng một hành động thì cùng một chữ ở nút và menu |
| S6 | Có thể hài hước nếu hợp người đọc và ngữ cảnh |
| S7 | Thử chữ với người dùng rồi sửa theo phản hồi |
| S8 | Giữ một giọng văn đã định của sản phẩm |
| S9 | Thông báo lỗi nói chuyện gì xảy ra và cách xử lý |

## 3. Đối chiếu với luật đang có

| Nguyên tắc | Luật PanelForge | Tình trạng | Bằng chứng |
|---|---|---|---|
| S1 Ngắn, rõ | §9.1–9.4, §9.7, §9.10; skill §1, §9 | **Đã có**, phần lớn đã làm | Luật cứng 0 vi phạm. Còn 72 tiêu đề dài, 13 nút dài ở bản vi, nhiều cái là tooltip hoặc mô tả bị nhận nhầm theo tên khoá |
| S2 Câu chủ động | Chưa có luật riêng | **Còn thiếu** | "đã được cập nhật bởi một người dùng khác" (`common.modals.elementConflict.updatedByOther`) |
| S3 Ngữ cảnh, kết quả | Skill §4, §7 | **Có, chưa làm theo** | 39 chuỗi mở đầu "Xác nhận …", 6 câu "Bạn có chắc", nút "Mở", "Làm tiếp", "Chi tiết" đứng một mình |
| S4 Hướng làm được | Skill §7: chặn thì nêu lý do và ai làm được | **Có, chưa làm theo** | `errors.FORBIDDEN` chỉ nói không có quyền |
| S5 Một hành động một chữ | §9.8, sổ nhãn skill §12 | **Có, chưa làm theo** | §4.2. `labelAlias` chỉ còn báo 4 chỗ vì sổ chưa liệt kê hết biến thể |
| S6 Hài hước | Skill §9: gọn, không tung hô | **Mâu thuẫn, giữ luật PanelForge** | Đây là công cụ làm việc |
| S7 Thử với người dùng | Chưa có | **Còn thiếu** | Đề xuất phép thử 5 giây ở MIC-09 |
| S8 Một giọng văn | Skill §9 | **Có, chưa làm theo** | Tên vai và thuật ngữ lệch (§4.4) |
| S9 Lỗi có cách xử lý | Skill §7, luật `vagueError` | **Có, chưa làm theo** | 297 trong 361 chuỗi `errors` đang dùng mở đầu bằng "Không…", "Lỗi…", "Chưa…" hoặc báo "thất bại". Nhiều câu dừng ở đó |
| Ví dụ lỗi trong [S] có câu mở đầu chung chung và từ "please" | `vagueError`, `filler` chặn | **Mâu thuẫn, giữ luật PanelForge** | Lấy ý "có bước tiếp theo", không lấy cách viết |

Luật PanelForge tự mâu thuẫn ở ba chỗ, cần dọn cùng MIC-05:
- Skill §5 lấy ví dụ chuẩn là "Tiền sản xuất"; sổ nhãn (skill §12, `copy-labels.json`) ghi "Tiền kỳ".
- Plan 08 §6 ghi "Phê duyệt" và "Đã khoá chuẩn (Canon)"; sổ nhãn ghi "Duyệt" và "Đã khoá Canon".
- `common.actions.confirm`: sổ nhãn ghi "Xác nhận / Confirm", `common.json` là "Tiếp tục / Continue".

## 4. Vấn đề theo mức ưu tiên

Cột "Hiện tại" lấy tự động từ `src/locales` ngày 2026-12-24. Câu đề xuất là bản nháp để Kiên duyệt giọng.

### 4.1. Cao: màn duyệt của Editor hiện chữ của máy

Thấy khi mở màn thật bằng tài khoản Editor. Chữ in thẳng từ dữ liệu:

| Vị trí | Đang hiện | Đề xuất vi · en |
|---|---|---|
| `src/roles/editor/views/ChapterReviewView.tsx:1439` nhãn trong danh sách công đoạn | 3. Pencil · … · Đã duyệt | 3. Phác thảo · … · Đã duyệt |
| `ChapterReviewView.tsx:2762` bộ lọc yêu cầu sửa | Open, Resolved, Verified | Đang mở, Đã xử lý, Đã xác minh (đã làm, dùng `common.status.*` cho khớp badge cùng màn) |
| `ChapterReviewView.tsx:2219` tooltip `{cr.status}` | như trên | như trên |
| `ChapterReviewView.tsx:1572` vai | Vai trò: Biên tập | Bỏ phần vai: người dùng biết vai của mình |
| `src/roles/artist/views/ArtistDeskView.tsx:4618` `{task.status}` | tên trạng thái thô | qua `common.status.*` |
| `src/shared/features/provenance/ChapterProvenanceModal.tsx:1580` `{r.status}` | tên trạng thái thô | qua `common.status.*` |
| `src/roles/producer/modals/InviteResultModal.tsx:38`, `:136` | tên vai thô | tên vai theo câu hỏi Q1 |
| `workspace.taskBoard.columns.{pencil,ink,color,letter}` | Pencil, Ink, Color, Letter | Phác thảo, Đi nét, Lên màu, Đặt chữ · giữ nguyên en (plan 25 §6) |

Dòng ArtistDeskView, ChapterProvenanceModal và InviteResultModal tìm thấy khi đọc code, chưa xem trên màn.

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `review.chapterReview.returnWork` | Gửi yêu cầu sửa (Trả việc) · *Submit Change Request (Return)* | **Yêu cầu sửa** · *Request changes* | Sổ nhãn `requestChanges`; bỏ hai tên cho một việc |
| `review.chapterReview.form.title` | Trả việc · Trang {page} · *Return page {page}* | **Yêu cầu sửa trang {page}** · *Request changes on page {page}* | Cùng tên với nút gửi |
| `review.chapterReview.gate2GridTitle` | Duyệt Lưới V3 · Tr. {page} · *Grid V3 · Page {page}* | **Công đoạn trang {page}** · *Page {page} stages* | "Lưới V3" là tên nội bộ |
| `review.chapterReview.unfinishedBannerPrefix` | Chưa thể hoàn tất Review cho cả chương vì còn trang chưa xong: · *Cannot complete chapter Review because some pages are unfinished:* | **Chưa hoàn tất duyệt được. Trang còn dở:** · *Can’t finish the review yet. Unfinished pages:* | Nói việc bị chặn trước, danh sách sau |
| `review.chapterReview.approveBlockedTitle` | Còn trang chưa xong công đoạn, chưa thể hoàn tất duyệt trang. · *Some pages have unfinished stages; cannot complete page review yet.* | **Duyệt hết công đoạn của mọi trang trước.** · *Approve every stage on every page first.* | Nói cách mở khoá thay vì chỉ nói bị chặn |
| `review.chapterReview.checklist` | Checklist · *Checklist* | **Danh sách kiểm** · *Checklist* | Chữ Anh trong bản vi |

### 4.2. Cao: một việc nhiều tên

| Việc | Các nhãn đang dùng | Một nhãn |
|---|---|---|
| Writer mở kịch bản | "Viết tiếp" (`workspace.myTodos.action.continueScript`), "Làm tiếp" (`…action.continue`), "Viết" (`workspace.writerSeries.open`), "Viết kịch bản" (bảng Các chương) | Viết kịch bản |
| Letterer mở việc | "Làm tiếp", "Mở" (`workspace.letterer.todos.*`), "Mở bàn dịch" | Mở bàn chữ, Mở bàn dịch |
| Editor trả bài | "Gửi yêu cầu sửa (Trả việc)", "Trả việc", "Yêu cầu sửa" trên cùng một màn | Yêu cầu sửa |
| Publisher phát hành | "Xuất bản", "Phát hành", "Xuất bản / lên lịch" trong cùng một luồng | Phát hành |

Nguyên nhân của cặp "Viết tiếp" và "Làm tiếp": `src/shared/features/my-todos/MyTodoList.tsx:253` đã chọn riêng `continueScript` cho việc kịch bản, nhưng ba nơi khác trong cùng file (dòng 562, 621, 860) gọi thẳng `todoActionKey` nên vẫn ra "Làm tiếp". Gom về một hàm chọn nhãn rồi đổi chữ. Không đổi chữ ở `workspace.myTodos.action.continue`, vì nhiều vai dùng chung; việc vẽ và đặt chữ thì cần nhãn theo bàn ("Mở bàn vẽ", "Mở bàn chữ").

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `workspace.myTodos.action.continueScript` | Viết tiếp · *Continue writing* | **Viết kịch bản** · *Write script* | Sổ nhãn `writeScript`; cột Thao tác cùng màn đã ghi "Viết kịch bản" |
| `workspace.writerSeries.open` | Viết · *Write* | **Viết kịch bản** · *Write script* | Alias đang bị `--labels` báo |
| `workspace.letterer.todos.actionContinue` | Làm tiếp · *Continue* | **Mở bàn chữ** · *Open lettering* | Nêu nơi sẽ tới, cặp với "Mở bàn dịch" |
| `workspace.letterer.todos.actionOpen` | Mở · *Open* | **Mở bàn chữ** · *Open lettering* | "Mở" đứng một mình không nói mở gì |
| `publisher.desk.publishSchedule` | Xuất bản / lên lịch · *Publish / Schedule* | **Phát hành** · *Publish* | Hộp thoại đã có lựa chọn Phát hành ngay hay Hẹn giờ |
| `publisher.detail.publishSchedule` | Xuất bản / Lên lịch · *Publish / Schedule* | **Phát hành** · *Publish* | Như trên, đang lệch cả kiểu viết hoa |
| `publisher.scheduleModal.title` | Xuất bản & lên lịch phát hành · *Publish & schedule release* | **Phát hành chương** · *Publish chapter* | Một động từ cho cả luồng |
| `publisher.scheduleModal.confirmPublish` | Xác nhận xuất bản · *Confirm Publish* | **Phát hành ngay** · *Publish now* | Nút nói đúng kết quả |
| `publisher.scheduleModal.confirmSchedule` | Xác nhận lên lịch · *Confirm Schedule* | **Hẹn giờ phát hành** · *Schedule release* | Như trên |
| `publisher.scheduleModal.publishSuccessTitle` | Đã xuất bản · *Published* | **Đã phát hành** · *Published* | Khớp trạng thái chuẩn `published` |

### 4.3. Cao: hộp xác nhận và thao tác mất dữ liệu

- 6 câu còn "Bạn có chắc…".
- Nhiều nút xác nhận ghi "Xác nhận + việc" (39 chuỗi mở đầu như vậy, tính cả nhãn ô mật khẩu là hợp lệ). Bỏ "Xác nhận", giữ động từ.
- `StoryFacts.tsx:393` và `StoryActivity.tsx:150` gọi hộp xác nhận mà không truyền tiêu đề và nhãn nút, nên hiện "Thực hiện thao tác này?" và nút "Tiếp tục". Cần truyền câu hỏi cụ thể, nút "Xoá" ở chỗ đầu và "Khôi phục" ở chỗ sau.
- **Phải đọc backend trước khi chốt câu hậu quả.** Đã thấy hai chỗ chữ nói khác code (ghi trong cột Lý do).

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `workspace.overviewView.deleteSeriesDesc` | Thao tác này sẽ xoá Series và toàn bộ dữ liệu liên quan khỏi Workspace. · *This action will delete the Series and all related data from the Workspace.* | **Series biến mất với mọi thành viên. Trên giao diện không có cách khôi phục.** · *The series disappears for every member. There is no way to restore it in the app.* | Backend xoá mềm (`DeleteSeriesCommand.cs`), câu cũ nói xoá "toàn bộ dữ liệu" |
| `workspace.overviewView.deleteSeriesConfirm` | Xác nhận xoá Series · *Confirm delete Series* | **Xoá series** · *Delete series* | Bỏ "Xác nhận", giữ động từ thật |
| `workspace.overviewView.deleteMemberTitle` | Xoá thành viên khỏi Workspace? · *Remove member from workspace?* | **Xoá thành viên khỏi Studio?** · *Remove member from the Studio?* | Plan 08 §6: Workspace gọi là Studio |
| `workspace.overviewView.deleteMemberDesc` | Bạn có chắc chắn muốn xoá thành viên "{email}" khỏi Workspace? Quyền truy cập Studio sẽ bị thu hồi ngay lập tức và các công việc chưa nộp sẽ bị huỷ. · *Are you sure you want to remove "{email}" from this Workspace? Studio access will be revoked immediately and unsubmitted tasks will be cancelled.* | **{email} mất quyền vào Studio ngay.** · *{email} loses access to the Studio right away.* | Bỏ "Bạn có chắc". Vế "công việc chưa nộp sẽ bị huỷ" chưa thấy trong `RemoveWorkspaceMemberCommand.cs`, phải xác minh |
| `workspace.overviewView.deleteMemberConfirm` | Xác nhận xoá thành viên · *Confirm remove member* | **Xoá thành viên** · *Remove member* | Như trên |
| `workspace.producer.members.changeRoleConfirm` | Xác nhận · *Confirm* | **Đổi vai trò** · *Change role* | Nút nói đúng việc |
| `production.producer.seriesMembersModal.removeMemberDesc` | Bạn có chắc muốn xoá "{name}" khỏi bộ truyện "{seriesTitle}"? · *Are you sure you want to remove "{name}" from "{seriesTitle}"?* | **"{name}" không vào được "{seriesTitle}" nữa.** · *"{name}" can no longer open "{seriesTitle}".* | Bỏ "Bạn có chắc", nói hậu quả. Xác minh quyền còn lại ở cấp Studio |
| `bible.view.confirmLockCanonTitle` | Xác nhận & Khoá Canon phiên bản v{version}? · *Confirm & lock Canon for revision v{version}?* | **Khoá Canon v{version}?** · *Lock Canon v{version}?* | Một động từ, đúng sổ nhãn |
| `bible.view.confirmLockCanonDesc` | Editor xác nhận bản vẽ và cố định phiên bản này của "{name}" làm tham chiếu chuẩn (Canon). · *Editor confirms artwork and establishes this revision of "{name}" as the canonical reference (Canon).* | **"{name}" thành bản chuẩn của series. Khoá rồi không mở lại được.** · *"{name}" becomes the series reference. Locking can’t be undone.* | Glossary §3.3: khoá vĩnh viễn; câu cũ không nói |
| `bible.view.confirmSubmitConceptArtistTitle` | Nộp duyệt Concept Art · *Submit Concept Art* | **Nộp concept này?** · *Submit this concept?* | Tiêu đề là câu hỏi |
| `bible.view.confirmSubmitConceptArtistDesc` | Bạn có chắc chắn muốn nộp bản vẽ Concept Art cho "{name}" không? Editor sẽ duyệt và khoá Canon. · *Are you sure you want to submit Concept Art for "{name}"? The Editor reviews and locks canon.* | **Editor sẽ duyệt "{name}" rồi khoá Canon.** · *The Editor reviews "{name}", then locks Canon.* | Chỉ giữ vế có thông tin |
| `bible.view.confirmResubmitConceptArtistDesc` | Bạn có chắc chắn muốn nộp lại bản vẽ thay thế cho "{name}" không? Bản nộp mới này sẽ thay thế bản vẽ đang chờ duyệt. · *Are you sure you want to resubmit artwork for "{name}"? This new submission will replace the pending artwork.* | **Bản mới thay bản đang chờ duyệt của "{name}".** · *The new version replaces the one awaiting review for "{name}".* | Như trên |
| `admin.aiConfig.providers.deleteModalTitle` | Xoá API AI · *Delete AI API* | **Xoá API “{name}”?** · *Delete API “{name}”?* | Tiêu đề nêu đối tượng. Cần truyền `name` |
| `admin.aiConfig.providers.deleteModalConfirm` | Bạn có chắc muốn xoá API “{name}”? Thao tác này chỉ thực hiện được khi không còn Studio nào đang gắn API này. · *Are you sure you want to delete API "{name}"? This is only allowed when no Studios are using it.* | **Chỉ xoá được khi không Studio nào đang dùng API này.** · *You can delete it only when no Studio uses it.* | Bỏ "Bạn có chắc" |
| `artist.layoutToolbar.resplitConfirmDesc` | Thao tác này sẽ cắt lại bố cục khung và thay thế ảnh hiện có của các khung trên trang. Bạn có chắc muốn tiếp tục? · *This will re-split the panel layout and replace existing artwork in this page's panels. Do you want to continue?* | **Khung trên trang được cắt lại và ảnh hiện có bị thay.** · *The page’s panels are cut again and their current art is replaced.* | Bỏ câu hỏi lặp lại tiêu đề |
| `artist.canvaSidebar.confirmBtn` | Đồng ý · *Confirm* | **Khôi phục** · *Restore* | "Đồng ý" không nói việc |
| `review.reopenForm.confirmBtn` | Xác nhận mở lại · *Confirm reopen* | **Mở lại** · *Reopen* | Sổ nhãn `reopen` |
| `features.aiAgents.suggestionCard.confirmReject` | Xác nhận Reject · *Confirm Reject* | **Từ chối** · *Reject* | Chữ Anh lẫn trong nút vi |
| `payments.reject.submit` | Xác nhận từ chối · *Confirm rejection* | **Từ chối** · *Reject* | Bỏ "Xác nhận" |

### 4.4. Cao: tên vai và thuật ngữ

Số dưới đây chỉ đếm khoá đang dùng, không tính landing. Một chuỗi có thể chứa cả hai cách ghi.

| Khái niệm | Đang lẫn (số chuỗi vi) | Đề xuất | Đã có luật? |
|---|---|---|---|
| Producer | Producer 98 · Nhà sản xuất 6 · Chủ nhiệm 1 | Producer | Q1 ✅ `de3004d8` |
| Artist | Artist 56 · Hoạ sĩ 53 | Artist | Q1 ✅ `de3004d8` |
| Writer | Writer 61 · Biên kịch 25 | Writer | Q1 ✅ `de3004d8` |
| Editor | Editor 110 · Biên tập 31 | Editor | Q1 ✅ `de3004d8` |
| Letterer | "Letterer (Thoại & FX)", "Letterer (Thoại & SFX)", "Hoạ sĩ thoại & FX (Letterer)", "Chèn chữ", "Chèn chữ (Letterer)", "Người điền chữ", "Đặt chữ" | Letterer; công đoạn là "Đặt chữ" | Q1 ✅ `de3004d8` |
| Studio | Workspace 32 · Không gian làm việc | Studio | Có (plan 08 §6), chưa làm theo |
| Giai đoạn đầu | Tiền kỳ · Tiền sản xuất · Tiền SX | Tiền kỳ | Có (sổ nhãn), skill ghi ngược |
| Kịch bản đã khoá | đóng băng · niêm phong · khoá | Khoá | Có (sổ nhãn) |
| Phát hành | Phát hành 154 · Xuất bản 54 | Phát hành (giữ "file xuất bản" khi nói về xuất file) | Có (sổ nhãn) |
| Bản nháp | Bản nháp 52 · Bản thảo 28 | Bản nháp | Có (sổ nhãn) |
| Series | series 210 · bộ truyện 139 | Series trong studio, truyện cho người đọc | Q2 ✅ `ad20fcdb` |
| Panel | khung 418 · panel 128 | Khung | Plan 08 §6 dùng "khung tranh" |

Màn Sản xuất chương của Producer hiện "Tiền sản xuất"; màn Tổng quan cùng series hiện "Tiền kỳ". Một chữ tiếng Anh cũng đang có nhiều bản vi: *Verified* có 7, *Pending* có 7, *Rejected* có 7. Có trường hợp khác nghĩa thật nên phải xem từng màn, không thay hàng loạt.

### 4.5. Vừa: lỗi không có bước tiếp theo

- 297/361 chuỗi `errors` đang dùng thuộc dạng "Không thể tải…", "… thất bại". Không phải câu nào cũng sai: nếu bên cạnh có nút "Thử lại" thì câu ngắn là đủ. Phải xét ở nơi gọi.
- "Không thể …" có 371 chuỗi, "Không … được" có 289. Chọn "Không … được" vì ngắn hơn và giống lời nói.
- Có hai bộ câu cho cùng mã lỗi: `errors.ERR_CONFLICT` và `errors.CONFLICT`, `ERR_FORBIDDEN` và `FORBIDDEN`… Gộp giá trị.

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `errors.ERR_VALIDATION_FAILED` | Dữ liệu không hợp lệ. Kiểm tra các trường bắt buộc. · *Validation failed. Check required fields.* | **Chưa lưu được. Kiểm tra các ô được đánh dấu đỏ.** · *Couldn’t save. Check the fields marked in red.* | Không trách người dùng, chỉ chỗ sửa. Xác minh mọi form đều đánh dấu ô |
| `errors.FORBIDDEN` | Bạn không có quyền thực hiện thao tác này. · *You do not have permission to perform this action.* | **Vai của bạn chưa làm được việc này. Hỏi Producer để được cấp quyền.** · *Your role can’t do this yet. Ask the Producer for access.* | Nêu ai gỡ được |
| `errors.SCRIPT_FROZEN` | Kịch bản của chương đã đóng băng. · *This chapter's script is frozen.* | **Kịch bản đã khoá khi chương vào sản xuất, chỉ xem được.** · *The script was locked when production started. View only.* | Đúng trạng thái chuẩn, nêu lý do |
| `errors.CHAPTER_LOCKED` | Chương đã bị khoá hoặc đang chờ duyệt. · *Chapter is locked or pending review.* | **Chương đã khoá hoặc đang chờ duyệt. Producer mở lại được.** · *The chapter is locked or awaiting review. The Producer can reopen it.* | Nêu ai gỡ được. Xác minh trường hợp chờ duyệt |
| `errors.AI_QUOTA_EXCEEDED` | Đã vượt quá hạn mức sử dụng AI cho phép. · *AI usage quota exceeded.* | **Studio đã dùng hết lượt AI. Producer mua thêm trong Tài nguyên Studio.** · *The Studio is out of AI credits. The Producer can buy more in Studio resources.* | Có bước tiếp theo. Xác minh tên màn và quyền mua của Producer |
| `errors.WORKSPACE_NOT_FOUND` | Không gian làm việc không tồn tại. · *Workspace not found.* | **Không tìm thấy Studio. Quay lại danh sách Studio.** · *Studio not found. Go back to your Studios.* | Tên đúng và có đường ra |
| `errors.services.panel.forbidden` | Phần này thuộc việc của người khác / đang chờ duyệt · *This item belongs to another user or is pending review* | **Khung này đang chờ duyệt hoặc do người khác giữ.** · *This panel is awaiting review or assigned to someone else.* | Bỏ "/", nói đúng đối tượng |
| `common.modals.elementConflict.title` | Xung đột phiên bản phần tử · *Element version conflict* | **Có người vừa sửa chỗ này** · *Someone just edited this* | Lời người, không phải lời máy |
| `common.modals.elementConflict.description` | Phiên bản trên máy chủ hiện tại đã tăng lên (khác với phiên bản bạn đang giữ trên màn hình). Để tránh vô tình ghi đè hoặc làm mất dữ liệu của đồng đội, thao tác vừa rồi đã được chặn lại. · *The server version has incremented (different from the version on your screen). To prevent accidentally overwriting or losing a teammate's work, your last action was blocked.* | **Thay đổi của bạn chưa được lưu để tránh ghi đè. Chọn bản muốn giữ.** · *Your change wasn’t saved, to avoid overwriting theirs. Choose which version to keep.* | Từ hai câu dài còn hai câu ngắn, có bước tiếp |
| `common.modals.elementConflict.overwriteDesc` | Buộc gửi lại thao tác của bạn lên phiên bản mới nhất trên máy chủ. · *Force-submit your action onto the latest server version.* | **Bản của người kia sẽ bị thay.** · *Their version will be replaced.* | Nói hậu quả thay vì cách máy làm |

### 4.6. Vừa: chữ kỹ thuật và chữ Anh lẫn vào bản vi

- 122 chuỗi vi đang dùng có tiếng Anh trong ngoặc, ví dụ `members.roles.artist` "Hoạ sĩ (Artist)", `common.modals.commandPalette.navSection` "Điều hướng nhanh (Navigation)". Bỏ ngoặc, trừ tên định dạng như CBZ.
- 9 chuỗi còn chữ "V3".
- Bảng lệnh (`common.modals.commandPalette.nav.*`) còn "Series Bible Repository", "Dashboard sản xuất", "Xuất bản & Pre-Press (B5 Spec)", "… & LoRA".
- Danh sách kiểu lời dẫn ở bàn viết (`writer.scriptEditor.lineNarration*`, 7 mục) giải thích cả luật kiểm tra ngay trong tên mục.

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `production.seriesChaptersModal.startProductionModal.toastSuccessDesc` | Chương {number} đã chuyển sang InProduction. Kịch bản đã được đóng băng. · *Chapter {number} transitioned to InProduction. Script has been frozen.* | **Chương {number} đã vào sản xuất. Kịch bản đã khoá.** · *Chapter {number} is in production. The script is locked.* | Lộ enum `InProduction` |
| `common.modals.chapterReviews.actions.producerReopenedDesc` | Chương được chuyển lại trạng thái InProduction để tiếp tục chỉnh sửa · *Chapter moved back to inProduction for further edits* | **Chương quay lại sản xuất để sửa tiếp.** · *The chapter is back in production for edits.* | Lộ enum `InProduction` |
| `bible.view.lockCanonConceptSubmittedOnlyDesc` | Chỉ có thể xác nhận & khoá Canon phiên bản đang nộp concept (ConceptSubmitted). · *Can only confirm & lock Canon on revisions with concept submitted (ConceptSubmitted).* | **Chỉ khoá Canon được khi Artist đã nộp concept.** · *You can lock Canon only after the Artist submits a concept.* | Lộ enum `ConceptSubmitted` |
| `common.modals.previewLinks.toastCrGridTitle` | Đã chuyển vào Lưới V3 · *Sent to V3 grid* | **Đã tạo yêu cầu sửa** · *Change request created* | "Lưới V3" là tên nội bộ |
| `publisher.detail.viewManifestTooltip` | Xem manifest ChapterSnapshot đã đóng băng bởi Producer · *View ChapterSnapshot manifest frozen by Producer* | **Xem bản chương Producer đã bàn giao** · *View the chapter version the Producer handed off* | Lộ tên lớp `ChapterSnapshot` |
| `review.chapterReview.provenanceTitle` | Xem lịch sử và nguồn gốc chương (CF4) · *View chapter history and provenance (CF4)* | **Xem nguồn gốc chương** · *View chapter provenance* | Lộ mã `CF4` |
| `artist.layoutToolbar.serverSplitTitle` | Tách khung trên máy chủ (OpenCV) · *Split panels on the server (OpenCV)* | **Tự tách khung** · *Split panels automatically* | Lộ tên thư viện OpenCV |
| `common.modals.commandPalette.seriesSection` | Danh Sách Series (Live API) · *Series List (Live API)* | **Series** · *Series* | Lộ "Live API", viết hoa từng chữ |
| `publisher.detail.bibleModalTitle` | Series Bible // Thiết Lập Thế Giới & Nhân Vật · *Series Bible // worldbuilding & characters* | **Series Bible** · *Series Bible* | Ký hiệu "//", viết hoa từng chữ |
| `writer.scriptEditor.lineNarrationPresent` | Hiện tại / Mặc định (Present - Kiểm tra toàn bộ) · *Present / Default (Full consistency checks)* | **Hiện tại** · *Present* | Danh sách chọn chỉ cần tên; giải thích chuyển vào tooltip |
| `production.producer.exportView.approveConfirmDesc` | Chương sẽ được khoá và tạo bản chụp bất biến. · *The chapter will be locked and an immutable snapshot created.* | **Chương được khoá. Muốn sửa tiếp, Producer phải mở lại chương.** · *The chapter is locked. To edit it again, the Producer must reopen it.* | "Bản chụp bất biến" là lời kỹ thuật |

### 4.7. Vừa: câu sai ngữ cảnh, trạng thái trống, gợi ý ô nhập

- Màn Sản xuất chương: điều kiện Phân công vừa ghi "Thiếu trang hoặc công đoạn Artist", vừa ghi "Trang và công đoạn đã sẵn sàng". `PreProductionTab.tsx:197` chọn câu theo trạng thái chương, không theo kết quả kiểm tra.
- Tổng quan series của Producer: nút "Mở bảng duyệt" ở chương chưa có gì để duyệt đã được bỏ trong đợt gộp `07997172`.
- 82 khoá có tên giống onboarding nhưng gần như đều là báo nhầm. Không thấy luồng onboarding nào để sửa chữ.
- Trạng thái trống: phần lớn đã ngắn. Còn vài câu kể lại cách màn hoạt động.

| Khoá | Hiện tại (vi · en) | Đề xuất (vi · en) | Lý do |
|---|---|---|---|
| `production.preTab.conditionAssignmentDescGate1` | Trang và công đoạn đã sẵn sàng; chọn người làm và hạn trong hộp Bắt đầu sản xuất · *Pages and stages are ready; pick people and due dates in the Start production dialog* | **Chọn người làm và hạn khi bắt đầu sản xuất** · *Choose people and due dates when you start production* | Đang ghi "đã sẵn sàng" cả khi thiếu trang |
| `production.producerOverview.insights.weeklyNote` | Trang đang sẵn sàng · 8 tuần UTC · *Currently ready pages · 8 weeks UTC* | **8 tuần gần đây** · *Last 8 weeks* | "Trang đang sẵn sàng · 8 tuần UTC" không ai hiểu |
| `publisher.scheduleModal.selectDateTime` | Chọn Ngày & Giờ Phát Hành (Giờ địa phương) · *Select Release Date & Time (Local time)* | **Ngày giờ phát hành** · *Release date and time* | Nhãn là danh từ, không viết hoa từng chữ |
| `publisher.scheduleModal.utcNotice` | * Thời gian tự động quy đổi sang giờ UTC khi lưu. · ** The system will automatically convert to UTC when submitting to the server.* | **Theo giờ trên máy của bạn** · *In your local time* | Người dùng không cần biết máy lưu UTC |
| `bible.view.editorOverview.queueEmptyBody` | Khi Artist nộp concept, mục sẽ hiện ở đây để bạn góp ý hoặc xác nhận khoá Canon trong Workbench. · *Submitted concepts appear here for review or Canon lock.* | **Artist nộp concept thì mục sẽ hiện ở đây.** · *Concepts appear here once an Artist submits them.* | Một dòng nói lý do trống là đủ |
| `common.modals.commandPalette.searchPlaceholder` | Tìm kiếm Series, trang truyện, nhân vật hoặc điều hướng... · *Search series, pages, characters, or navigation...* | **vd: Chương 12** · *e.g. Chapter 12* | Gợi ý là ví dụ, không phải lời hướng dẫn |

### 4.8. Thấp: gom theo loại

| Loại | Số chuỗi vi | Ví dụ thật | Cách sửa |
|---|---|---|---|
| Ghép "/" | 159, trong đó 78 không dùng, 21 ở landing, còn **60** | `artist.bibleAttributes.weapon` "Vũ khí / Đạo cụ" | Chọn một ý. Giữ khi là đơn vị ("/ tháng") hoặc phím tắt, thêm vào allowlist |
| Tiêu đề dài | 72, trong đó 17 không dùng, còn **55** | `review.chapterReview.submissionsTitle` "Xem lịch sử nộp bài của Review" | Phần lớn là tooltip: đổi luật nhận diện. Tiêu đề thật thì rút |
| Nút dài | 13, còn **12** | `workspace.contributorSeries.chapters.showAllAction` "Xem tất cả chương ({count})" | 8 chuỗi trong 13 là mô tả, tiêu đề hoặc tên mục bị nhận nhầm; sửa phần còn lại |
| Dấu kiểu cũ | 9, còn **6** | `workspace.shelf.directory.reset` "Xóa bộ lọc" | Đổi dấu |
| Viết HOA cả câu | 21 | `bible.view.listLabelLocations` "DANH SÁCH ĐỊA ĐIỂM" | Viết hoa chữ đầu; muốn in hoa thì dùng CSS |
| Dấu ba chấm lẫn "..." và "…" | 340 và 112 dòng (tính cả khoá chết) | "Đang tải..." và "Đang tải…" | Thống nhất "…" |
| Nhấp, nhấn, bấm | 3, 8, 65 | `bible.view.clickToEnlarge` "Nhấp để mở ảnh cỡ lớn" | Bấm |
| Chữ viết cứng trong `.tsx` | 123 báo, 93 ở `src/app/dev` | Còn lại là tên riêng, email mẫu, thoại mẫu | Không cần sửa. Lỗ hổng thật là chữ in từ biến (§4.1) |

### 4.9. Nhiều chữ: màn, câu, từ

Đo lại ngày 2026-12-24 trên HEAD `07997172` sau MIC-01, bằng `copy:budget` thêm vài màn (cài đặt, phát hành, doanh thu). 7 vai, tiếng Việt, 1440×900. "Chữ" là âm tiết, chỉ tính chữ giao diện trong khung nhìn đầu tiên. Trần §9.10: màn thường 100, bàn làm việc 140. Số chữ của một màn đổi theo dữ liệu, nên màn vượt 1–5 chữ là sát trần.

#### Màn quá nhiều chữ

| Màn | Vai | Chữ | Chữ nằm ở đâu | Cách giảm |
|---|---|---|---|---|
| Tổng quan series | Producer | 135 → **80** ✅ | Mỗi hàng chương lặp "Tiền kỳ", "Bible đã đủ", "Ngoài arc", "0 trên 20 trang", "Nháp". 5 giá trị này chiếm 82 chữ | Giá trị bình thường để "—"; bỏ "Bible đã đủ", chỉ báo khi thiếu; "0 trên 20 trang" thành "0/20". Còn khoảng 80 |
| Sản xuất chương | Producer | 118 → **90** ✅ | "Tiền sản xuất" ×3, "Bắt đầu sản xuất" ×2, câu Phân công 18 chữ, lý do bị chặn nói hai lần (danh sách điều kiện và cột Quyết định) | Đã rút câu ở hàng điều kiện; cột Quyết định giữ lý do cụ thể từ API |
| Sản xuất chương | Editor | **117**/100 | Ba câu trống hoặc xong việc (26 chữ), "1/2 trang" ×4 | Rút theo bảng dưới |
| Cấu hình email | Admin | **118**/100 | Gợi ý Gmail ở 3 ô, mô tả mẫu thư, câu về mã OTP | Gộp gợi ý Gmail vào một dấu `?` |
| Tình trạng hệ thống | Admin | **111**/100 | "Mở màn xử lý" ×3, tên cảnh báo 5–6 chữ | Bấm cả hàng để mở, bỏ nút lặp |
| Studio | Admin | **110**/100 | Dòng phụ dưới mỗi ô số, "Không giới hạn" ×3 | Bỏ dòng phụ; "∞" kèm nhãn đọc màn hình |
| Bảng việc | Letterer, Artist | **109**, 106/100 | 6 bộ lọc, 2 hàng nhãn lọc, "Đang làm" ×7 lặp trên thẻ dù cột đã có tên trạng thái | Bỏ trạng thái trên thẻ khi đang nhóm theo trạng thái; gom bộ lọc ít dùng |
| Doanh thu series | Publisher | **109**/100 | "Quản lý" ×6, "0đ" ×10 | Bấm hàng để mở; số 0 để "—" |
| Phát hành series | Publisher | **108**/100 | Dải ghi chú 29 chữ, số chương và số ngôn ngữ nói hai lần | Rút ghi chú, bỏ dòng đếm thứ hai |
| Việc của tôi | Artist, Letterer | 107, 106/100 | "Quá hạn", tên studio lặp ở từng việc; hàng cao 5 dòng (trần 3) | Dùng màu và ngày thay chữ "Quá hạn"; nhóm theo studio |
| Doanh thu Studio | Publisher | 105/100 | Câu trống 9 chữ ×2, 4 tiêu đề mở đầu "Doanh thu theo" hoặc "Lượt đọc theo" | Rút theo bảng dưới |
| Tổng quan Studio | Artist, Producer | 104, 103/100 | "Hoạ sĩ" ×4, "Vào series" ×4, "Chưa có việc của bạn" ×2 | Bỏ vai ở từng thẻ |
| Tài nguyên | Writer | 103/100 | Ba câu giải thích token | Giữ một câu |
| Cốt truyện | Writer | 102/100 | Tên 13 chương lặp ở hai khối | Sát trần, làm sau |
| Tổng quan | Admin | 101/100 | Tên cảnh báo dài | Sát trần, rút tên là đủ |

- **Màn duyệt chương** (132–136/140) chưa vượt nhưng sát trần nhất trong các bàn làm việc. Tiêu đề bị cắt "Khởi đầu · Kiểm tra chất lượng …", và "Mở lại để sửa" lặp 4 lần.
- **Bàn vẽ của Artist** chỉ 78 chữ nhưng có hàng cao 9 dòng (trần 3).
- **Trong trần:** mọi màn khác đã đo, gồm bàn viết (78–102) và bàn chữ (60–61). Tổng quan series của Writer chỉ 57 chữ nhưng lặp "Kịch bản" 9 lần (trần 3).
- `/terms` có 279 chữ, là văn bản pháp lý nên không tính.

#### Câu quá dài đã thấy trên màn

| Khoá | Hiện tại | Rút còn (vi · en) | Chữ |
|---|---|---|---|
| `publisher.matrix.pricingNotice` | Mỗi ấn bản ngôn ngữ có giá bán và số trang xem trước độc lập (đơn vị tiền tệ hiện tại: VND). Bấm vào từng ô để cấu hình. | **Bấm một ô để đặt giá và số trang xem trước (VND).** · *Click a cell to set price and preview pages (VND).* | 29 → 12 |
| `payments.readerStats.ratingNote` | Đánh giá ở dòng bộ truyện là đánh giá bộ truyện; ở dòng chương là đánh giá riêng của chương. Đánh giá không lọc theo kỳ. | **Đánh giá tính từ trước đến nay, không theo kỳ.** · *Ratings are all-time, not filtered by period.* | 26 → 10 |
| `workspace.resources.legacyDesc` | Các Studio hiện dùng hạn mức do Administrator đặt riêng. Mua thêm tài nguyên để bắt đầu tự chia cho từng Studio. | **Admin đang đặt hạn mức. Mua thêm để tự chia.** · *Admin sets your quotas. Buy more to allocate them yourself.* | 22 → 10 |
| `admin.studioPlans.openStudio.hint` | Hiện trên trang Bảng giá. Mua gói được quyền tạo Studio, số Studio tối đa theo gói cao nhất đã có. | **Hiện ở Bảng giá. Số Studio tính theo gói cao nhất.** · *Shown on Pricing. Studio limit follows the highest plan.* | 21 → 11 |
| `production.preTab.conditionScriptDesc` | Writer nộp rồi khoá khi bắt đầu sản xuất | **Chờ Writer gửi duyệt** · *Waiting for the Writer to submit* ✅ | 9 → 5 |
| `review.chapterReview.unfinishedBannerPrefix` | Chưa thể hoàn tất Review cho cả chương vì còn trang chưa xong: | **Chưa hoàn tất duyệt được:** · *Can’t finish the review yet:* | 13 → 5 |
| `production.review.gate.desc.finalDone` | Trang đã duyệt xong. Bản dịch duyệt ở tab Bản dịch. | **Đã làm, ghi rõ "tab Bản dịch"** thay cho đề xuất: Trang đã duyệt. Bản dịch ở tab bên. · *Pages approved. Translations are in their own tab.* | 11 → 8 |
| `production.review.noCrForPage` | Không có yêu cầu sửa cho trang này. | **Chưa có yêu cầu sửa** · *No change requests* | 8 → 5 |
| `production.review.pageNotes.empty` | Chưa có ghi chú cho trang này. | **Chưa có ghi chú** · *No notes yet* | 7 → 4 |
| `admin.emailSettings.passwordHint` | Với Gmail, dùng Mật khẩu ứng dụng (App Password), không dùng mật khẩu đăng nhập. | **Gmail: dùng Mật khẩu ứng dụng.** · *Gmail: use an App Password.* | 15 → 6 |
| `admin.emailSettings.templates.codeBoxHint` | Hệ thống tự chèn mã và luôn giữ phần này. | **Mã được chèn tự động.** · *The code is inserted automatically.* | 10 → 5 |
| `admin.resources.stats.storageHint` | Tổng dung lượng thực đã lưu của mọi Studio | **Tổng của mọi Studio** · *Total across Studios* | 9 → 4 |
| `artist.deskView.readOnlyBanner` | Chế độ chỉ đọc — Bạn không có ô đang mở cho trang này | **Chỉ xem · Bạn không được giao trang này** · *View only · This page isn’t assigned to you* | 13 → 8 |
| `artist.splitStrip.selectHint` | Chọn một khung để xem phiên bản ảnh, công cụ AI và kiểm tra thiết kế. | **Chọn một khung để sửa ảnh.** · *Pick a panel to edit its art.* | 16 → 6 |
| `bible.view.lead` | Dữ liệu thống nhất cho toàn ê-kíp. Mục đã khoá Canon không sửa trực tiếp được. | **Mục đã khoá Canon chỉ xem được.** · *Canon-locked entries are view only.* | 16 → 7 |
| `workspace.resources.noStudios` | Bạn chưa tạo Studio nào. Tài nguyên sẽ được chia khi tạo Studio mới. | **Chưa có Studio. Bạn chia tài nguyên khi tạo.** · *No Studios yet. You allocate resources when creating one.* | 14 → 9 |
| `review.scriptReview.lifecycle.frozenNotice` | Kịch bản đã được chốt để sản xuất. Góp ý mới không còn nhận. | **Kịch bản đã khoá, không nhận góp ý mới.** · *Script locked. New comments are closed.* | 14 → 9 |
| `artist.chapterSelection.blockPreProduction` | Chương đang ở giai đoạn tiền kỳ. Hãy chờ Producer bắt đầu sản xuất. | **Chờ Producer bắt đầu sản xuất** · *Waiting for the Producer to start production* | 14 → 6 |
| `production.producer.seriesRevenue.emptyPublishedDesc` | Chưa có chương nào trong series này được phát hành để tạo doanh thu. | **Chưa có chương phát hành** · *No published chapters yet* | 14 → 5 |
| `payments.charts.trendEmpty` | Chưa có số liệu trong khoảng thời gian này. | **Chưa có số liệu kỳ này** · *No data for this period* | 9 → 6 |
| `publisher.desk.emptyApprovedTitle` | Không có chương nào đang chờ duyệt xuất bản | **Không có chương chờ phát hành** · *No chapters awaiting release* | 9 → 6 |
| `publisher.desk.tableTitlePublished` | Danh Sách Chương Đã Phát Hành & Lên Lịch | **Đã phát hành và hẹn giờ** · *Published and scheduled* | 8 → 6 |
| `publisher.desk.tableTitleApproved` | Danh sách chương chờ Publisher phê duyệt | **Chương chờ phát hành** · *Awaiting release* | 7 → 4 |

"Trang đã duyệt xong…" cần xác minh vị trí tab trước khi viết "tab bên". `artist.chapterSelection.blockPreProduction` có bản sao ở `production.lettering.chapterSelection`, sửa cùng lúc.

#### Từ, nhãn chưa ngắn hoặc khó hiểu ngay

| Khoá | Hiện tại | Rút còn (vi · en) | Chữ |
|---|---|---|---|
| `review.chapterReview.gate2Subtitle` | Kiểm tra chất lượng & duyệt trang | **Duyệt trang** · *Page review* | 6 → 2 |
| `review.reopenForm.openBtn` | Mở lại để sửa | **Mở lại** · *Reopen* | 4 → 2 |
| `workspace.taskBoard.flags.waiting` | Đang chờ công đoạn trước | **Chờ khâu trước** · *Waiting* | 5 → 3 |
| `workspace.taskBoard.filters.person` | Người làm cụ thể | **Người làm** · *Assignee* | 4 → 2 |
| `workspace.taskBoard.columns.chapterReview` | Duyệt cả chương | **Duyệt chương** · *Chapter review* | 3 → 2 |
| `collaboration.notifications.markAllRead` | Đánh dấu đã đọc tất cả | **Đọc hết** · *Mark all read* | 6 → 2 |
| `notifications.markAllRead` | Đánh dấu đã đọc tất cả | **Đọc hết** · *Mark all read* | 6 → 2 |
| `notifications.types.ChangeRequestOverdue` | Hạn sửa đã quá hạn | **Trễ hạn sửa** · *Fix overdue* | 5 → 3 |
| `collaboration.taskGrid.viewOnGridV3` | Xem và đối chiếu trên bảng phân công | **Mở bảng việc** · *Open task board* | 8 → 3 |
| `publisher.detail.tabPricing` | Ma trận giá bán | **Giá bán** · *Pricing* | 4 → 2 |
| `publisher.detail.tabMatrix` | Ma trận xuất bản | **Phát hành** · *Release* | 4 → 2 |
| `payments.insights.readerDashboard` | Bảng độc giả 360° | **Độc giả** · *Readers* | 4 → 2 |
| `payments.ledger.byLanguageTitle` | Doanh thu theo ngôn ngữ ấn bản | **Theo ngôn ngữ** · *By language* | 7 → 3 |
| `payments.revenue.title` | Doanh thu theo bộ truyện | **Doanh thu theo Series** (`ad20fcdb`), không rút thêm vì cùng lý do với dòng dưới | 5 |
| `payments.charts.revenueOverTime` | Doanh thu theo thời gian | **Giữ nguyên**: rút ngắn thì không phân biệt được với biểu đồ lượt đọc ngay cạnh | 5 |
| `admin.home.needs.paymentExceptions` | Tiền vào không cộng được Ví | **Tiền chưa vào Ví** · *Unmatched payments* | 6 → 4 |
| `admin.home.needs.aiRoutesMissing` | Chức năng AI chưa có tuyến | **AI chưa gắn API** · *AI without an API* | 6 → 4 |
| `admin.emailSettings.statusFallback` | Chưa cấu hình trong app | **Chưa cấu hình** · *Not set up* | 5 → 3 |
| `navigation.sidebar.scriptReadOnlyTooltip` | Kịch bản — chỉ đọc (chỉ xem, không chỉnh sửa) | **Kịch bản · chỉ xem** · *Script · view only* | 9 → 4 |
| `artist.canvasViewport.safeAreaTitle` | Vùng an toàn nội dung thoại & hình vẽ chính (Live Safe Area) | **Vùng an toàn** · *Safe area* | 12 → 3 |
| `workspace.resources.back` | Về danh sách Studio | **Danh sách Studio** · *Studios* | 4 → 3 |
| `workspace.contributorOverview.noWorkHere` | Chưa có việc của bạn | **Chưa có việc** · *No tasks yet* | 5 → 3 |
| `production.preTab.assignSetupMissing` | Thiếu trang hoặc công đoạn Artist | **Thiếu trang hoặc công đoạn** · *Missing pages or stages* ✅ | 6 → 5 |

Ký hiệu và từ nên đổi ở mọi màn:

| Đang dùng | Đổi thành | Vì sao |
|---|---|---|
| "0 trên 20 trang" | "0/20" | Cột đã tên là "Trang" |
| "Tiếng Việt (VI)", "Tiếng Nhật (JA)" | "Tiếng Việt", "Tiếng Nhật" | Mã trong ngoặc lặp ý |
| "Ma trận" | "Bảng", hoặc bỏ | Từ kỹ thuật |
| "Ấn bản ngôn ngữ" | "Bản dịch", bản gốc gọi là "Bản gốc" | Từ quen hơn |
| "Danh sách …" ở nút và tiêu đề | Bỏ "Danh sách" | Nhìn là biết danh sách |
| "File mồ côi" | "File thừa" | Từ của lập trình viên |
| "bị ngâm", "bị giữ duyệt quá lâu" (thông báo từ backend) | "chờ duyệt quá 48 giờ" | Một ý hai cách nói; sửa ở `PanelForge_FA26SE251` |
| "Fit", "Checklist", "Pencil/Ink/Color/Letter" trên màn vi | "Vừa màn", "Danh sách kiểm", tên công đoạn tiếng Việt | Xem §4.1 |

#### Câu dài trong hộp thoại và thông báo

Phần này chưa mở được bằng cách chỉ đọc, nên đo từ file ngôn ngữ. Trong 11.445 chuỗi đang dùng (trừ landing), 668 chuỗi dài hơn 12 chữ, 229 dài hơn 18, 63 dài hơn 25. Dài nhiều nhất ở `artist` (58 chuỗi trên 18 chữ, phần lớn là `aiPage.messages`), `production` (38), `workspace` (32). `copy:check` không báo vì trần của nó là 35 chữ **mỗi câu**, không tính cả đoạn.

| Khoá | Hiện tại | Rút còn (vi · en) | Chữ |
|---|---|---|---|
| `common.modals.elementConflict.description` | Phiên bản trên máy chủ hiện tại đã tăng lên (khác với phiên bản bạn đang giữ trên màn hình). Để tránh vô tình ghi đè hoặc làm mất dữ liệu của đồng đội, thao tác vừa rồi đã được chặn lại. | **Thay đổi của bạn chưa được lưu để tránh ghi đè. Chọn bản muốn giữ.** · *Your change wasn’t saved, to avoid overwriting theirs. Choose which version to keep.* | 42 → 15 |
| `workspace.seriesModals.colorEditHint` | Đổi kiểu màu sẽ bật hoặc tắt công đoạn Color. Việc Color chưa giao của trang không còn màu bị huỷ ngay; trang mới có màu nhận việc Color ở lần đồng bộ lưới việc sau. Không tắt được màu khi việc Color đã giao. | **Đổi kiểu màu sẽ thêm hoặc huỷ việc Color chưa giao. Đã giao thì không tắt màu được.** · *Changing this adds or cancels unassigned Color work. Color can’t be turned off once assigned.* | 45 → 18 |
| `admin.resources.reconcile.deleteConfirmNote` | Chỉ xoá file cũ hơn 7 ngày của Studio đang hoạt động. File không rõ Studio, ảnh thu nhỏ, file xuất bản và mọi bản ghi lịch sử được giữ nguyên. Sau khi xoá, bấm "Cập nhật dung lượng" nếu số đang ghi còn lệch. | **Chỉ xoá file cũ hơn 7 ngày của Studio đang hoạt động. File xuất bản và lịch sử được giữ.** · *Deletes only files older than 7 days in active Studios. Published files and history are kept.* | 45 → 20 |
| `payments.edition.hint` | Mỗi ấn bản ngôn ngữ có loại Free hoặc Trả phí, giá và số trang đầu xem trước riêng. Độc giả mua ngôn ngữ nào chỉ mở khoá ngôn ngữ đó; đổi giá không ảnh hưởng người đã mua. | **Mỗi ngôn ngữ bán riêng. Đổi giá không ảnh hưởng người đã mua.** · *Each language is sold separately. Price changes don’t affect past buyers.* | 39 → 13 |
| `production.seriesChaptersModal.startProductionModal.assignOnGridNote` | Bắt đầu sản xuất chỉ đóng băng kịch bản, tạo lưới việc cho {count} trang và chuyển chương sang Đang sản xuất. Chưa giao cho ai: bạn giao người và hạn trên Lưới việc sau đó. | **Kịch bản sẽ khoá và {count} trang vào Bảng việc. Giao người và hạn sau.** · *The script locks and {count} pages go to the task board. Assign people and dates later.* | 36 → 15 |
| `production.producer.exportView.handOffConfirmDesc` | Publisher sẽ nhận thông báo và có thể đặt giá, phát hành hoặc hẹn giờ chương này. Sau khi bàn giao, chỉ Producer mở lại sản xuất mới huỷ được. | **Publisher có thể phát hành ngay. Muốn rút lại, Producer phải mở lại sản xuất.** · *The Publisher can release right away. To take it back, the Producer must reopen production.* | 30 → 15 |
| `production.scriptStudio.lifecycle.submitConfirmBody` | Editor và Producer sẽ nhận thông báo và đọc đúng bản này. Bạn vẫn có thể sửa tiếp và gửi duyệt lại trước khi Producer bắt đầu sản xuất. | **Editor và Producer sẽ nhận bản này. Bạn vẫn sửa và gửi lại được trước khi sản xuất.** · *The Editor and Producer get this version. You can still edit and resubmit before production.* | 29 → 18 |
| `artist.deskView.switchTemplateDesc` | Tranh hiện có sẽ được chuyển theo thứ tự đọc: tranh ở khung cũ thứ N sang khung mới thứ N. Tranh dư vẫn được giữ trong lịch sử trang. | **Tranh được xếp lại theo thứ tự đọc. Tranh dư nằm trong lịch sử trang.** · *Art is rearranged in reading order. Extra art stays in page history.* | 30 → 15 |
| `review.readerView.roles.writer.readOnlyNotice` | Bạn đang xem với vai trò Writer. Có thể đối chiếu kịch bản và theo dõi trao đổi; quyền duyệt trang, bình luận kiểm định và yêu cầu vẽ lại thuộc Editor hoặc Producer dự phòng. | **Bạn chỉ xem được. Editor duyệt trang và yêu cầu sửa.** · *View only. The Editor approves pages and requests changes.* | 36 → 11 |
| `admin.health.description` | Gọi thử cơ sở dữ liệu, kho file, dịch vụ AI và xem cấu hình email, kèm các việc nền đang kẹt hoặc lỗi. Tự kiểm tra lại mỗi phút khi đang mở. | **Tự kiểm tra lại mỗi phút.** · *Checks again every minute.* | 33 → 6 |
| `publisher.scheduleModal.importantNoteAfter` | là lúc độc giả đọc được ấn bản. Producer vẫn có thể mở lại chương về sản xuất; khi đó ấn bản đã phát hành tiếp tục phục vụ bản cũ cho tới khi được phát hành lại. | **là lúc độc giả đọc được. Nếu Producer mở lại chương, độc giả vẫn đọc bản cũ.** · *is when readers can read it. If the Producer reopens the chapter, readers keep the old version.* | 38 → 17 |

Nhóm `artist.aiPage.messages` lặp ý "chưa gọi AI, chưa trừ lượt hay token" ở hầu hết câu lỗi. Nên tách ý này thành một dòng nhỏ cố định, câu lỗi chỉ còn lý do và cách xử lý.

## 5. Các đợt sửa

Mỗi đợt độc lập, một commit cho mỗi namespace hoặc màn. Kiểm tra chung: `npm run i18n:check`, `npm run typecheck`, test của file bị sửa. Không chạy cả bộ test. Đợt đổi màn thì chạy thêm `npm run copy:budget -- <vai>`.

| ID | Việc | File chính | Kiểm tra riêng | Ai làm |
|---|---|---|---|---|
| **MIC-01** ✅ | Xoá khoá không dùng ở 20 namespace: 6.141 khoá mỗi ngôn ngữ. Giữ khoá nghi gọi động, nhãn chuẩn trong `copy-labels.json` và khoá mà nhánh `feature/ai-image` còn dùng | `src/locales/{vi,en}/*.json`, `scripts/dead-keys.mjs` (mới) | Giá trị khoá còn lại không đổi; typecheck và `i18n:check` đạt; 69 file test (695 test) đạt; 23 địa chỉ trang × vi, en không lộ khoá | Claude |
| **MIC-02** ✅ | Màn duyệt của Editor: đưa trạng thái và công đoạn qua `common.status.*`, `workStageLabel` (§4.1) | `ChapterReviewView.tsx`, `ArtistDeskView.tsx`, `ChapterProvenanceModal.tsx`, `InviteResultModal.tsx`, `review.json`, `workspace.json` | Mở `/chapters/:id/review` bằng Editor, cả vi và en | Claude |
| **MIC-03** ✅ `f88a1d10` | Hộp xác nhận (§4.3): đọc handler backend cho từng hậu quả rồi mới sửa câu | `workspace.json`, `bible.json`, `production.json`, `admin.json`, `artist.json`, `StudioMembersView.tsx`, `AiProvidersPanel.tsx`, `StoryFacts.tsx`, `StoryActivity.tsx` | Mở từng hộp, không bấm xác nhận | Claude |
| **MIC-04** | Một việc một nhãn (§4.2) | `workspace.json`, `publisher.json`, `MyTodoList.tsx`, `useLettererTodos.ts` | Tổng quan của Writer, Letterer, Publisher | Claude phần chọn khoá theo loại việc. agy phần đổi chuỗi |
| **MIC-05** | **Đang làm:** tên vai và Series xong. Còn các dòng chưa có ✅ ở §4.4 (Workspace/Studio, Tiền sản xuất/Tiền kỳ, đóng băng/khoá, xuất bản/phát hành, bản thảo/bản nháp, panel/khung) và ba chỗ luật tự mâu thuẫn | `members`, `profile`, `workspace`, `production`, `bible`, `common`; hub: skill §5, plan 08 §6 | `--variants` (luật mới) trước và sau | agy theo bảng thay thế, một namespace mỗi lượt. Claude duyệt diff |
| **MIC-06** | Lỗi có bước tiếp theo (§4.5). Bắt đầu ở mã lỗi chung, rồi các dịch vụ `chapter`, `assignment`, `bible` | `errors.json`, `common.json` | Test của `api-error.ts`; giả lập 403, 409, mất mạng trên một màn | Claude mã chung. agy đổi "Không thể…" theo mẫu |
| **MIC-07** | Chữ kỹ thuật, chữ Anh trong ngoặc, bảng lệnh (§4.6) | `common`, `writer`, `artist`, `publisher`, `production` | Mở bảng lệnh (Ctrl+K), bàn viết | agy phần ngoặc. Claude phần lời dẫn, vì tên mục phải giữ đúng nghĩa luật kiểm tra |
| **MIC-08** | Câu sai ngữ cảnh (§4.7) và nhóm thấp (§4.8) | `PreProductionTab.tsx`, `ChapterPhaseTabs.tsx`, các namespace còn lại | Producer: Tổng quan series, Sản xuất chương | Claude hai file `.tsx`. agy nhóm thấp |
| **MIC-09** | Luật mới cho `check-copy.mjs` (§6) và phép thử 5 giây: đưa 5 màn cho 3 người, hỏi "bấm nút này thì chuyện gì xảy ra?" | `scripts/check-copy.mjs`, `copy-labels.json`, skill `ux-microcopy` | Mỗi luật có một chuỗi mẫu phải bị bắt | Codex viết luật. Claude duyệt. Kiên chọn người thử |
| **MIC-10** | **Phần bố cục xong, commit `5933235a` và `a92de117`** (số đo ở Changelog). Còn: `/my-work` của Artist 102 và Email của Admin 104, câu dài và nhãn dài ở §4.9. Giảm chữ (§4.9): hàng lặp ở Tổng quan series, Sản xuất chương, Bảng việc, Việc của tôi; rồi câu dài và nhãn dài | Màn `series-overview`, `chapter-production`, `task-board`, `my-todos`; locale liên quan | `copy:budget` của Producer, Artist, Letterer, Admin, Publisher không còn màn vượt 100; test của màn bị sửa | Claude phần bố cục. agy đổi chuỗi theo bảng |

**Thứ tự:** MIC-01, 02, 03 đã xong. MIC-04, 06, 07, 08 chạy tiếp. MIC-05 đã đủ quyết định, còn phần thuật ngữ. MIC-09 làm cuối, riêng luật `rawEnum` nên vào cùng MIC-02.

**Rủi ro**
- Test tìm theo chữ sẽ vỡ khi đổi nhãn: sửa trong cùng commit.
- Nhánh chưa gộp có thể còn gọi khoá đã xoá. Trước khi gộp, chạy lại `node scripts/dead-keys.mjs --list all --also <thư mục src của nhánh>` trên bản locale cũ, hoặc khôi phục khoá thiếu từ git.
- Bản en dài hơn vi: nút mới đã giữ không quá 18 ký tự ở cả hai bản.

## 6. Luật mới đề xuất cho `check-copy.mjs`

| Luật | Bắt gì | Hiện có | Mức |
|---|---|---|---|
| `deadKey` | Khoá không nơi nào gọi. Công cụ đã có: `node scripts/dead-keys.mjs` (đếm), `--list <ns\|all>`, `--delete <ns>`. Chưa nối vào `i18n:check` | 0, nếu tính cả `feature/ai-image` | Cảnh báo |
| `rawEnum` | `.tsx` in thẳng `{x.status}`, `{x.role}`, `{x.stageName}` | Xem §4.1 | Chặn, có allowlist |
| `techLeak` mở rộng (vi) | `InProduction`, `ConceptSubmitted`, `ChapterSnapshot`, `V3`, `CF<số>`, `Live API`, `OpenCV` | 17 | Chặn |
| `vagueConfirm` | "Bạn có chắc", "Are you sure" | 6 | Chặn |
| `confirmPrefix` | Nút mở đầu "Xác nhận", trừ ô mật khẩu | Dưới 39 | Cảnh báo |
| `parenGloss` | Tiếng Anh trong ngoặc ở bản vi | 122 | Cảnh báo |
| `termDrift` | Nhóm `terms` mới trong `copy-labels.json`: Workspace, Tiền sản xuất, đóng băng, xuất bản… | Xem §4.4 | Cảnh báo, chặn sau MIC-05 |
| `--variants` | Cùng chữ en nhưng từ 3 bản vi trở lên | Báo cáo | Không chặn |
| `errorNoNext` | Chuỗi `errors` chỉ có một câu, không có bước tiếp | Dưới 297 | Cảnh báo |
| `ellipsis` | "..." thay vì "…" | 340 dòng | Cảnh báo |
| Sửa `longTitle`, `longButton` | Bỏ khoá dùng làm tooltip hoặc mô tả | — | Giảm báo nhầm |

## 7. Câu hỏi cần Kiên chốt

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q1 | Tên vai trong bản tiếng Việt: giữ tiếng Anh (Producer, Writer, Artist, Letterer, Editor, Publisher) hay dịch? **Kiên chốt 2026-12-24: giữ tiếng Anh.** | Giữ tiếng Anh ở mọi màn trong studio. Câu hướng dẫn và glossary đang dùng cách này nhiều nhất. Landing và trang độc giả được dịch |
| Q2 | "Series" hay "bộ truyện"? **Kiên chốt 2026-12-24: "Series" (viết hoa) trong studio, "truyện" cho người đọc.** | "Series" trong studio, "truyện" ở trang độc giả |
| Q3 | ~~Cho xoá khoá không dùng không?~~ | **Kiên đồng ý, 2026-12-24.** Đã xoá ở MIC-01 |
| Q4 | Kiên gửi nội dung hai bài bị chặn ([U], [D]) được không? | Dán chữ hoặc gửi PDF. Không cần chờ hai bài này để bắt đầu MIC-01 và MIC-02 |
| Q5 | Tạo task Backlog cho 9 đợt này không? | Một task cha `MIC` và 9 task con |

Hai quyết định tôi lấy theo luật sẵn có, không hỏi lại: "Tiền kỳ" (sổ nhãn) và "Studio" (plan 08 §6).

## 8. Cách đo và giới hạn

- **Khoá không dùng:** lần đo đầu (6.074) dùng biểu thức chính quy và bỏ sót vài kiểu ghép chuỗi, nên MIC-01 đo lại bằng cây cú pháp TypeScript. Số ở §3 và §4 là số đo trước khi xoá, trên `0e9fdb78`.
- **Màn đã xem thật**, tiếng Việt, 1440×900, chỉ đọc: Writer (trang chính, tổng quan series, bàn viết), Producer (tổng quan Studio, tổng quan series, sản xuất chương), Editor (hàng chờ, duyệt chương), Artist (việc của tôi, bàn vẽ), Letterer (việc của tôi, bàn chữ), Publisher (việc của tôi lúc trống, tổng quan, phát hành series), Admin (tổng quan, API AI, chính sách).
- **Chưa xem thật:** bản tiếng Anh, các hộp thoại, toast và trạng thái lỗi. Phần này chỉ đọc từ code và file ngôn ngữ.
- Bảng plan trong `plans/README.md` chưa có dòng cho plan 36, vì đợt này chỉ được tạo một file.

## 9. Changelog

| Ngày | Ghi chú |
|---|---|
| 2026-12-24 | Lập plan. Q1–Q5 chờ Kiên. |
| 2026-12-24 | MIC-01 xong, commit `7ddace5b`. Cập nhật §4 theo HEAD `07997172` (đợt gộp giao diện đã sửa vài chỗ). |
| 2026-12-24 | Thêm §4.9 và MIC-10: đo số chữ mỗi màn, câu dài, từ chưa ngắn. |
| 2026-12-24 | MIC-10: Tổng quan series 135 → 80, Sản xuất chương 118 → 90 (Producer), commit `5933235a`. Bỏ câu sai "Trang và công đoạn đã sẵn sàng" hiện lúc còn thiếu trang. |
| 2026-12-24 | MIC-10, đợt hai, commit `a92de117`. Số chữ trước → sau: Bảng việc Letterer 106 → 94, Artist 107 → 93; Việc của tôi Letterer 106 → 98, Artist 107 → 102; Tổng quan Studio Producer 103 → 86, Artist 100 → 89, Letterer 82 → 76; Doanh thu series của Publisher 109 → 97; Admin Studio 105 → 97, Email 118 → 104, Tình trạng hệ thống 111 → 99, Người dùng 67 → 55, Audit 84 → 61. |
| 2026-12-24 | Theo góp ý của Kiên: khối "Cần bạn làm" ở Tổng quan Studio của Producer còn một cột, tiêu đề ngắn ("4 việc trễ", "Bắt đầu sản xuất"), nút "Xem". |
| 2026-12-24 | Chấp nhận lặp: cột trạng thái có giá trị khác nhau ("Tiền kỳ", "Hoàn thành", "Đăng nhập" ở Audit) và nút mỗi hàng. |
| 2026-12-24 | MIC-01 commit `7ddace5b`; MIC-02, các câu và nhãn ở §4.1, §4.9 cùng MIC-10 đợt một commit `5933235a`. Khác đề xuất: trạng thái yêu cầu sửa dùng `common.status.*`; giữ "Doanh thu theo thời gian" và "Doanh thu theo bộ truyện"; câu cổng duyệt ghi "tab Bản dịch"; bản en của `submitConfirmBody` viết lại vì "You can" phạm luật chữ đệm. |
| 2026-12-24 | MIC-05: Kiên chốt Q1 (`de3004d8`, tên vai tiếng Anh trong studio, công đoạn là "Đặt chữ", landing và trang độc giả vẫn dịch) và Q2 (`ad20fcdb`, "Series" trong studio, "truyện" cho người đọc). |
