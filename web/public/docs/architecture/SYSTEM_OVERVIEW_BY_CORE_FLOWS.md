# Báo cáo tổng quan hệ thống PanelForge qua 5 core flow

| Mục | Nội dung |
|---|---|
| Phạm vi | Toàn hệ thống: Backend, Web, Mobile, quy tắc nghiệp vụ |
| Đối chiếu | Code nhánh `trungkien` ngày 2026-12-10: BE `9650552f`, FE `564d5253`, Mobile `89ceb06` |
| Quyết định áp dụng | Master Spec V2.6 tới Q58. Cải tiến CF2–CF4: [Master Spec V3](../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) (2026-12-16) |
| Sơ đồ đi kèm | [core-flows.html](./core-flows.html) (sơ đồ từng flow), [core-flows-sequence-diagrams.md](./core-flows-sequence-diagrams.md) (chi tiết theo cách chia cũ) |
| Trạng thái | Giữ 5 flow (2026-12-16). CF2, CF3, CF4 là trọng tâm sản xuất; CF1, CF5 giữ nghiệp vụ V2.6. Bản trực quan: `V3-Research/bao-cao/PanelForge_V3_CoreFlow.html` (local, ngoài repo) |

Tài liệu này dành cho người cần hiểu cả hệ thống trong một lần đọc: thành viên mới, giảng viên hướng dẫn, hội đồng. Nó kể hệ thống theo đường đi của một bộ truyện, từ lúc mở Studio đến lúc độc giả trả tiền đọc. Chi tiết API, mã lỗi và sơ đồ tuần tự nằm ở hai tài liệu đi kèm.

Từ V3, ba flow sản xuất (CF2 Tiền kỳ, CF3 Sản xuất & duyệt trang, CF4 Hậu kỳ & phát hành) là trọng tâm. Mỗi flow này có thêm mục **Cải tiến V3** ghi vấn đề cũ, cách sửa và mã quyết định. Thanh toán của độc giả vẫn là CF5 nhưng không phải trọng tâm.

---

## 1. PanelForge giải quyết việc gì

Một chương manga đi qua nhiều người: biên kịch, họa sĩ phác thảo, họa sĩ đi nét và tô màu, người đặt chữ, biên tập viên, người phát hành. Khi làm bằng thư mục chung và tin nhắn, studio thường gặp ba vấn đề:

1. **Vẽ theo bản kịch bản cũ**, hoặc vẽ nhân vật sai thiết kế đã chốt.
2. **Không biết trang nào đang ở đâu**, ai giữ, trễ bao lâu, sửa gì.
3. **Không có lịch sử tin được**: bản nào đã duyệt, ai duyệt, file phát hành lấy từ bản nào.

PanelForge là nền tảng sản xuất và phát hành truyện tranh. Nó khoá kịch bản và thiết kế nhân vật trước khi vẽ, chia việc theo trang × công đoạn, kiểm duyệt từng trang theo khung và lớp, lưu lịch sử không sửa được, rồi phát hành ba ngôn ngữ cho độc giả trả tiền đọc. AI hỗ trợ viết kịch bản, dịch và kiểm tra nhất quán với Series Bible; AI sinh ảnh hiện đang ẩn khỏi mọi màn hình.

---

## 2. Kiến trúc tổng thể

```mermaid
flowchart LR
    subgraph Client["Người dùng"]
        WEB["Web Studio + cổng đọc<br/>React 19, TypeScript"]
        MOB["Mobile đọc truyện<br/>Flutter"]
    end
    subgraph Server["Backend .NET 9"]
        API["PanelForge.API<br/>Controller mỏng, kiểm vai"]
        APP["Application<br/>CQRS MediatR, luật nghiệp vụ"]
        DOM["Domain<br/>Entity, máy trạng thái"]
        INF["Infrastructure<br/>EF Core, Marten, R2"]
        AI["PanelForge.AI<br/>agent kịch bản, dịch, nhất quán"]
    end
    DB[("PostgreSQL 16<br/>dữ liệu + event Marten")]
    R2[("Cloudflare R2<br/>file theo SHA-256")]
    LLM["Gemini / OpenAI<br/>tuyến chính + dự phòng"]
    SEPAY["SePay<br/>webhook chuyển khoản"]
    WEB --> API
    MOB --> API
    API --> APP --> DOM
    APP --> INF
    APP --> AI --> LLM
    INF --> DB
    INF --> R2
    SEPAY --> API
```

| Thành phần | Repo | Vai trò |
|---|---|---|
| Backend | `PanelForge_FA26SE251` | Clean Architecture: Domain không phụ thuộc gì; Application chứa command/query; Controller chỉ nhận request và gửi MediatR; kiểm quyền ở BE |
| Web | `panelforge-fe` | Bàn làm việc theo vai (Producer, Writer, Artist, Letterer, Editor, Publisher, Admin) và cổng đọc công khai |
| Mobile | `panelforge-mobile` | Chỉ đọc truyện: khám phá, đọc, Ví, mở khoá chương; thêm trang xem thử cho người duyệt ngoài qua `/review/invite/:token` |
| Hub | `panelforge-hub` | Tài liệu SSOT, Backlog, cổng tài liệu web |

Hệ thống chạy trên một VM: bản chính ở cổng 443, bản thử ở 8443. Mọi file ảnh tải lên qua BE (multipart), BE tính SHA-256 rồi lưu R2.

---

## 3. Vai trò và phân quyền

| Vai | Cấp | Làm gì |
|---|---|---|
| **Admin** | Nền tảng | Gói Studio, tuyến AI, tài khoản ngân hàng nền tảng, email, đối soát tiền, ca ngoại lệ, audit |
| **Producer** | Studio | Mở Studio, mời người, tạo Series, Gate 1, giao việc, Gate 3, nghiệm thu ấn bản |
| **Publisher** | Studio | Nhận bàn giao, đặt giá, phát hành, xem doanh thu |
| **Writer** | Series | Viết kịch bản, tạo thời kỳ nhân vật, xử lý góp ý |
| **Artist** | Series | Vẽ tạo hình Bible, Pencil, Ink, Color |
| **Letterer** | Series | Đặt bóng thoại, dịch ấn bản en/ja |
| **Editor** | Series | Khoá Canon Bible, duyệt trang, trả sửa, duyệt bản dịch |
| **Reader** | Công khai | Đọc, nạp Ví, mở khoá chương |

Ở cấp Studio chỉ có Producer, Publisher và Member. Vai chuyên môn gán theo từng Series (D10). **Publisher là vai theo Studio, không còn là vai hệ thống** (Q44): một người có thể là Publisher ở Studio này và chỉ là Member ở Studio khác, và chỉ thấy, đặt giá, phát hành truyện của Studio mình làm Publisher. Mọi route kiểm thành viên và vai dựa trên Studio/Series lấy từ chính route; frontend chỉ ẩn nút cho dễ dùng, không thay cho kiểm quyền ở BE. Người duyệt luôn phải khác người làm (BR-06).

---

## 4. Năm core flow

```mermaid
flowchart LR
    CF1["CF1<br/>Nền tảng & Studio"] --> CF2["CF2<br/>Tiền kỳ"]
    CF2 --> G1{{"Gate 1"}}
    G1 --> CF3["CF3<br/>Sản xuất & duyệt trang"]
    CF3 --> G2{{"Gate 2"}}
    G2 -->|"trả sửa"| CF3
    G2 --> G3{{"Gate 3"}}
    G3 --> CF4["CF4<br/>Hậu kỳ & phát hành"]
    CF4 --> CF5["CF5<br/>Độc giả, Ví & tiền"]
    CF5 -.->|"doanh thu Studio"| CF1
    classDef core fill:#fff1e6,stroke:#EA580C,color:#7c2d12
    classDef sup fill:#f4f1ec,stroke:#a8a29e,color:#57534e
    class CF2,CF3,CF4 core
    class CF1,CF5 sup
```

| Flow | Câu hỏi nghiệp vụ | Bắt đầu → kết thúc | Cổng |
|---|---|---|---|
| CF1 Nền tảng & Studio | Ai được mở Studio, Studio dùng tài nguyên gì? | Admin cấu hình → Series có ê-kíp | Gói, giới hạn số Studio |
| CF2 Tiền kỳ | Kịch bản và tạo hình đã đủ chắc để vẽ chưa? | Writer viết → chương `InProduction` | **Gate 1** |
| CF3 Sản xuất & duyệt trang | Ai làm trang nào, trang đã đạt chưa? | Lưới việc → mọi ô `Approved` | **Gate 2** |
| CF4 Hậu kỳ & phát hành | Chương đã khoá chưa, phát hành ngôn ngữ nào, giá bao nhiêu? | Gate 3 → ấn bản `Published` | **Gate 3** |
| CF5 Độc giả, Ví & tiền | Độc giả có được đọc không, tiền có khớp không? | Catalog → quyền đọc, giao dịch khớp | Trạng thái thanh toán |

So với cách chia cũ (CF1 Setup, CF2 Production, CF3 QC, CF4 Version Control, CF5 Release):

- Sản xuất và duyệt gộp làm một (CF3), vì từ Q56 hệ thống tự chuyển bài cho Editor và tự giao công đoạn kế.
- "Version Control & Provenance" không có người khởi động riêng, nên trở thành quy tắc xuyên suốt (mục 10).
- Thêm CF1 Nền tảng và CF5 Độc giả & tiền, vì đây là hai phần có nhiều code mới (gói Studio, cổng Admin, Ví, SePay).

### Trọng tâm V3 (2026-12-16)

| Nhóm | Flow | Ở tài liệu này |
|---|---|---|
| Sản xuất, trọng tâm | CF2, CF3, CF4 | Diễn biến V2.6 + mục **Cải tiến V3** |
| Nền và thương mại | CF1, CF5 | Diễn biến V2.6 + mục **Điểm chạm V3** ngắn |

Mức trong bảng cải tiến: **Đổi** sửa luồng cũ · **Mới** thêm ở V3 · **Chờ chốt** đề xuất ở plan 31, chưa quyết · **Giữ** như V2.6. Mã § trỏ về Master Spec V3.

---

## 5. CF1 — Nền tảng & Studio

**Mục tiêu.** Kiểm soát ai được mở Studio, mỗi Studio có bao nhiêu tài nguyên, và mọi Series chạy cùng một quy trình.

**Người tham gia.** Admin, người dùng đã đăng ký, Producer, Publisher.

**Diễn biến chính.**

1. Admin tạo gói: gói mở Studio (`OpenStudio`) và gói mua thêm (`TopUp`). Mặc định Miễn phí 0đ, Cơ bản 50.000đ, Nâng cao 100.000đ (Q51).
2. Admin đặt tuyến AI cho ba chức năng Chữ, Ảnh, Dịch; mỗi tuyến một API chính, tối đa một API dự phòng (Q50).
3. Người dùng mua gói bằng Ví, được duyệt ngay (Q58); hoặc Admin cấp quyền tạo Studio bằng tay, cấp rồi không thu hồi.
4. Người dùng tạo Studio và trở thành Producer. Vượt số Studio trả `409 STUDIO_LIMIT_REACHED`; kho tài nguyên thiếu trả `409 INSUFFICIENT_STUDIO_RESOURCES`.
5. Producer mời thành viên với vai Producer, Publisher hoặc Member.
6. Producer tạo Series, chọn hướng đọc và kiểu màu, rồi gán Writer, Artist, Letterer, Editor cho Series.

**Luật then chốt.**

- Một quy trình chung cho mọi Studio (Q56, `SystemFlowPolicy`): mẫu STANDARD_MANGA, tự động hoá luôn bật, phát hành vi/en/ja, dịch có nhập tay song song gợi ý AI. Màn Cài đặt Series đã bỏ.
- Hướng đọc khoá khi Series đã có chương. Kiểu hiển thị cho độc giả (`ReaderLayout`) tách khỏi hướng đọc sản xuất (Q54).
- Hạn mức AI và dung lượng chỉ đến từ gói đã mua; Admin không sửa tay (Q58).

**Màn hình chính.** Admin: Gói Studio, Cấu hình AI, Người dùng, Studio. Producer: danh sách Studio, Thành viên, Tổng quan Series, Ê-kíp Series.

**Điểm chạm V3.** Writer có thể *Viết riêng* trong không gian cá nhân rồi đề nghị hợp tác; Studio chấp nhận thì nhận một bản sao Series `CoProduced` (Spec V3 §15, đã code 2026-12-17). Hộp tạo Series chỉ còn chế độ Thủ công (X12). Ê-kíp Series thành popup trên thanh tiêu đề Series, vai Series vẫn độc lập (UIP-2, §13). Có 1 Studio thì vào thẳng Studio (UIP-1). Gỡ thành viên có hộp xem trước (§12.1, xem CF3).

---

## 6. CF2 — Tiền kỳ: kịch bản, Series Bible và Gate 1

**Mục tiêu.** Không cho vẽ khi kịch bản chưa chốt hoặc nhân vật chưa có thiết kế được khoá.

**Người tham gia.** Writer, Artist, Editor, Producer.

**Diễn biến chính.**

1. Writer viết kịch bản trong ScriptEditor. Mỗi lần lưu tạo một `ScriptVersion` bất biến có SHA-256. Tên người nói mới tự tạo mục Bible nháp.
2. Writer tạo thời kỳ (Era) cho nhân vật ngay trong kịch bản, áp cho cả chương hoặc từng khung (Q40). Đổi thiết kế thì tạo thời kỳ mới (Q53).
3. Editor giao người vẽ tạo hình và đặt hạn. Artist nộp bản tạo hình. Editor trả làm lại kèm lý do, hoặc khoá Canon. Người khoá phải khác người nộp.
4. Writer gửi duyệt kịch bản: kịch bản chuyển `InReview`, manifest được đóng băng.
5. Editor và Producer góp ý theo dòng. Writer đóng từng góp ý bằng `Fixed` hoặc `Kept` (Q33).
6. Producer bấm Bắt đầu sản xuất (Gate 1).

**Gate 1 kiểm gì.** Bản kịch bản đang xem có phải bản mới nhất (`SCRIPT_VERSION_OUTDATED`); mọi nhân vật và thời kỳ dùng trong chương đã khoá Canon; manifest không lệch (`SCRIPT_MANIFEST_OUTDATED`); chương có trang. Qua cổng, kịch bản chuyển `Frozen`, chương chuyển `InProduction`, hệ thống sinh lưới việc và ghi audit.

**Gate 1 không giao việc** (TASK-22.9). Sau Gate 1 không thêm bớt trang, khung hay đổi gắn dòng được nữa.

**Màn hình chính.** ScriptEditor (Writer), Series Bible (Editor, Artist), tab Tiền kỳ của Sản xuất chương (Producer).

**Cải tiến V3.**

| Vấn đề ở luồng cũ | Cải tiến V3 | Mức | Nguồn |
|---|---|---|---|
| Code chỉ cho Producer tạo chương; Writer không viết trước được | Writer và Producer đều tạo chương; Writer xoá được chương trống mình tạo | Đổi | X1, §5.1 |
| Producer phải mở từng chương để biết chương nào bấm được Gate 1 | Tab Kho kịch bản 3 tầng (Sẵn sàng, Chờ Bible, Cần Writer) tính từ 6 điều kiện; chỉ tầng Sẵn sàng bấm được. Producer, Writer, Editor cùng thấy kho, nút theo vai; chỉ Producer có nút Gate 1 (V-Q1) | Mới | X11, O1–O3, §5.3 |
| Manifest Bible chỉ kiểm lúc bấm, gây `409` bất ngờ | Kiểm thêm `MANIFEST_IN_SYNC` ở truy vấn sẵn sàng | Đổi | D2, §5.3 |
| Không có chỗ ghi ý đồ cốt truyện qua nhiều chương | Lớp cốt truyện: StoryArc, PlotThread, StoryFact; Writer sở hữu | Mới | Q61, §7 |
| Producer không được báo khi kịch bản gửi duyệt | Báo khi `InReview`, nhắc sau N ngày | Mới | X9, §5.5 |
| Không nói về thứ tự chương | Lệch thứ tự: cảnh báo, bắt nhập lý do, Audit Log | Mới | WQ3, §5.4 |
| Gate 1 có thể qua mà không sinh được việc | Thêm điều kiện sinh được lưới việc | Đổi | X6 |
| Không giới hạn, không có mục tiêu số trang | Trần 100 trang, mục tiêu mặc định 20, cảnh báo khi lệch quá ±20% | Mới | PG-1..4, §14 |
| Góp ý kịch bản một chiều: không gắn phiên bản, người góp ý không được báo khi Writer đóng, không mở lại được, Producer góp ý ở màn này được màn kia không | Góp ý gắn phiên bản, báo người góp ý, *Mở lại* một lần, Producer và Editor góp ý ở mọi màn đọc; khi `Draft` góp ý trên bản gửi gần nhất; sau `Frozen` chỉ đọc | Mới | GY-1..7, §5.7 |
| `DraftPerStep` chạy song song luồng tay | Ẩn, API trả `400`; chế độ AI làm sau | Đổi | X12, X12a, §6 |
| Kiểm nhất quán chỉ đối chiếu Bible | Đọc thêm chương trước | Chờ chốt | Q62, §8 |
| Kịch bản Frozen vĩnh viễn | Giữ | Giữ | Q32 |

---

## 7. CF3 — Sản xuất và kiểm duyệt trang

**Mục tiêu.** Nhiều người làm song song theo trang; khi sửa thì chỉ sửa đúng khung và đúng lớp; không bỏ qua công đoạn.

**Người tham gia.** Producer, Editor, Artist, Letterer.

### 7.1 Quy trình công đoạn

Mỗi trang đi qua: **Pencil** (có cổng duyệt) → **Ink** → **Color** (chỉ trang màu), song song với **Letter** (cổng duyệt Final). Ink và Color nộp xong là tự duyệt. Khi mọi trang đã qua duyệt Final, ô **Duyệt cả chương** mở ra (Q42). Một ô chỉ bắt đầu được khi các công đoạn trước của trang đó đã duyệt (BR-19).

### 7.2 Gán việc

1. Gate 1 sinh lưới, mọi ô `Unassigned`. **Lần giao đầu luôn làm tay**: Producer hoặc Editor xem phương án gợi ý (chia dải trang sao cho số panel chưa xong của mỗi người cân nhau), sửa nếu cần, rồi giao lô.
2. Khi giao lô, BE kiểm: người nhận là thành viên đang hoạt động, đúng vai của công đoạn; mỗi ô chỉ nằm trong một lô; chương đang sản xuất và chưa khoá.
3. Sau khi một ô được duyệt, **R1** tự giao ô kế tiếp của cùng trang theo thứ tự: người đã làm trang ở công đoạn trước nếu đúng vai; người đúng vai ít panel chưa xong nhất; nếu không ai đúng vai thì người làm trang trước (BR-31); không còn ai thì để trống và báo Producer.
4. Đổi người (ASG-11): Producer đổi mọi ô; Editor chỉ đổi ô ở công đoạn mình duyệt và Producer được báo. Ô đang làm dở cần chọn lý do; lý do "khác" phải ghi chú bàn giao.
5. Producer gỡ người (ô về `Unassigned`); người làm rút bài đã nộp khi Editor chưa mở duyệt.
6. Người làm thấy mọi việc của mình ở màn Việc của tôi (`/my-work`), gom từ mọi Studio.

### 7.3 Nộp và duyệt

1. Artist nộp Pencil. Cổng nộp xét từng trang: có khung, thứ tự đọc hợp lệ, khung có vị trí và có ảnh. Thứ tự đọc do BE tự tính (Q54).
2. **R2** chuyển bài cho Editor. Editor duyệt, hoặc trả sửa: bắt buộc chọn khung, lớp Tranh hay Chữ và ghi nhận xét. Lỗi Tranh trả về ô Ink/Color, lỗi Chữ trả về ô Letter (Q35, Q41).
3. Người nhận phiếu sửa có thể Phản đối kèm lý do; phiếu vẫn mở.
4. Letterer đặt bóng thoại; bóng tràn chữ phải được xác nhận trước khi nộp. Editor duyệt Final trên ô Letter.
5. **R3** nhắc trước hạn 24 giờ và báo Owner khi quá hạn 24 giờ.
6. Editor hoặc Producer mở lại ô đã duyệt (phải có lý do). Các ô phía sau bị gắn cờ lỗi thời, phải xem lại ảnh hưởng trước khi khoá chương.

### 7.4 Duyệt cả chương

Quyết định Q59 (2026-12-10): sau khi duyệt hết trang, hệ thống mở ô Duyệt cả chương. Ô chưa có người thì Producer và Owner nhận thông báo một lần. **Producer giao ô này cho một Editor của Series, hoặc tự nhận.** Người duyệt đọc lại cả chương liền mạch ở tab Đọc chương: đạt thì xác nhận, chưa đạt thì trả sửa trang cụ thể (về lại vòng 7.3). Ô đã giao cho ai thì chỉ người đó xác nhận. Chưa xác nhận thì Gate 3 vẫn chặn vì lưới chưa duyệt hết.

**Trạng thái ô.** `Unassigned → Assigned → InProgress → Submitted → UnderReview → Approved`, nhánh `ReworkRequired` quay lại `InProgress`.

**Màn hình chính.** Lưới việc (Producer), Bàn vẽ (Artist), Bàn đặt chữ (Letterer), Duyệt chương (Editor), Việc của tôi (mọi vai).

**Cải tiến V3.**

| Vấn đề ở luồng cũ | Cải tiến V3 | Mức | Nguồn |
|---|---|---|---|
| Gỡ thành viên: ô dở về Chưa giao, nhưng phiếu sửa, ấn bản dịch, thiết kế Bible của người đó không ai thấy | Hộp xem trước 4 nhóm việc, giao tại chỗ hoặc gỡ ngay; thẻ *Việc chưa giao* cho Producer. Thu hồi quyền không chờ giao xong | Mới | UHC-P3, §12.1 |
| Trả sửa ô của người đã rời: phiếu sửa gắn cho người không còn trong Studio | Gợi ý người sửa, chọn người khác hoặc *Để Producer giao*; không gắn phiếu cho người đã rời | Mới | UHC-P2, §12.2 |
| Admin vô hiệu hoá tài khoản: việc dở không được báo | Việc dở về Chưa giao, hiện ở thẻ của từng Studio | Mới | UHC-P4, §12.1 |
| Thêm trang không giới hạn | Trần 100 trang mỗi chương | Mới | PG-2, §14 |
| Editor mở duyệt rồi bỏ đi, khoá treo | Tự nhả khoá sau N giờ | Chờ chốt | BR-41, UHC-S1 |
| Ô đã nộp chờ duyệt lâu | SLA hàng đợi Gate 2 | Chờ chốt | UHC-S2 |
| Phiếu sửa quá hạn không leo thang | Báo Editor mở phiếu và Producer | Chờ chốt | UHC-S5 |
| Luồng trang Q41, trả sửa theo panel và lớp, 4 mắt, R1–R3 | Giữ cho chế độ Thủ công; chế độ AI làm sau | Giữ | Q41, Q35, BR-06, BR-39, Q56 |

---

## 8. CF4 — Hậu kỳ, đa ngôn ngữ và phát hành

**Mục tiêu.** Chỉ phát hành từ một bản đã khoá, có dấu vân tay; phát hành đủ ba ngôn ngữ với giá do Publisher quyết định.

**Người tham gia.** Producer, Editor, Letterer, Publisher.

**Diễn biến chính.**

1. Producer kiểm tra trước rồi duyệt chương (**Gate 3**). Cổng chặn khi: chưa có trang, lưới chưa duyệt hết, còn phiếu sửa mở, còn lỗi nhất quán nghiêm trọng, còn cờ ảnh hưởng.
2. Qua cổng: chương chuyển `ChapterApproved`, hệ thống tạo `ChapterSnapshot` kèm `ManifestHash`, ấn bản tiếng Việt chuyển `Approved` (D5).
3. Producer tạo link xem thử gắn email người nhận, có hạn, có watermark chữ.
4. Producer bàn giao cho Publisher, chỉ một lần.
5. Producer mở ấn bản en và ja, giao Letterer chính và hạn, có thể chia trang cho nhiều Letterer. Bản dịch của một trang mở ngay khi Pencil trang đó được duyệt (Q41).
6. Letterer dịch và nộp từng trang; Editor duyệt trang rồi duyệt ấn bản; Producer nghiệm thu, hệ thống tạo snapshot theo ngôn ngữ.
7. Publisher đặt giá: Free hoặc 1.000–1.000.000đ (D4), rồi phát hành ngay hoặc hẹn giờ.
8. Producer xuất file PDF, CBZ (kèm ComicInfo cho truyện đọc phải sang trái), WEBTOON, JSON.

**Trạng thái ấn bản.** `Draft → InReview → EditorApproved → Approved → Published`.

**Mở lại chương.** Chỉ Producer, phải có lý do, và chỉ khi chương chưa phát hành.

**Màn hình chính.** tab Hậu kỳ của Sản xuất chương (Producer), Bàn dịch (Letterer), Duyệt bản dịch (Editor), Phát hành và Doanh thu (Publisher).

**Cải tiến V3.** CF4 gần như giữ nguyên.

| Vấn đề ở luồng cũ | Cải tiến V3 | Mức | Nguồn |
|---|---|---|---|
| Gate 3 chỉ kiểm có ít nhất 1 trang | Cảnh báo mềm khi số trang lệch quá ±20% mục tiêu | Mới | PG-4, §14 |
| Người dịch rời: ấn bản và trang dịch kẹt | Lệnh giao lại ấn bản và trang dịch | Chờ chốt | UHC-P6 |
| Hạn ấn bản dịch không nhắc | Thêm vào bộ quét nhắc hạn | Chờ chốt | UHC-S7 |
| Điều kiện Gate 3, snapshot, link xem thử, xuất file, bàn giao, đặt giá, phát hành | Giữ | Giữ | BR-28, BR-09, BR-16, D4, D5 |

---

## 9. CF5 — Độc giả, Ví và dòng tiền

**Mục tiêu.** Độc giả đọc được đúng phần mình có quyền; mọi đồng tiền vào đều khớp sổ hoặc có đường xử lý.

**Người tham gia.** Reader, Admin; Producer và Publisher chỉ xem.

**Diễn biến chính.**

1. Khách mở catalog, trang Series, trang đọc mà không cần đăng nhập. Ví, Thư viện, Hồ sơ cần đăng nhập; đăng nhập xong quay về đúng trang đang đọc.
2. Trang ngoài phần xem thử trả `403 CHAPTER_LOCKED` từ server. Ngôn ngữ chưa phát hành trả `404 EDITION_NOT_PUBLISHED`, không tự rơi về tiếng Việt (D9b).
3. Độc giả nạp Ví qua mã VietQR của **tài khoản nền tảng** (Q57). Đây là đường tiền duy nhất đi qua ngân hàng (Q58).
4. SePay gọi webhook. Khớp mã đơn, tài khoản và số tiền thì đơn tự duyệt, Ví được cộng. Không khớp (trả hai lần, sai tài khoản, thiếu tiền) thì lưu ca ngoại lệ; Admin xem và hoàn vào Ví kèm lý do và audit. Có đối soát SePay mỗi ngày.
5. Độc giả mở khoá chương bằng Ví. Giá đổi giữa chừng trả `409 PRICE_CHANGED`; mở trùng không trừ tiền lần hai. Quyền đọc gắn đúng ngôn ngữ.
6. Doanh thu ghi cho Studio sở hữu truyện. Producer và Publisher xem sổ giao dịch và doanh thu, xuất CSV. Nền tảng không tự chuyển tiền cho Studio.

**Trạng thái giao dịch.** `Pending → Approved`, hoặc `Rejected`, `Expired`.

**Màn hình chính.** Web: Catalog, Đọc truyện, Ví. Mobile: Khám phá, Đọc truyện, Ví, mở khoá chương. Admin: Thanh toán, Ca ngoại lệ, Đối soát, Doanh thu Studio.

**Điểm chạm V3.** Không đổi nghiệp vụ. Plan 31 nhóm 4 (M1–M10, vd đơn nạp `Pending` quá hạn) còn là đề xuất, chưa chốt.

---

## 10. Quy tắc xuyên suốt

### 10.1 Phiên bản và truy vết

| Cơ chế | Ở đâu | Bảo đảm gì |
|---|---|---|
| Chỉ ghi thêm | `EnforceAppendOnly()` trong `SaveChanges` chặn sửa/xoá `ScriptVersion`, `AssetReference`, `ChapterSnapshot`, `SubmittedScriptManifest`, `AuditLog`, `BibleRevisionEvent`, `ConsistencyFindingEvent` | Lịch sử không bị sửa (BR-01, BR-18) |
| Lưu file theo nội dung | `Asset` khoá theo (Studio, SHA-256); server tự tính lại hash, lệch thì trả 400 | Không trùng file, biết chính xác file nào đã dùng (BR-04) |
| Event canvas | Marten, một stream cho mỗi trang | Dựng lại được trạng thái bóng thoại và phần tử |
| Snapshot | `ChapterSnapshot` + `ManifestHash` ở Gate 3 và khi nghiệm thu ấn bản | File phát hành truy được về đúng bản đã duyệt |
| Khôi phục | Kịch bản, tranh, canvas đều tạo bản mới n+1 | Không ghi đè quá khứ (BR-08) |
| Lần nộp | Mỗi lần nộp lưu ảnh, bố cục, phiên bản canvas, bản kịch bản đã khoá; bài cũ chuyển `Superseded` | Biết Editor đã duyệt đúng cái gì |
| AI | Lưu provider, model, phiên bản prompt và quyết định của người dùng | Truy được nội dung nào do AI gợi ý (BR-02) |

### 10.2 Bảo mật

- Kiểm thành viên và vai ở BE theo Studio/Series lấy từ route; handler kiểm đối tượng con thuộc đúng đối tượng cha (chặn IDOR).
- URL không chứa id người dùng; dùng `api/me/...` (TASK-63).
- Đăng nhập bằng cookie phiên; Studio có chính sách phiên do Admin đặt.
- Tài khoản ngân hàng nền tảng chỉ Admin xem và đổi, bắt buộc 2FA, có audit.

### 10.3 AI

- Ba tuyến Chữ, Ảnh, Dịch; lỗi tuyến chính thì chuyển dự phòng. Chưa có tuyến trả `503 AI_NOT_CONFIGURED`; cả hai lỗi trả `AI_PROVIDERS_UNAVAILABLE`; tuyến tắt trả `403 AI_DISABLED`.
- AI viết kịch bản và dịch dùng ngữ cảnh Bible. Kiểm tra nhất quán chỉ đối chiếu Bible (Q56).
- AI sinh ảnh đang ẩn khỏi mọi màn hình web.

### 10.4 Đề xuất và quyết định AI

**Nguyên tắc: AI chỉ đề xuất, người quyết định** (BR-02, BR-10). Không đề xuất nào tự ghi vào kịch bản, bóng thoại hay Series khi chưa có người chấp nhận, và chấp nhận không bao giờ đổi công đoạn hay duyệt chương.

Mỗi lần gọi AI để lại ba lớp hồ sơ:

| Lớp | Bảng | Ghi gì |
|---|---|---|
| Lần chạy và từng bước | `AiWorkflowRun`, `AiAgentStep` | Agent, provider, model, phiên bản prompt, tham số, đầu vào, đầu ra, số token, số lần sửa định dạng, lỗi |
| Đề xuất | `AiSuggestion` | Loại đề xuất, nội dung và hash nội dung, chương, phiên bản chương lúc AI chạy, bản kịch bản gốc, các bản Bible đã dùng làm ngữ cảnh, có lỗi nhất quán chặn hay không |
| Quyết định | `AiSuggestionDecision` | Ai quyết định, lúc nào, Chấp nhận / Từ chối / Yêu cầu sửa, lý do, phiên bản chương người đó đã thấy, bản nội dung mới tạo ra khi chấp nhận |

**Các loại đề xuất đang dùng.** Viết hoặc viết lại kịch bản, viết lại một dòng thoại, chèn một dòng mới, rút gọn chữ trong bóng thoại, tóm tắt và thể loại Series cho Publisher, hồ sơ nháp cho mục Bible, gợi ý giữ hay làm lại các ô bị ảnh hưởng khi sửa kịch bản. Các loại gắn với ảnh (bố cục, prompt ảnh, thumbnail) còn trong code nhưng màn hình đã ẩn.

**Khi người dùng bấm Chấp nhận** (`POST /api/series/{s}/ai/suggestions/{id}/accept`), BE kiểm lại như khi người đó tự sửa tay:

1. Chương không ở trạng thái chỉ đọc (đã duyệt hoặc đã khoá).
2. Đề xuất không còn lỗi nhất quán chặn; nếu còn, chỉ được Từ chối hoặc Yêu cầu sửa.
3. Phiên bản chương và bản kịch bản chưa đổi kể từ lúc AI chạy; đổi rồi thì trả `409`, người dùng phải chạy lại AI.
4. Người bấm có quyền sửa phần đó: Writer được giao và kịch bản chưa `Frozen`; Letterer theo đúng luật sửa chữ của mình; Producer với gợi ý ô bị ảnh hưởng.

Qua đủ bốn điều kiện, BE ghi trong **một transaction**: bản nội dung mới (`ContentRevision`, với kịch bản thêm một `ScriptVersion`), bản ghi quyết định và trạng thái mới của đề xuất. Từ chối và Yêu cầu sửa chỉ ghi quyết định kèm lý do.

**Truy vết.** Báo cáo nguồn gốc của chương (`GET .../ai/chapters/{chapterId}/provenance`) cho biết dòng hoặc bản nào đến từ AI, model nào, ai chấp nhận. Lịch sử bản nội dung có so sánh hai bản (`.../revisions/compare`).

**Điểm còn yếu.** Bản ghi quyết định chỉ được bảo vệ bằng thuộc tính chỉ đọc trong Domain; nó chưa nằm trong `EnforceAppendOnly`, nên một đoạn code sau này lỡ sửa vẫn lưu được. Trường mức chỉnh sửa (`ModificationLevel`) luôn là "None" vì hiện chỉ áp dụng nguyên văn đề xuất.

### 10.5 Thông báo

Hệ thống báo khi được giao việc, đổi người, có bài chờ duyệt, bị trả sửa, sắp hết hạn, quá hạn. Thông báo dồn về chuông trên web và màn Việc của tôi.

---

## 11. Tình trạng hiện tại và điểm còn mở

Đã đối chiếu lại với code ngày 2026-12-10.

**Đã xong gần đây.**

- Gỡ hẳn Scene; dòng kịch bản gắn thẳng chương (Q55). Migration chưa chạy trên VM deploy.
- Một quy trình chung, xoá bốn bảng cấu hình theo Series (Q56).
- Chỉ còn tài khoản ngân hàng nền tảng; mở khoá chương và mua gói trừ Ví; ca ngoại lệ SePay có đường hoàn tiền (Q57, Q58).
- Gỡ kế hoạch chia việc lưu ở Gate 1 và chế độ chia theo Series (BE `efa112f8`).
- Xây lại cổng Admin: đối soát, dung lượng R2, doanh thu Studio (plan 26).
- Duyệt cả chương luôn bật; Producer giao cho Editor hoặc tự duyệt, có thông báo khi ô mở (Q59).

**Cải tiến V3 chưa code** (2026-12-16).

| Flow | Việc | Plan |
|---|---|---|
| CF2 | Writer tạo chương, Kho kịch bản, Gate 1 mới, ẩn `DraftPerStep`, số trang (STY-11..16) | [32](../note/plans/32_V3_STORYLINE_PLAN.md) |
| CF2 | Lớp cốt truyện (STY-00..10) | [32](../note/plans/32_V3_STORYLINE_PLAN.md) |
| CF3 | Hộp gỡ thành viên, trả sửa khi người nộp đã rời (UHC-07, UHC-08) | [31](../note/plans/31_V3_UNHAPPY_CASE_PLAN.md) |
| CF1, CF2, CF3 | Điều hướng Producer, popup Ê-kíp (RDS-09, RDS-12); refactor UI hiện có theo luồng V3, 6 đợt theo vai (§6 `RDS-V`) | [33](../note/plans/33_V3_UI_REDESIGN_PLAN.md) |

**Đã code V3** (2026-12-17): hợp tác Writer–Studio COL-01..05, COL-16 và phiên bản kịch bản VER-1..4, xem [plan 34](../note/plans/34_V3_MIGRATION_PLAN.md) §6.

**Còn mở.**

| # | Vấn đề | Ảnh hưởng | Đề xuất |
|---|---|---|---|
| 1 | Migration `EnableChapterReviewStage` (Q59) chưa chạy trên VM deploy | Series trên VM vẫn chưa có ô duyệt cả chương cho tới khi chạy migration | Chạy khi triển khai |
| 2 | ~~Gửi duyệt kịch bản chỉ cảnh báo Bible thiếu, chặn cứng ở Gate 1~~ | Đã chốt 2026-12-17: giữ cảnh báo, sửa spec (Q21-V3) | Xong |
| 3 | `EditionStatus.EditorApproved` (spec ghi `Reviewed`) | Lệch tên | Chốt một tên |
| 4 | Link xem thử 1–720 giờ (spec ghi tối đa 72 giờ) | Lệch BR-09 | Chốt một con số |
| 5 | Mỗi mục trả sửa một phiếu, không gộp theo khung | Lệch Q2/BR-39 | Chấp nhận hoặc thêm gộp |
| 6 | `AiSuggestionDecision` chưa nằm trong `EnforceAppendOnly`; hiện không có code nào sửa nó, chỉ dựa vào thuộc tính chỉ đọc (xem 10.4) | Lịch sử quyết định AI có thể bị sửa nếu sau này có code lỡ ghi đè | Thêm vào `EnforceAppendOnly` |
| 7 | `[Authorize(Roles="Publisher")]` còn ở `ChaptersController`, `PublisherController`, `PublisherMonetizationController` | Không phải lỗi quyền: `Program.cs` chỉ cấp claim "Publisher" khi người dùng là Publisher ở ít nhất một Studio, và phạm vi Studio vẫn do `RequireStudioPublisher` hoặc bộ lọc phạm vi Publisher kiểm. Chỉ là tên gây hiểu nhầm là vai hệ thống | Đổi sang một policy tên rõ (vd `StudioPublisher`) khi dọn code |
| 8 | Spec ghi Cloudflare là nhà cung cấp AI; code chỉ có Gemini, OpenAI | Lệch Q50 | Sửa spec |
| 9 | Spec ghi tải ảnh bằng pre-signed URL; code tải qua BE | Lệch sơ đồ storage | Sửa sơ đồ |
| 10 | Comment `GetAutoAssignPlanQuery` còn nhắc kế hoạch chia việc đã gỡ (ASG-10) | Đọc code dễ hiểu sai | Dọn comment |
| 11 | `SubmitScriptCommand` cũ trong `FreezeScriptCommands.cs` không route nào gọi | Code chết | Dọn |
| 12 | Ca ngoại lệ SePay phụ thuộc Admin xử lý tay | Độc giả chờ tiền nếu Admin không xem | Theo dõi số ca tồn |

---

## 12. Tài liệu liên quan

- Master Spec: [`../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md`](../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md) (nhật ký quyết định Q1–Q58, BR)
- Master Spec V3: [`../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md`](../V3/PANELFORGE_MASTER_SPECIFICATION_V3.md) (cải tiến CF2–CF4)
- Plan V3: [`30`](../note/plans/30_V3_MASTER_PLAN.md) tổng, [`31`](../note/plans/31_V3_UNHAPPY_CASE_PLAN.md) tình huống hỏng, [`32`](../note/plans/32_V3_STORYLINE_PLAN.md) cốt truyện và tiền kỳ, [`33`](../note/plans/33_V3_UI_REDESIGN_PLAN.md) giao diện
- Sơ đồ 5 flow: [`core-flows.html`](./core-flows.html)
- Sơ đồ tuần tự chi tiết (cách chia cũ): [`core-flows-sequence-diagrams.md`](./core-flows-sequence-diagrams.md)
- Kiến trúc mã nguồn: [`clean-architecture-structure.md`](./clean-architecture-structure.md)
- Lưu trữ: [`storage-architecture.md`](./storage-architecture.md)
- Triển khai: [`deployment-architecture.md`](./deployment-architecture.md)
- Máy trạng thái: [`../standards/`](../standards/)
- Kế hoạch triển khai: [`../note/PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md`](../note/PANELFORGE_V2_6_IMPLEMENTATION_PLAN.md)
