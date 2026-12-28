# ĐẶC TẢ TỔNG THỂ PANELFORGE V3 — LUỒNG WRITER VIẾT TRƯỚC, KHO KỊCH BẢN VÀ LỚP CỐT TRUYỆN

> **Ngày lập:** 2026-12-16. Gom các quyết định Kiên chốt tới ngày 2026-12-16.
> **Bản đối chiếu:** [Master Spec V2.6](../V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md), giữ nguyên, không sửa. **Phần nào V3 không viết lại thì theo V2.6.**
> **Plan:** [30](../note/plans/30_V3_MASTER_PLAN.md) (plan tổng V3) · [31](../note/plans/31_V3_UNHAPPY_CASE_PLAN.md) (tình huống hỏng) · [32](../note/plans/32_V3_STORYLINE_PLAN.md) (cốt truyện, Kho kịch bản) · [33](../note/plans/33_V3_UI_REDESIGN_PLAN.md) (thiết kế lại UI).
> **Nghiên cứu gốc:** `V3-Research/bao-cao/PanelForge_V3_Bao_Cao.html` mục 4–14 và `LUONG_SAN_XUAT_VA_QUY_UOC.md` (chỉ ở máy, ngoài repo).
> **Đo code trên:** BE `PanelForge_FA26SE251` nhánh `trungkien`; FE `panelforge-fe` nhánh `trungkien`. Code chưa làm theo V3.
> **Trạng thái:** Bản đặc tả. Mục có nhãn **[Chờ chốt]** chưa được Kiên quyết.

---

## 0. Cách đọc

**Nhãn**

| Nhãn | Nghĩa |
|---|---|
| **[V2.6]** | Giữ nguyên luật V2.6, ghi lại để đọc liền mạch |
| **[Đổi]** | Khác V2.6; bảng đối chiếu ở §9 |
| **[Mới]** | Chưa có trong V2.6 |
| **[Chờ chốt]** | Đề xuất, chưa quyết |

**Mã quyết định.** V3 giữ mã gốc nơi quyết định được chốt, không cấp số Q mới:
- `V3-D1..D8`: plan 30 §2.
- `Q61`–`Q63`: plan 30 §3.
- `X1..X12`, `WQ1..WQ7`, `O1..O9`: báo cáo V3 mục 13, 14.
- `N1..N7`, `A1..A7`, `B1..B5`, `T1..T6`: quy ước số lượng, thời gian, báo cáo V3 mục 10.
- `L1..L13`: luật tuyến truyện.

Báo cáo có hai nhóm cùng tên `A1`, `A2`, `A3`, `A4`, `A6`. Spec này viết nhóm quy ước arc là `A1..A7`. Nhóm quyết định ở mục 11 của báo cáo (về dấu mốc tuyến) viết là `§11-A1`, `§11-A2`, `§11-A3`, `§11-A4`, `§11-A6`.

Plan 30 §6 dùng `Q64`–`Q66` cho câu hỏi về lịch làm V3, nên spec này không dùng các số đó.

---

## 1. Phạm vi V3

V3 có ba trụ (V3-D1..D5):

| Trụ | Nội dung | Trong spec này |
|---|---|---|
| **Cốt truyện và luồng tiền kỳ** | Writer viết trước nhiều chương; Kho kịch bản; Producer chọn chương; arc nhiều chương; tuyến truyện; trạng thái nhân vật theo chương; AI đối chiếu chương trước | Viết đủ ở §3–§8 |
| **Tình huống hỏng** | Việc treo, quá hạn, đổi người giữa chừng, sửa chồng, lỗi tiền. Hệ thống báo và gợi ý, người quyết (V3-D2) | Mới viết phần gỡ thành viên và trả sửa khi người làm đã rời (§12). Phần còn lại theo plan 31 |
| **Thiết kế lại UI** | Bản sắc mới, làm lại mọi màn (V3-D5) | Mới viết điều hướng Producer (§13). Phần còn lại theo plan 33 |

**Trọng tâm từ 2026-12-18 (SCP-1).** Làm trước: kịch bản của Writer (§5, §15.3) và đưa truyện vào Studio (§15). Luồng tiền (nạp, Ví, đối soát SePay, hoàn tiền) và Reader giữ nguyên phần đang chạy, không thêm tính năng hay job quét mới; chỉ sửa khi lỗi chặn demo hoặc làm sai tiền. Phần còn lại của plan 31 làm sau.

Phần sau Gate 1 (giao việc, vẽ, chèn chữ, Gate 2, Gate 3, ấn bản ngôn ngữ, phát hành, Ví, xuất gói) giữ như V2.6, trừ: chế độ sản xuất AI (§6); đổi người giữa chừng (§12); trần 100 trang và cảnh báo số trang ở Gate 3 (§14).

**Theo Core Flow** ([SYSTEM_OVERVIEW_BY_CORE_FLOWS](../architecture/SYSTEM_OVERVIEW_BY_CORE_FLOWS.md), giữ 5 CF, trọng tâm CF2–CF4): CF2 Tiền kỳ: §5–§8, §14; CF3 Sản xuất trang: §12, §14 (PG-2); CF4 Hậu kỳ & phát hành: §14 (PG-4); CF1: §13 và hộp tạo Series (X12); CF5: không đổi.

---

## 2. Nhật ký quyết định V3

| Mã | Ngày chốt | Quyết định | So với V2.6 |
|---|---|---|---|
| V3-D3 | 2026-12-14 | Phạm vi cốt truyện gồm: arc nhiều chương, tuyến truyện mở và đóng, trạng thái nhân vật theo chương, AI kiểm mâu thuẫn | [Mới] |
| V3-D4, Q61 | 2026-12-15 | Lớp cốt truyện (arc, tuyến, trạng thái nhân vật, tóm tắt chương) là dữ liệu riêng. Writer sở hữu. Editor, Producer góp ý và sửa nội dung. Artist, Letterer đọc và góp ý. Publisher đọc. Kịch bản và Series Bible giữ luật V2.6 | [Mới]. Không đổi BR-07, BR-37, Q19, Q20 |
| STY-Q2 | 2026-12-15 | Chỉ Writer đổi trạng thái tuyến (Resolved, Abandoned, mở lại) và đóng, mở lại arc | [Mới] |
| STY-Q3 | 2026-12-15 | `StoryFact` tạo và sửa được sau Gate 1, vì nằm ngoài `SubmittedScriptManifest` | [Mới]. Không đổi Q32 |
| V3-D8 | 2026-12-15 | `ChapterBeat` không giới hạn số lượng; Khởi, Thừa, Chuyển, Hợp chỉ là nhãn gợi ý; kết treo là cờ `IsCliffhanger`. Làm ở pha mở rộng | [Mới] |
| §11-A1 | 2026-12-15 | `PlotThreadBeat` chỉ thêm. Sửa dấu mốc ghi sai bằng rút lại (`RetractedAt`, `RetractedReason`) | [Mới] |
| §11-A2 | 2026-12-15 | Ghi nhầm P thì rút lại, tuyến về Open. Cú lật thì mở lại tuyến, lý do bắt buộc | [Mới] |
| §11-A3 | 2026-12-15 | Dấu mốc R dùng được cho mọi loại tuyến; bỏ luật L8 | [Mới] |
| §11-A4 | 2026-12-15 | L12 chỉ áp cho tuyến Open chưa đặt chương trả dự kiến; mặc định 10 chương, đặt theo Series; mức Info | [Mới] |
| §11-A6 | 2026-12-15 | L13 mức Warning, buộc xử lý từng tuyến đến hạn khi đóng arc. `PlotThread` không có cột `ArcId` | [Mới] |
| N1–N7, A1–A7, B1–B5, T1–T6 | 2026-12-15 | Quy ước số lượng, thời gian (§7.7) | [Mới] |
| X1, WQ1 | 2026-12-16 | Writer giữ việc Kịch bản ở Series (SWS-D2) và Producer đều tạo được chương. Writer xoá cứng được chương trống do mình tạo, chưa qua Gate 1 | Khớp V2.6 §Module 1 mục 2. Code hiện chỉ cho Producer |
| X3, WQ2 | 2026-12-16 | Arc chuyển `Planned → Active` khi chương đầu tiên của arc qua Gate 1. Thay A1 cũ (khi lưu kịch bản đầu tiên) | [Mới] |
| O1 | 2026-12-16 | Kho kịch bản là một góc nhìn, không phải thực thể mới: dựng từ truy vấn sẵn sàng chương, chạy theo lô cho cả Series | [Mới] |
| O2, X5 | 2026-12-16 | Truy vấn sẵn sàng thêm mục `MANIFEST_IN_SYNC`, dùng lại `SubmittedScriptManifestBuilder` | [Đổi]: Gate 1 đã so manifest (D2), nay báo sớm ở truy vấn sẵn sàng |
| O3 | 2026-12-16 | Kho chia ba tầng: Sẵn sàng, Chờ Bible, Cần Writer. Chỉ tầng Sẵn sàng bật được Gate 1 | [Mới] |
| X6 | 2026-12-16 | Ghi đủ điều kiện Gate 1 theo code: chương có trang, Series có công đoạn Artist đang bật | [Đổi]: V2.6 chỉ nêu bản gửi, manifest, Bible Canon |
| WQ3 | 2026-12-16 | Chọn chương lệch thứ tự: cảnh báo, bắt nhập lý do, ghi Audit Log; không chặn | [Mới] |
| WQ4 | 2026-12-16 | Góp ý mở chỉ cảnh báo trong hộp thoại Gate 1, không chặn | [V2.6] BR-37, Q33 |
| X9, WQ5 | 2026-12-16 | Báo Producer khi kịch bản chuyển `InReview`, gộp 5 phút. Nhắc khi chương nằm trong kho quá N ngày mà chương liền trước đã `InProduction`; N mặc định 7, đặt theo Series (`Series.PoolReminderDays`) trên tab Kho kịch bản, 0 là tắt. Bỏ O9 | [Mới] |
| WQ6 | 2026-12-16 | "Chương hiện tại" của luật tuyến là chương hiện tại liên tục (§7.7 N4). Thay N4 cũ | [Mới] |
| X7 | 2026-12-16 | Giữ Q32: kịch bản Frozen tại Gate 1 không mở khoá. Mở khoá và khoá lại để Future Work | [V2.6] |
| X11 | 2026-12-16 | Thêm tab "Kho kịch bản" trong Series, không thêm mục sidebar | [Mới] |
| Hai chế độ | 2026-12-16 | Producer chọn chế độ sản xuất cho từng Series. *Thủ công* là mặc định, giữ luồng V2.6 (Q41). *AI* làm sau theo §6.2, thay Q45 ý (3), (5), (6) | [Đổi] |
| X8 | 2026-12-16 | Chỉ áp cho chế độ AI: không có cổng duyệt riêng cho bản phác; sửa bố cục trước Gate 2 bằng Self-Rollback, nhánh chữ chuyển `NeedsVerify` | Chế độ Thủ công giữ Q41 |
| X12 | 2026-12-16 | Ẩn `DraftPerStep` khỏi hộp tạo Series và hộp Bắt đầu sản xuất (màn Cài đặt Series đã bỏ từ Q56). `CreateSeriesCommand`, `UpdateSeriesCommand` trả `400` khi nhận `DraftPerStep`; không kiểm trong `Series.SetAiImageLevel`. Code luồng Q45 đánh dấu deprecated, chưa xoá | [Đổi] Q45 |
| X12a | 2026-12-16 | Series đang ở `DraftPerStep` giữ nguyên tới khi xong các chương đang chạy | [Mới] |
| UHC-P3 | 2026-12-16 | Gỡ thành viên khỏi Studio không bị chặn vì việc dở: thu hồi quyền ngay, hộp thoại xem trước cho giao lại tại chỗ, phần chưa giao về Chưa giao và hiện ở thẻ "Việc chưa giao" (§12.1). Không chọn cách chặn xoá bắt giao hết | [Mới]. Giữ hành vi tự về Unassigned của code, thêm bước xem trước |
| UHC-P2 | 2026-12-16 | Yêu cầu sửa ô mà người nộp đã rời: giữ nguyên nhận xét, gợi ý người nhận, cho chọn "Để Producer giao" (§12.2). Không chặn cứng Editor | [Mới]. Thay hướng "chặn và đưa nút Giao lại rồi trả sửa" của plan 31 |
| UIP-1 | 2026-12-16 | Điều hướng Producer giữ 4 cấp, không gộp 2 ngữ cảnh; thêm tab Kho kịch bản và Cốt truyện ở cấp Series; 1 Studio thì vào thẳng (§13). Chốt lại 2026-12-16 sau mock: thanh tiêu đề Series chỉ 3 tab Tổng quan · Kho kịch bản · Cốt truyện; Series Bible, Doanh thu giữ ở sidebar; Phát hành chỉ Publisher | [Đổi]. Theo RDS-Q4 |
| UIP-2 | 2026-12-16 | Ê-kíp Series thành popup từ thanh tiêu đề (§13). ~~Vai Series độc lập (D10), chọn sẵn vai Studio~~: thay bởi SWS-D2, popup nay là hộp *Phân việc* | [Đổi] |
| UIP-3 | 2026-12-16 | Không làm cờ At Risk, chia việc 1 chạm, người phụ trách mặc định theo công đoạn ở V3 | [Mới] |
| PG-1..4 | 2026-12-16 | Số trang chương: sàn 1 (đã có), trần 100, mục tiêu mặc định 20, cảnh báo mềm khi lệch quá ±20% ở Gate 1 và Gate 3 (§14) | [Mới]. PG-1 giữ BR-28 |
| V-Q1 | 2026-12-16 | Tab Kho kịch bản hiện cho Producer, Writer, Editor của Series. Cùng một danh sách, nút theo vai (§5.3). Writer xem và tác động qua vòng đời kịch bản (gửi, rút, gửi lại), không thấy nút Gate 1 | [Mới] |
| MK-1..9 | 2026-12-16 | Chốt từ mock hai vai: khối *Kịch bản ngoài kho* cho Writer; lý do ở tầng Sẵn sàng; ai thấy N; nhắc lại khi đổi N; một nhãn *Gửi duyệt*; góp ý trước khi khoá; báo Writer khi có góp ý; lệch thứ tự so số thập phân; thiếu Artist, Letterer chỉ cảnh báo (§5.3–§5.5) | [Mới]. MK-8 đổi WQ3, MK-9 thay `PIPELINE_STAGE_READY` [Chờ chốt] |
| GY-1..7 | 2026-12-16 | Góp ý kịch bản: khi `Draft` góp ý trên bản gửi gần nhất; gắn `ScriptVersionId`; báo người góp ý khi đóng; *Mở lại* một lần kèm lý do; Producer, Editor góp ý ở mọi màn đọc; sau `Frozen` chỉ đọc; nút ở Kho mở màn đọc bản đã gửi (§5.7) | [Mới]. Bổ sung Q33, BR-37 |
| MIG-Q1..Q3 | 2026-12-16 | Bảng Liên kết: tầng Toàn Series là chế độ xem trong tab Cốt truyện, tầng Storyboard chương mở từ màn soạn; không thêm tab Series. Cỡ cảnh của khung để sau (`Panel.ShotType` khi làm). Màn soạn chế độ Theo khung không sửa tại chỗ, *Sửa khung* chuyển sang trình soạn văn bản đúng dòng (plan 34) | [Mới]. Giữ §13 |
| COL-Q1 | 2026-12-17 | Mở lại MIG-Q5: Writer được tạo Series trong không gian cá nhân rồi đề nghị hợp tác với một Studio (§15). Producer vẫn tạo Series trong Studio như cũ | [Mới]. Mở rộng MIG-Q5, D10 |
| COL-Q2 | 2026-12-17 | Một nguyên tác chỉ hợp tác với 1 Studio tại một thời điểm. Khi Studio chấp nhận, Series sản xuất thuộc Studio, không rút về; hình ảnh do Studio làm thuộc Studio | [Mới] |
| COL-Q3 | 2026-12-17 | Writer sửa tên, mô tả, bìa của Series mình là tác giả gốc (cá nhân hoặc `CoProduced`), không sửa Series do Producer tạo (COL-16) | [Mới] |
| Q21-V3 | 2026-12-17 | Gửi duyệt kịch bản không chặn khi còn mục Bible nháp chưa định nghĩa, chỉ cảnh báo kèm danh sách; Gate 1 chặn cứng như cũ. Sửa spec theo code, thay Q21(1) của V2.6 (§5.2) | [Đổi] |
| SCP-1 | 2026-12-18 | Thu phạm vi luồng tiền và Reader, làm đơn giản: giữ phần đang chạy, không làm thêm. Trọng tâm là kịch bản của Writer và việc đưa truyện vào Studio (§1, §15) | [Đổi] |
| UHC-Q1 | 2026-12-18 | Trang đang chờ duyệt (ô Submitted hoặc UnderReview) chặn ghi canvas và panel với mọi vai, kể cả Producer, Writer, Editor. Muốn sửa thì trả trang về trước (plan 31 UHC-C1) | [Mới]. Mở rộng `WorkScopeGuard` |
| UHC-Q2 | 2026-12-18 | Mở luồng đề xuất sửa kịch bản sau Gate 1: Writer đề xuất, Producer duyệt, ô bị ảnh hưởng gắn đầu vào đã cũ (plan 31 UHC-C4). Làm sau cùng của TASK-88 | [Đổi] Q32 khi làm |
| Q62-hoãn | 2026-12-18 | Chưa làm phần AI kiểm nhất quán đọc chương trước (TASK-89.7). Q62 vẫn chờ chốt, luật Q56(6) giữ nguyên | Không đổi |
| COL-Q4 | 2026-12-26 | Kiên chốt A+ ([plan 40](../note/plans/40_WRITER_SOLO_VS_CONTRIBUTOR_FLOW.md) §6): vai vẫn theo workspace, không lưu nghề trên tài khoản. *Viết riêng* có ở màn chọn khởi đầu sau đăng ký, ở thanh đầu trang khu Độc giả (*Bàn viết*) và ở danh sách workspace; không chặn theo vai (COL-20). Artist, Letterer vào Studio qua lời mời. Chủ không gian viết riêng không còn là Độc giả | [Đổi] D11 |
| SWS-D1 | 2026-12-26 | Studio chỉ còn vai cấp tổ chức: `Producer`, `Publisher`, `Member`. Mời vào Studio chỉ cần email, không chọn vai nghề ([plan 41](../note/plans/41_SERIES_WORK_SLOTS_PLAN.md)) | [Đổi] D10 |
| SWS-D2 | 2026-12-26 | Bỏ bảng `series_members`. Quyền trong Series tính từ việc người đó giữ: khe mặc định `series_work_slots(series_id, user_id, work_type)` và việc đã giao ở chương, trang, panel. Ai được giao việc thì tự vào Series | [Đổi]. Thay D10 |
| SWS-D3 | 2026-12-26 | Loại việc (`WorkType`): `Script`, `Artwork`, `Lettering`, `Translation`, `Review` (gồm việc của Editor). Không có `Publish` | [Mới]. SWS-D10 thêm `Translation` |
| SWS-D4 | 2026-12-26 | Chặn xung đột theo cả Series: đang giữ Vẽ, Chữ, Dịch thì không nhận Duyệt, và ngược lại. API trả `409 WORK_CONFLICT`, UI làm mờ người đó kèm lý do | [Mới] |
| SWS-D5 | 2026-12-26 | ~~Đã nhận Duyệt ở Series thì từ đó không nhận việc sản xuất ở Series đó.~~ Thay bởi SWS-D14, SWS-D15 (2026-12-27). Code hiện vẫn chạy luật này: dòng `Review` trong `series_work_slots` không xoá, là dấu đã từng Duyệt | [Mới] |
| SWS-D6 | 2026-12-26 | Kịch bản kiêm được Vẽ, Chữ và Duyệt | [Mới] |
| SWS-D7 | 2026-12-26 | Khác Series thì kiêm thoải mái | [Mới] |
| SWS-D8 | 2026-12-26 | Giữ chốt `403` của BR-06 lúc bấm duyệt (không duyệt bài mình nộp). SWS-D4 là lớp chặn lúc giao việc. Hai lớp cùng có | [V2.6] BR-06 |
| SWS-D9 | 2026-12-26 | Kịch bản chỉ Producer duyệt (Gate 1). Khe `Review` không gồm duyệt kịch bản, nên người giữ `Review` vẫn nhận `Script` | [V2.6] Q33 |
| SWS-D10 | 2026-12-26 | Thêm `Translation` cho người dịch. `Translation` thuộc nhóm sản xuất, loại trừ với `Review`. Duyệt bản dịch và khoá Canon Bible tính là `Review` | [Mới] |
| SWS-D11 | 2026-12-26 | Người làm Vẽ, Chữ, Dịch hết việc mở ở Series thì nhận được `Review` nếu Producer giao. Chốt `403` vẫn chặn duyệt bài của chính họ | [Mới] |
| SWS-D12 | 2026-12-26 | ~~Hết việc ở Series vẫn xem, xem lịch sử và góp ý được.~~ Thao tác ghi đòi việc đang giữ. Phần xem và góp ý thay bởi SWS-D16 (2026-12-27). Code hiện cho xem và góp ý theo mọi dòng khe từng có | [Mới] |
| SWS-D13 | 2026-12-27 | Series AI: người giữ Duyệt không dịch, vì Dịch là việc sản xuất. Producer giao bản dịch cho người khác, thường là Letterer | [Đổi] plan 19 §6.7 |
| SWS-D14 | 2026-12-27 | Khoá Duyệt tính theo việc duyệt thật: chỉ được gán khe `Review` rồi gỡ thì không bị `REVIEWER_LOCKED`. Thay SWS-D5. **Chưa làm** (plan 43 đợt B) | [Mới] |
| SWS-D15 | 2026-12-27 | Phạm vi khoá Duyệt chọn theo Series (`Series.ReviewerLockPolicy`: `SeriesScoped` mặc định, hoặc `ChapterScoped`). Cần migration. **Chưa làm** (plan 43 đợt B) | [Mới] |
| SWS-D16 | 2026-12-27 | Thành viên Active vai `Member` hoặc `Producer` xem và góp ý được mọi Series của Studio, kể cả chưa từng giữ việc. Ghi vẫn đòi việc đang giữ. **Chưa làm** | [Mới] |
| SWS-D17 | 2026-12-27 | Ngưỡng nhắc việc theo nhịp ra chương (`Series.SlaPreset`: `Weekly`, `BiWeekly`, `Monthly` mặc định). Trả lời UHC-Q4. Cần migration. **Chưa làm** (plan 43 đợt B) | [Mới] |

**Chưa chốt:** Q62 (hoãn, chưa làm), Q63 (trừ phần gỡ thành viên, đã chốt qua UHC-P3) và UHC-Q3 (ghi lại, hỏi sau, chưa làm), UHC-Q4 (đã chốt qua SWS-D17, chưa làm; tới khi làm vẫn dùng ngưỡng cố định của plan 31), WQ7, WF3 và các mục ở §10.

---

## 3. Vai trò và quyền

Ma trận dưới đây chỉ ghi các hành động V3 thêm hoặc đổi. Hành động khác theo V2.6 §5.1.

| Hành động | Producer | Writer | Editor | Artist | Letterer | Publisher |
|---|---|---|---|---|---|---|
| Tạo chương (X1) | ✅ | ✅ (giữ việc Kịch bản) | ❌ | ❌ | ❌ | ❌ |
| Đặt và sửa số chương khi `PreProduction` (D9a: cảnh báo, liệt kê tuyến trỏ số cũ theo N2) | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Xoá cứng chương trống, chưa qua Gate 1 (D3) | ✅ | ✅ (chương do mình tạo) | ❌ | ❌ | ❌ | ❌ |
| Lưu trữ chương có dữ liệu (`Archived`, D3) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Xem tab Kho kịch bản (V-Q1) | ✅ | ✅ (giữ việc Kịch bản ở Series) | ✅ | ❌ | ❌ | ❌ |
| Rút chương khỏi Kho kịch bản (*Rút về bản thảo*, `InReview` → `Draft`) | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Bắt đầu sản xuất (Gate 1), chỉ ở tầng Sẵn sàng | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Đặt số ngày nhắc của Kho kịch bản (X9), ngay trên tab Kho kịch bản | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Chọn chế độ sản xuất của Series (`AiImageLevel`, không còn `DraftPerStep`) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Tạo, sửa nội dung lớp cốt truyện (Q61) | ✅ (có báo Writer) | ✅ (chủ) | ✅ (có báo Writer) | ❌ | ❌ | ❌ |
| Đổi trạng thái tuyến; đóng, mở lại arc (STY-Q2) | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Góp ý lớp cốt truyện (`StoryComment`) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Góp ý theo dòng kịch bản, khi kịch bản `Draft` hoặc `InReview`; `Frozen` thì không (MK-6). Khi `Draft` góp ý trên bản gửi gần nhất (GY-1, §5.7) | ✅ | ❌ (đóng góp ý) | ✅ | ❌ | ❌ | ❌ |
| Đọc lớp cốt truyện | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Triage finding cốt truyện (Writer đánh dấu "cố ý") | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| *Viết riêng*: tạo một không gian cá nhân và Series dạng chữ trong đó; người tạo giữ việc Kịch bản. Artist, Letterer không có màn soạn kịch bản trong Studio (COL-01, COL-Q1, COL-20) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Đề nghị hợp tác; rút khi còn `Pending` (COL-15) | ❌ | ✅ (chủ nguyên tác) | ❌ | ❌ | ❌ | ❌ |
| Đọc chương mẫu; Chấp nhận, Từ chối đề nghị (COL-02) | ✅ (Studio được đề nghị) | ❌ | ❌ | ❌ | ❌ | ❌ |
| *Gửi sang Studio* chương viết sau (COL-12) | ❌ | ✅ (chủ nguyên tác, hợp tác `Active`) | ❌ | ❌ | ❌ | ❌ |
| Sửa tên, mô tả Series (COL-16) | ✅ | ✅ (Series cá nhân, hoặc `CoProduced` mình là tác giả gốc) | ❌ | ❌ | ❌ | ❌ |
| Tải bìa Series (COL-16) | ✅ | ✅ (chỉ `CoProduced` mình là tác giả gốc; không gian cá nhân không tải ảnh) | ❌ | ❌ | ❌ | ❌ |
| Pipeline, Phân việc (khe mặc định), chế độ sản xuất của Series | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

Cột Writer, Editor, Artist, Letterer nghĩa là người giữ việc `Script`, `Review`, `Artwork`, `Lettering` (hoặc `Translation`) trong Series đó (SWS-D2). Studio chỉ có vai `Producer`, `Publisher`, `Member` (SWS-D1).

Backend kiểm mọi quyền qua `RequireWorkspaceRole`: vai nghề trên attribute được đối chiếu với việc người đó giữ (`SeriesCapabilities`). Giao việc đi qua `WorkConflictValidator` (SWS-D4, `409 WORK_CONFLICT`). Frontend chỉ phản chiếu (V2.6 §3 nguyên tắc 3).

---

## 4. Luồng đầu cuối

### 4.1. Sơ đồ

Bước 6 và 7 vẽ theo chế độ Thủ công. Chế độ AI ở §6.2.

```mermaid
flowchart TD
  S0["0 · Producer mở Series<br/>chiều đọc, ê-kíp"]
  subgraph PRE["Tiền kỳ, chạy liên tục, không giao việc"]
    direction TB
    W1["1 · Writer: tiền đề, arc Planned,<br/>chương PreProduction, beat,<br/>tuyến (dấu mốc S)"]
    W2["3 · Writer: kịch bản nhiều chương<br/>Draft"]
    W3["Gửi duyệt → InReview<br/>chụp manifest Bible"]
    ED["Editor góp ý theo dòng<br/>tư vấn, không chặn"]
    B["2 · Series Bible<br/>Writer định nghĩa, Artist concept,<br/>Editor khoá Canon"]
    W1 --> W2 --> W3
    W3 -->|Rút về sửa| W2
    W3 --> ED
    W2 -. "mục nháp" .-> B
  end
  S0 --> W1
  W3 --> K["4 · Kho kịch bản<br/>Sẵn sàng · Chờ Bible · Cần Writer"]
  B --> K
  K -->|Cần Writer: manifest trôi,<br/>bản lưu lệch bản gửi| W2
  K --> P{"5 · Producer chọn chương<br/>chỉ tầng Sẵn sàng,<br/>lệch thứ tự phải có lý do"}
  P --> G1{"Gate 1<br/>Frozen, InProduction,<br/>khoá số chương, sinh việc"}
  G1 --> AS["6 · Producer giao trang"]
  AS --> PC1["Artist: Layout, Pencil"]
  PC1 --> GP{"Duyệt Pencil<br/>Q41"}
  GP -->|Trả sửa| PC1
  GP --> INK["Artist: Ink, Color"]
  GP --> LT["Letterer: bóng thoại"]
  INK --> CP["Ghép trang"]
  LT --> CP
  CP --> G2{"7 · Gate 2 · Duyệt Final<br/>Editor khác người vẽ,<br/>trả theo lớp"}
  G2 -->|Trả lớp Tranh| INK
  G2 -->|Trả lớp Chữ| LT
  AS -. "Chế độ AI, làm sau (§6.2)" .-> AIM["Bản phác + AI"]
  G2 -->|100% trang Approved| G3{"8 · Gate 3<br/>Producer khoá snapshot"}
  G3 --> PUB["Ấn bản, Publisher phát hành"]
  G1 -. "luật tuyến chạy trên chương Frozen,<br/>chương hiện tại liên tục" .-> TH["Tuyến, arc<br/>đóng arc theo A2, L13"]
  classDef gate fill:#fef3c7,stroke:#B45309,color:#78350f
  classDef v3 fill:#fff1e6,stroke:#EA580C,color:#7c2d12
  classDef ai fill:#f5f3ff,stroke:#6d28d9,color:#4c1d95
  class G1,G2,G3,GP gate
  class K,P v3
  class AIM ai
```

### 4.2. Từng giai đoạn

| # | Giai đoạn | Người làm | Vào khi | Ra khi | Nguồn |
|---|---|---|---|---|---|
| 0 | Thiết lập Series | Producer | Có Studio | Series có chiều đọc, ê-kíp, có Writer | [V2.6] |
| 1 | Cốt truyện | Writer; Editor, Producer góp ý và sửa có ghi revision | Ngay sau giai đoạn 0 | Không có điểm kết; chạy song song với 2, 3 suốt đời Series | [Đổi] X1, Q61 |
| 2 | Series Bible | Writer tạo, định nghĩa; Artist nộp concept; Editor khoá Canon | Kịch bản sinh mục nháp, hoặc Writer tạo | Mục `CanonLocked`; đổi thiết kế bằng thời kỳ mới | [V2.6] Q20, Q34, Q53 |
| 3 | Kịch bản | Writer; Editor góp ý | Chương `PreProduction` | Gửi duyệt: `InReview`, chụp `SubmittedScriptManifest` | [V2.6] Q15, Q21, D2, BR-37 |
| 4 | Kho kịch bản | Hệ thống tính, Producer xem | Kịch bản `InReview` | Chương lên tầng Sẵn sàng | [Mới] O1–O3 |
| 5 | Chọn chương, Gate 1 | Producer | Chương ở tầng Sẵn sàng | Kịch bản Frozen, chương `InProduction`, khoá số chương, sinh việc theo trang | [Đổi] X6, WQ3 |
| 6 | Sản xuất trang | Chế độ Thủ công: như V2.6. Chế độ AI: §6.2 | Có việc được giao | Trang đủ bài nộp tranh và chữ | [V2.6] Q41 |
| 7 | Gate 2, Duyệt Final | Editor khác người vẽ | Trang đủ bài nộp | 100% trang Approved; trả theo lớp và cấp panel | [V2.6] BR-06, BR-39 |
| 8 | Gate 3, phát hành | Producer, Publisher | 100% trang Approved | Snapshot khoá, ấn bản Published | [V2.6] |
| — | Tuyến và arc | Writer | Chương Frozen | Luật tuyến chạy theo chương hiện tại liên tục; arc đóng khi mọi chương Frozen và qua L13 | [Mới] WQ6, A2, L13 |

### 4.3. Thứ tự và song song

**Chạy song song:**
- Thiết kế Bible và viết kịch bản.
- Viết kịch bản nhiều chương cùng lúc, kể cả khi chương trước đang sản xuất.
- Ink và Lettering trên cùng trang sau Duyệt Pencil.
- Các trang khác nhau trong cùng chương.
- Các ấn bản ngôn ngữ sau Gate 3.

**Thứ tự khuyến nghị, hệ thống không chặn:**
1. Arc trước chương, chương trước beat.
2. Tạo mục Bible cho nhân vật chính trước khi viết, để tên người nói khớp ngay và không sinh mục nháp trùng.
3. Viết định nghĩa mục nháp ngay sau lần lưu sinh ra nó, để Artist có thời gian vẽ concept trước Gate 1.
4. Gắn dấu mốc tuyến trước khi gửi duyệt, để Editor đọc kịch bản cùng ý đồ cốt truyện.
5. Đóng góp ý trước Gate 1 (WQ4: chỉ cảnh báo).
6. Dời chương trả dự kiến ngay khi biết tuyến sẽ trả muộn.

Thứ tự hệ thống chặn ở §7.6.

---

## 5. Tiền kỳ: tạo chương, Kho kịch bản, Gate 1

### 5.1. Tạo chương [Đổi] X1

- Writer là thành viên Series và Producer đều tạo được chương qua `POST api/series/{id}/chapters`. Code hiện gắn `[RequireWorkspaceRole(Producer)]` (`ChaptersController.cs:73`); plan 32 STY-11 sửa.
- Chương mới ở `PreProduction`. Writer viết trước nhiều chương, không chờ Producer giao.
- Số chương là số thập phân (D9a). Đổi số khi `PreProduction` thì cảnh báo và liệt kê tuyến đang trỏ tới số cũ (N2), không tự sửa tuyến. Từ `InProduction` khoá số.
- Xoá cứng: chương trống, chưa qua Gate 1. Producer xoá mọi chương trống; Writer chỉ xoá chương do mình tạo. Chương có dữ liệu chỉ Producer lưu trữ (`Archived`). Chương từng phát hành không bao giờ xoá (D3).
- Chương thuộc 0..n arc (A6). Chương ngoài arc hiện ở nhóm "Ngoài arc".

### 5.2. Vòng đời kịch bản [V2.6]

Giữ nguyên V2.6 §Module 1 mục 4:
- `ScriptStatus` là `Draft ↔ InReview → Frozen`, không đi qua Assignment (Q15).
- Lưu tạo phiên bản bất biến có SHA-256.
- Gửi duyệt luôn thành công. Mục Bible nháp chưa định nghĩa mà chưa gắn cờ Quần chúng hiện thành cảnh báo kèm danh sách; Gate 1 mới chặn cứng (Q21-V3, thay Q21(1)).
- Gửi duyệt chụp `SubmittedScriptManifest`: phiên bản kịch bản và danh sách bản Bible đã phân giải (D2).
- Editor, Producer chỉ góp ý theo dòng; Writer đóng góp ý bằng *Đã sửa* hoặc *Giữ nguyên* (BR-37, Q33).
- Trong `InReview` Writer vẫn lưu tiếp; Editor chỉ thấy bản mới khi Writer gửi lại. Writer rút về `Draft` khi cần sửa lớn.

**Manifest trôi.** Chương kế thừa bản Bible từ chương trước cho tới khi Frozen (Q23). Khi Writer viết trước nhiều chương, đổi bản Bible ở chương 7 có thể làm chương 8 đã gửi duyệt kế thừa bản khác. Manifest của chương 8 khi đó lệch chuỗi kế thừa hiện hành. Gate 1 đã chặn trường hợp này bằng `409` (D2). V3 báo sớm ở Kho kịch bản qua `MANIFEST_IN_SYNC`.

### 5.3. Kho kịch bản [Mới] O1–O3, X11

**Vị trí:** tab "Kho kịch bản" ở cấp 3 (Series), trong dải tab Tổng quan · Kho kịch bản · Cốt truyện của thanh tiêu đề Series (§13, plan 33 RDS-V01). Không thêm mục sidebar.

**Dữ liệu:** chương có kịch bản `InReview`. Kho không phải thực thể mới. Kho dựng từ truy vấn sẵn sàng chương (`GetChapterReadinessQuery`) chạy theo lô cho cả Series.

**Mục kiểm bắt buộc:**

| Mã | Đạt khi | Có trong code |
|---|---|---|
| `SCRIPT_SUBMITTED` | Kịch bản `InReview` | Có |
| `SCRIPT_HASH_SYNCED` | Bản lưu mới nhất trùng bản đã gửi | Có |
| `MANIFEST_IN_SYNC` | Manifest lúc gửi trùng chuỗi kế thừa Bible hiện hành; so bằng `SubmittedScriptManifestBuilder` như Gate 1 | **Thêm mới** (STY-12) |
| `BIBLE_CANON_LOCKED` | Mọi bản Bible chương dùng, trừ mục Quần chúng, đã `CanonLocked` | Có |
| `CHAPTER_PAGES_READY` | Chương có ít nhất một trang (trang lấy từ cấu trúc kịch bản) | Có |
| `PIPELINE_STAGE_READY` | Pipeline của Series có công đoạn Artist đang bật. Từ Q56 mọi Series dùng chung quy trình nên mục này luôn đạt; MK-9 thay bằng cảnh báo Ê-kíp ở Gate 1 | Có |

**Ba tầng:**

| Tầng | Điều kiện | Người cần làm | Gate 1 |
|---|---|---|---|
| **Sẵn sàng** | Đạt mọi mục kiểm bắt buộc | Producer | Bật |
| **Chờ Bible** | Chỉ trượt `BIBLE_CANON_LOCKED` | Artist nộp concept, Editor khoá Canon | Tắt |
| **Cần Writer** | Trượt `SCRIPT_HASH_SYNCED`, `MANIFEST_IN_SYNC` hoặc `CHAPTER_PAGES_READY` | Writer gửi lại hoặc sửa kịch bản | Tắt |

Một chương trượt cả mục của Writer lẫn `BIBLE_CANON_LOCKED` thì xếp vào Cần Writer, vì gửi lại có thể đổi danh sách mục Bible.

~~`PIPELINE_STAGE_READY` hiện cảnh báo chung đầu kho và tắt mọi nút Gate 1.~~ Chốt 2026-12-16 (MK-9): không chặn, không thành tầng. Thay bằng cảnh báo mềm trong hộp Gate 1 khi Ê-kíp Series chưa có Artist hoặc Letterer (§5.4).

**Cột của mỗi dòng:**
- số chương và arc;
- ngày gửi;
- số góp ý mở;
- Bible x/y `CanonLocked`;
- lý do của tầng (ví dụ "Bản Haku đổi ở chương 7 sau lần gửi");
- lý do (MK-2): tầng Chờ Bible và Cần Writer ghi lý do trượt; tầng Sẵn sàng ghi cảnh báo lệch thứ tự, từ 3 chương trở lên thì gộp "Chương 5, Chương 6 và 4 chương khác"; không có cảnh báo thì ghi "Sẵn sàng";
- "x trên y trang" (PG-3);
- nút theo vai (bảng dưới).

**Ai thấy gì (V-Q1, chốt 2026-12-16).** Producer, Writer, Editor của Series dùng chung một danh sách. Nút trên mỗi dòng khác theo vai:

| Vai | Nút trên dòng | Ghi chú |
|---|---|---|
| Producer | *Bắt đầu sản xuất* (chỉ tầng Sẵn sàng), mở hộp thoại Gate 1 | Độc quyền chọn chương vào sản xuất, nhập lý do khi lệch thứ tự (WQ3) |
| Editor | *Góp ý kịch bản*, mở thẳng màn đọc kịch bản để góp ý theo dòng | Biết chương nào chờ khoá Canon |
| Writer | *Viết kịch bản*, *Rút về bản thảo* | Không thấy nút Gate 1; không chọn thứ tự, không giao việc |

Writer tác động kho qua vòng đời kịch bản, không có thao tác riêng của kho:
- *Gửi duyệt* (`Draft` → `InReview`) ở màn soạn: chương vào kho.
- *Rút về bản thảo* (`InReview` → `Draft`): chương rời kho.
- Sửa tiếp khi `InReview`: bản lưu lệch bản gửi, chương sang tầng Cần Writer (`SCRIPT_HASH_SYNCED`), Gate 1 trả `409` cho tới khi Writer gửi duyệt lại.

**Kho kịch bản khác màn soạn kịch bản.** Màn soạn ở cấp chương, mọi trạng thái kịch bản, tạo dữ liệu (`ScriptLine`, `ScriptVersion`, dấu mốc). Kho ở cấp Series, chỉ chương `InReview`, không tạo dữ liệu: chỉ là truy vấn sẵn sàng theo lô. Chương qua Gate 1 (`Frozen`) hoặc rút về `Draft` thì tự rời kho.

**Chốt thêm từ mock (MK-1, MK-3, 2026-12-16):**
- Writer có thêm khối thu gọn *Kịch bản ngoài kho* dưới danh sách kho: chương `Draft` và `Frozen` của Series, để viết tiếp mà không phải đổi tab. Vai khác không có khối này.
- Ô "Nhắc sau N ngày": Producer sửa được (0 là tắt). Writer, Editor thấy dạng chữ chỉ đọc, ví dụ "Nhắc Producer sau 7 ngày".

Nhãn: dùng *Viết kịch bản* cho Writer (sổ nhãn `writeScript`; *Mở kịch bản* là nhãn của vai khác). Nút Editor là *Góp ý kịch bản*, không dùng "&" trong nhãn (ux-microcopy).

### 5.4. Gate 1, Bắt đầu sản xuất [Đổi] X6, WQ3, WQ4

**Điều kiện chặn**, đủ theo code `StartChapterProductionCommand`:
1. Chương `PreProduction`, kịch bản `InReview`.
2. Bản Producer đang xem là bản gửi mới nhất; có bản mới thì `409` kèm "Có phiên bản mới vX" (Q26).
3. Bản lưu mới nhất trùng bản gửi.
4. Manifest khớp chuỗi kế thừa hiện hành; lệch thì `409` kèm danh sách thay đổi (D2).
5. Mọi bản Bible chương dùng, trừ mục Quần chúng, đã `CanonLocked` (BR-21, BR-35).
6. Chương có ít nhất một trang (PG-1, §14).
7. Sinh được lưới việc theo trang và công đoạn (chế độ Thủ công).

**Cảnh báo, không chặn**, hiện trong hộp thoại Gate 1:
- **Lệch thứ tự (WQ3, MK-8):** còn ít nhất một chương có `ChapterNumber` nhỏ hơn (so trực tiếp số thập phân, không chỉ số nguyên), không `Archived`, chưa `Frozen`. Ví dụ: mở 5.5 khi 5 đã `Frozen` thì không cảnh báo; mở 6 khi 5.5 chưa `Frozen` thì cảnh báo. Producer phải nhập lý do (tối đa 500 ký tự, T3). Lý do ghi vào Audit Log. Bản cũ chỉ xét số nguyên.
- **Ê-kíp thiếu người vẽ, đặt chữ (MK-9):** Ê-kíp Series chưa có Artist hoặc Letterer. vi: "Series chưa có Artist hoặc Letterer. Ô việc sinh ra sẽ ở trạng thái Chưa giao." en: "This series has no Artist or Letterer. New tasks will be unassigned." Vẫn cho bấm *Bắt đầu sản xuất*.
- **Góp ý mở (WQ4):** hiện số góp ý chưa đóng.
- **Số trang lệch mục tiêu (PG-4, §14):** ngoài ±20% của `TargetPageCount`. Không bắt nhập lý do.

**Kết quả:**
- Kịch bản `Frozen` vĩnh viễn (Q32).
- Chương `PreProduction → InProduction`, khoá số chương, khoá binding Bible.
- Sinh lưới việc (chế độ Thủ công).
- Báo Writer.
- Arc chứa chương chuyển `Active` nếu đang `Planned` (WQ2).

```mermaid
sequenceDiagram
  actor P as Producer
  participant UI as Web · Kho kịch bản
  participant API as ChaptersController
  participant H as StartChapterProductionHandler
  participant G as ChapterCastGate
  P->>UI: Bấm Bắt đầu sản xuất ở chương tầng Sẵn sàng
  UI-->>P: Cảnh báo lệch thứ tự, số góp ý mở
  P->>API: POST /chapters/{id}/start-production { version, reason? }
  API->>H: StartChapterProductionCommand
  H->>H: Bản gửi mới nhất? Bản lưu trùng bản gửi? Manifest khớp?
  H->>G: Mọi thực thể không phải Quần chúng đã CanonLocked?
  H->>H: Có trang? Lệch thứ tự thì có lý do?
  alt Không đạt
    H-->>P: 400 hoặc 409 kèm danh sách
  else Đạt
    H->>H: Frozen, khoá binding, InProduction, sinh việc
    H->>H: Audit Log (kèm lý do nếu lệch thứ tự), arc Planned → Active
    H-->>P: 200 OK
  end
```

Thiếu lý do khi lệch thứ tự thì trả `400`. Backend tự tính lệch thứ tự, không tin cờ từ frontend.

### 5.5. Thông báo [Mới] X9

| Sự kiện | Người nhận | Cách gửi |
|---|---|---|
| Kịch bản chuyển `InReview` (gửi hoặc gửi lại) | Producer của Series | Notification sẵn có, gộp theo chương trong 5 phút. Nút vẫn một nhãn *Gửi duyệt*; nội dung báo phân biệt "đã gửi duyệt" và "đã cập nhật bản gửi duyệt" (MK-5) |
| Editor hoặc Producer góp ý theo dòng (`ScriptComment`) | Writer của chương | Gộp theo chương trong 5 phút (MK-7). Code đã báo từng góp ý (`ScriptCommentFeatures.cs:110`, `ScriptCommentAdded`), chưa gộp |
| Chương ở kho quá N ngày, chương liền trước đã `InProduction` | Producer | Nhắc một lần mỗi chương mỗi lần vượt ngưỡng. N mặc định 7, 0 là tắt, lưu ở `Series.PoolReminderDays`. Nhãn trên kho luôn tính lại theo N hiện tại. Thông báo lưu mốc `RemindedAtThreshold` theo chương: chỉ gửi khi chương chưa được nhắc trong lần `InReview` này, hoặc khi Producer giảm N và chương vượt ngưỡng mới mà chưa được nhắc ở mức đó (MK-4). Producer đặt bằng ô "Nhắc sau N ngày" ngay trên tab Kho kịch bản, vì màn Cài đặt Series đã bỏ (Q56) |
| Gate 1 thành công | Writer | [V2.6] |

### 5.6. Sau Gate 1 [V2.6] X7

- Kịch bản không mở khoá (Q32). Sửa muộn đi theo V2.6 Module 4.
- `StoryFact`, `ChapterSummary`, tuyến và arc vẫn sửa được, vì nằm ngoài manifest (STY-Q3).
- Mở khoá, khoá lại kịch bản và cờ ảnh hưởng chữ, hình để Future Work.

### 5.7. Góp ý kịch bản giữa Writer, Editor, Producer [Mới] GY-1..7

Soát 2026-12-16 trên V2.6 (Q33, BR-37), spec này (MK-6, MK-7), BE `ScriptCommentFeatures.cs` và FE `ScriptEditorView.tsx`, `ScriptTab.tsx`, `SubmittedScriptPane.tsx`, `ScriptCommentCard.tsx`.

**Đã có, giữ như V2.6:**
- Editor, Producer góp ý theo dòng; Writer đóng bằng *Đã sửa* (`Fixed`) hoặc *Giữ nguyên* (`Kept`), kèm một câu phản hồi tuỳ chọn tối đa 500 ký tự.
- Người góp ý rút góp ý của mình (`Withdrawn`, không xoá cứng).
- Dòng bị xoá ở lần lưu sau thì góp ý thành *Dòng đã xoá*, không mất.
- Writer được báo khi có góp ý mới (`ScriptCommentAdded`); MK-7 thêm gộp 5 phút.
- Hộp Gate 1 hiện số góp ý còn mở, không chặn (WQ4).

**Chỗ hở và quyết định (chốt 2026-12-16 theo đề xuất):**

| Mã | Chỗ hở | Hiện trạng | Quyết định |
|---|---|---|---|
| GY-1 | MK-6 cho góp ý khi `Draft`, nhưng chưa nói người góp ý đọc bản nào | V2.6: Editor đọc **đúng bản đã gửi**. FE chỉ cho góp ý khi `InReview` và có bản đã gửi (`ScriptEditorView.tsx:1937`, `ScriptTab.tsx:161`). BE không kiểm trạng thái | Khi `Draft`: đọc và góp ý trên bản gửi gần nhất nếu có (chương đã gửi rồi rút về). Chương chưa gửi lần nào thì vai khác chưa đọc được. Không cho đọc bản Writer đang sửa dở |
| GY-2 | Góp ý không gắn phiên bản | `ScriptComment` chỉ lưu `ScriptLineId` và `QuotedText` | Thêm `ScriptVersionId` của bản đang đọc lúc góp ý. Thẻ góp ý hiện "trên bản v3"; người góp ý so với bản gửi lại để kiểm *Đã sửa* |
| GY-3 | Người góp ý không được báo khi Writer đóng góp ý | `CloseScriptCommentCommand` không gửi thông báo. Góp ý trên trang có `PageCommentNotifications.NotifyAuthor` | Báo người góp ý khi Writer chọn *Đã sửa* hoặc *Giữ nguyên*, kèm câu phản hồi |
| GY-4 | Không trao đổi tiếp được | *Giữ nguyên* kèm một câu là hết; người góp ý không mở lại. Góp ý trên trang có *Mở lại* (`ReopenPageCommentCommand`) | Người góp ý *Mở lại* một lần, bắt nhập lý do; Writer được báo và vẫn quyết cuối (Q33). Lần thứ hai thì viết góp ý mới |
| GY-5 | Quyền góp ý của Producer khác nhau giữa các màn | Màn soạn cho Producer góp ý (`isReviewRole`); tab Kịch bản trong màn sản xuất của Editor chỉ cho Editor (`isEditor`) | Producer và Editor góp ý được ở mọi màn đọc kịch bản, theo §3 |
| GY-6 | Góp ý còn mở sau Gate 1 | Sau `Frozen` góp ý chưa đóng mở mãi. Đóng và rút không kiểm trạng thái | Sau `Frozen`, mọi góp ý chỉ đọc. Góp ý còn mở ghi trạng thái "Không xử lý trước khi khoá" để giữ lịch sử, không tính vào việc tồn |
| GY-7 | Nút *Góp ý kịch bản* trong Kho mở màn nào | Editor có `ScriptTab` riêng; Producer dùng `ScriptEditorView` | Mở màn đọc bản đã gửi (`SubmittedScriptPane`) cho cả hai vai, cùng một route |

GY-1 làm rõ MK-6: vai khác không bao giờ đọc bản Writer đang sửa dở, kể cả khi `Draft`.

**Chi tiết chốt thêm 2026-12-16 (Kiên xác nhận GY-1..7):**
- GY-1: ranh giới đọc là `LastSubmittedVersionId`.
  - Khi giá trị này rỗng, Producer, Editor thấy trạng thái trống "Writer chưa gửi bản thảo đầu tiên". API đọc bản gửi và tạo góp ý trả `409`.
  - Khi `Draft` mà đã có bản gửi, màn đọc hiện dải: "Đang hiển thị bản gửi gần nhất (vX). Writer đang sửa bản thảo mới; thay đổi hiện sau khi Writer gửi duyệt lại."
- GY-2: `ScriptComment` lưu thêm `ResolvedInVersionId`, là bản gửi gần nhất lúc Writer đóng góp ý. Thẻ góp ý cho so nhanh dòng được góp ý giữa bản lúc góp ý và bản gửi sau.
- GY-3: thông báo gửi người góp ý và người đã trả lời trong thẻ, kèm câu phản hồi của Writer.
- GY-4: sau khi Writer xử lý lần hai, nút *Mở lại* ẩn hẳn.
- GY-5: BE và FE dùng chung một luật quyền. Thành viên Series có vai Editor hoặc Producer được đọc và góp ý khi chưa `Frozen`.
- GY-6: trạng thái mới `UnresolvedAtFreeze` ("Không xử lý trước khi khoá"). Gate 1 chuyển mọi góp ý `Open` hoặc đã mở lại sang trạng thái này trong cùng transaction với `Frozen`. Tạo, đóng, mở lại, rút góp ý đều trả `409` khi `Frozen`.

**Việc cần làm:** BE + DB ở plan 32 STY-17; FE ở plan 33 RDS-V43.

---

## 6. Hai chế độ sản xuất [Đổi]

### 6.1. So sánh

| | Thủ công | AI |
|---|---|---|
| Khi nào | Mặc định, dùng ngay | Làm sau |
| Ai chọn | Producer chọn theo Series (`Series.AiImageLevel`). Studio phải bật AI mới chọn được chế độ AI | Như cột bên |
| Giá trị `AiImageLevel` | `Off`, `SuggestOnly` | Giá trị mới khi làm chế độ AI |
| Trước Gate 1 | Giống nhau: §4–§5 | Giống nhau |
| Sau Gate 1 | Như V2.6: Gate 1 sinh lưới việc; Layout, Pencil → Duyệt Pencil → Ink, Color song song Letter → Duyệt Final (Q41) | §6.2 |
| Cổng duyệt trang | Duyệt Pencil, Duyệt Final, trả theo lớp | Không có cổng bản phác; Gate 2 như mọi bài nộp |

### 6.2. Chế độ AI (làm sau)

Thiết kế ở báo cáo V3 mục 12, thay Q45 ý (3), (5), (6):
- Artist vẽ bản phác (Human Sketch) ở bước Layout, Pencil. Nộp bản phác (lưu SHA-256) mở song song nhánh tranh AI, Ink và Lettering.
- Artist gọi AI sinh ảnh panel từ bản phác của mình; Editor không sinh ảnh chương. AI chỉ đề xuất (BR-02).
- Ảnh AI đi qua Gate 2 như mọi bài nộp; người duyệt khác người nộp (BR-06).
- Không có cổng duyệt riêng cho bản phác (X8). Sửa bố cục trước Gate 2 bằng Self-Rollback; nếu Letterer đã đặt thoại thì nhánh chữ chuyển `NeedsVerify` (trạng thái mới, chưa có trong code).
- Các mục P4–P10 ở báo cáo 12.6 chờ chốt khi bắt đầu làm chế độ này.

### 6.3. Chuyển tiếp từ luồng Q45 [Đổi] X12, X12a

- Hộp tạo Series và hộp Bắt đầu sản xuất (`StartProductionModal`) không hiện `DraftPerStep`. Màn Cài đặt Series đã bỏ từ Q56.
- `CreateSeriesCommand` và `UpdateSeriesCommand` trả `400` khi nhận `DraftPerStep`. Kiểm ở handler; hàm domain `Series.SetAiImageLevel` giữ nguyên vì test và `AiDemoSeeder` gọi thẳng.
- Series đã ở `DraftPerStep` giữ nguyên tới khi xong các chương đang chạy. Đổi giữa chừng làm chương đã qua Gate 1 không có lưới việc, vì Gate 1 của mức này không sinh việc.
- Đánh dấu deprecated, chưa xoá: `AiPageReviewRules`, `AiChapterSubmissionRules`, nhánh `DraftPerStep` trong `ChapterLockGate` và `StartChapterProductionCommand`. `ChapterLockGate` vẫn là cổng khoá chương cho mọi chương.
- Thay một lượt khi làm chế độ AI.

---

## 7. Lớp cốt truyện [Mới]

### 7.1. Quyền và lịch sử (Q61)

- Writer sở hữu: tạo, sửa, đóng, bỏ, mở lại, xoá mềm.
- Editor, Producer sửa nội dung. Mỗi lần sửa:
  - ghi một `StoryRevision` append-only (BR-18);
  - kiểm `RowVersion` (BR-11);
  - báo Writer ngay, gộp theo đối tượng trong 5 phút (T5).
- Writer hoàn tác về bất kỳ revision nào. Hoàn tác tạo revision mới (T4).
- Chỉ Writer đổi trạng thái tuyến, đóng và mở lại arc (STY-Q2). Vai khác muốn đóng thì để `StoryComment` đề nghị.

### 7.2. Mô hình dữ liệu

Bảng V2.6: `Series`, `Chapter`, `ScriptVersion`, `ScriptLine`, `BibleEntry`, `BibleEntryRevision`, `ChapterBibleBinding`. Bảng còn lại là V3.

```mermaid
erDiagram
  SERIES ||--o{ STORY_ARC : "có"
  SERIES ||--o{ CHAPTER : "có"
  SERIES ||--o{ BIBLE_ENTRY : "Series Bible"
  SERIES ||--o{ PLOT_THREAD : "có"
  STORY_ARC ||--o{ STORY_ARC_CHAPTER : ""
  CHAPTER ||--o{ STORY_ARC_CHAPTER : "thuộc 0..n arc"
  CHAPTER ||--o{ CHAPTER_BEAT : "beat (pha mở rộng)"
  CHAPTER ||--o{ SCRIPT_VERSION : "phiên bản"
  CHAPTER ||--o{ SCRIPT_LINE : "dòng kịch bản"
  SCRIPT_VERSION ||--o| CHAPTER_SUMMARY : "tóm tắt"
  CHAPTER ||--o{ CHAPTER_BIBLE_BINDING : "Gate 1"
  BIBLE_ENTRY ||--o{ CHAPTER_BIBLE_BINDING : ""
  BIBLE_ENTRY ||--o{ BIBLE_ENTRY_REVISION : "concept"
  PLOT_THREAD ||--o{ PLOT_THREAD_BEAT : "dấu mốc"
  CHAPTER ||--o{ PLOT_THREAD_BEAT : "ở chương"
  SCRIPT_LINE |o--o{ PLOT_THREAD_BEAT : "neo dòng"
  PLOT_THREAD ||--o{ PLOT_THREAD_ENTRY_LINK : ""
  BIBLE_ENTRY ||--o{ PLOT_THREAD_ENTRY_LINK : "liên quan"
  BIBLE_ENTRY ||--o{ STORY_FACT : "chủ thể"
  SERIES ||--o{ STORY_FACT : ""
  STORY_ARC { uuid Id PK uuid SeriesId FK string Title int Order string Goal enum Status bytea RowVersion }
  STORY_ARC_CHAPTER { uuid ArcId FK uuid ChapterId FK }
  CHAPTER { uuid Id PK uuid SeriesId FK decimal ChapterNumber int InStoryOrder string StoryTimeLabel enum Status }
  CHAPTER_BEAT { uuid Id PK uuid ChapterId FK int Position enum Type string Title bool IsCliffhanger }
  CHAPTER_SUMMARY { uuid Id PK uuid ChapterId FK uuid ScriptVersionId FK text Text enum Source }
  PLOT_THREAD { uuid Id PK uuid SeriesId FK string Title enum Kind enum Status uuid OpenedInChapterId FK decimal PlannedPayoffChapter uuid ResolvedInChapterId uuid OwnerUserId bytea RowVersion }
  PLOT_THREAD_BEAT { uuid Id PK uuid ThreadId FK uuid ChapterId FK uuid ScriptLineId text QuotedText enum BeatKind uuid CreatedBy datetime RetractedAt string RetractedReason }
  PLOT_THREAD_ENTRY_LINK { uuid ThreadId FK uuid BibleEntryId FK }
  STORY_FACT { uuid Id PK uuid SeriesId FK uuid SubjectEntryId FK enum Predicate uuid ObjectEntryId string Value decimal FromChapter decimal ToChapter }
```

**Bảng dùng chung, trỏ theo loại đích:**

| Bảng | Cột chính | Vai trò |
|---|---|---|
| `StoryRevision` | TargetType, TargetId, SnapshotJson, ChangedBy, ChangedAt, Reason | Lịch sử mọi thay đổi lớp cốt truyện. Đóng arc ghi một revision cho arc và từng tuyến được xử lý |
| `StoryComment` | TargetType (Arc, Thread, Fact, Summary, Chapter), TargetId, ParentCommentId, Body, ResolvedAt | Góp ý cho lớp cốt truyện |

**Quyết định thiết kế:**
- Tuyến không có `ArcId`. Quan hệ tuyến và arc suy ra qua chương: `PlannedPayoffChapter` và `PlotThreadBeat.ChapterId` nối với `StoryArcChapter`. Một tuyến kéo qua nhiều arc được (§11-A6).
- `StoryFact` tách khỏi `ChapterBibleBinding`. Binding nằm trong hash Gate 1; ghi trạng thái vào đó sẽ làm lệch hash.
- `PlotThreadBeat` chỉ thêm. Có `QuotedText` nên vẫn đúng khi chương đã Frozen.
- Mọi cột số chương là `decimal(5,1)`, khớp `ChapterNumber` (N1).
- `Series.StoryArc` (chuỗi tiền đề) giữ làm tiền đề tổng.

### 7.3. Máy trạng thái

**StoryArc**

```mermaid
stateDiagram-v2
  [*] --> Planned : Writer tạo
  Planned --> Active : chương đầu của arc qua Gate 1 (WQ2)
  Active --> Closed : Writer đóng [mọi chương Frozen, L13]
  Closed --> Active : Writer mở lại, có lý do (A3)
```

**PlotThread**

```mermaid
stateDiagram-v2
  [*] --> Open : tạo, dấu mốc S
  Open --> Open : thêm H, E, R · dời chương dự kiến
  Open --> Resolved : có P (L3)
  Open --> Abandoned : có lý do (L11)
  Resolved --> Open : rút P hoặc mở lại (§11-A2)
  Abandoned --> [*]
  Resolved --> [*]
```

`ScriptStatus` và `BibleEntry` giữ máy trạng thái V2.6 §5.2.

### 7.4. Dấu mốc tuyến S, H, E, P, R

| Ký hiệu | Tên (`BeatKind`) | Nhãn giao diện | Tác dụng |
|---|---|---|---|
| S | Setup | Thiết lập | Mở tuyến |
| H | Hint | Gợi ý | Giữ tuyến sống |
| E | Escalate | Leo thang | Đẩy tuyến tiến lên |
| P | Payoff | Trả tuyến | Đóng tuyến |
| R | RedHerring | Đánh lạc hướng | Dẫn người đọc sai hướng |

**Ngữ pháp:** một tuyến theo thứ tự đọc là `S (H | E | R)* P?`.
- S đứng đầu đúng một lần; chương của S là `OpenedInChapterId`.
- P đứng cuối, nhiều nhất một lần; chương của P là `ResolvedInChapterId`.
- Sau P không thêm dấu mốc, trừ khi mở lại tuyến.
- Tuyến `Abandoned` dừng ở đâu cũng được, bắt buộc lý do.

**Thứ tự đọc** tính theo `ChapterNumber`, rồi trang, khung, dòng (N3). Dấu mốc mô tả trải nghiệm người đọc, nên manh mối trong chương hồi tưởng đọc sau vẫn là manh mối đến sau.

**Theo loại tuyến:**

| Loại | H | E | Ghi chú |
|---|---|---|---|
| Foreshadowing | Nên có | Tuỳ | Thiếu H thì P đến đột ngột (L10) |
| Mystery | Tuỳ | Nên có | R phải được giải trước hoặc cùng P (L9) |
| Promise | Không | Tuỳ | P là giữ hoặc phá lời hứa |
| Subplot | Tuỳ | Nên có | |
| Relationship | Tuỳ | Nên có | E là bước đổi quan hệ |

Mọi loại: S bắt buộc, P bắt buộc khi đóng, R được dùng (§11-A3).

**R** là manh mối sai, không phải lời bác bỏ. Tuyến bị cố ý dựng làm lạc hướng kết thúc bằng P, trạng thái `Resolved`. `Abandoned` chỉ dùng khi tác giả bỏ ý tưởng.

**Neo vào kịch bản:**
- Mỗi dấu mốc thuộc đúng một chương.
- `ScriptLineId` có thể trống khi lập kế hoạch.
- Dòng được neo phải cùng chương với dấu mốc (L7).
- `QuotedText` trích nguyên văn một đoạn của dòng, 1–300 ký tự (B2). So sánh: chuẩn hoá NFC, trim, gộp khoảng trắng; so chuỗi con có phân biệt hoa thường (B1).
- Một dòng có thể mang dấu mốc của nhiều tuyến. Chặn hai dấu mốc còn hiệu lực của cùng tuyến trên cùng dòng (B3).
- Dấu mốc trên dòng hồi tưởng, mơ, nói dối gắn bình thường; giao diện hiện nhãn `NarrationMode` (B5).

### 7.5. Luật tuyến truyện

| Mã | Luật | Mức | Khi chạy |
|---|---|---|---|
| L1 | P đứng trước S | Warning | Thêm dấu mốc |
| L2 | Tuyến Open quá chương trả dự kiến; tạo mục `attention_items` (plan 31) | Warning | Khi có chương mới Frozen, theo chương hiện tại liên tục |
| L3 | Chuyển Resolved khi chưa có P | Chặn | Đổi trạng thái tuyến |
| L4 | Thêm dấu mốc sau P khi tuyến chưa mở lại | Chặn | Thêm dấu mốc |
| L5 | Dấu mốc đầu không phải S, hoặc có hai S | Chặn | Thêm dấu mốc |
| L6 | `QuotedText` không có trong dòng được neo | Chặn | Thêm dấu mốc |
| L7 | Dòng được neo thuộc chương khác | Chặn | Thêm dấu mốc |
| L8 | Đã bỏ (§11-A3) | — | — |
| L9 | Mystery Resolved mà R chưa được giải | Warning | Đổi trạng thái tuyến |
| L10 | Foreshadowing có P nhưng không có H | Info | Đổi trạng thái tuyến |
| L11 | Abandoned không có lý do | Chặn | Bỏ tuyến |
| L12 | Tuyến Open chưa đặt chương dự kiến, không có dấu mốc mới trong N chương Frozen (mặc định 10, đặt theo Series) | Info | Khi có chương mới Frozen |
| L13 | Đóng arc khi còn tuyến đến hạn trong arc. Buộc xử lý từng tuyến bằng một trong ba cách: gắn P; dời chương dự kiến ra ngoài arc; bỏ tuyến có lý do | Warning, buộc xử lý | Đóng arc |

Dấu mốc đã rút bị loại khỏi mọi luật (§11-A1). Tuyến đến hạn trong arc: đang Open, có `PlannedPayoffChapter` thuộc một chương của arc, chưa có P còn hiệu lực. Chương dự kiến nằm ở hai arc thì tuyến đến hạn ở arc đóng trước (A7).

### 7.6. Thứ tự hệ thống chặn và việc không đảo ngược

| Phải xong trước | Mới được | Nguồn |
|---|---|---|
| Có định nghĩa mục Bible | Artist nộp concept | [V2.6] |
| Có concept đang nộp | Editor khoá Canon, người khoá khác người vẽ | [V2.6] BR-06 |
| Mọi mục nháp đã định nghĩa hoặc gắn Quần chúng | Gate 1 (gửi duyệt chỉ cảnh báo) | [Đổi] Q21-V3 |
| Chương ở tầng Sẵn sàng (§5.3) | Gate 1 | [Đổi] O3, X6 |
| Gate 1 | Giao trang, vẽ | [V2.6] |
| 100% trang Approved | Gate 3 | [V2.6] |
| Có dấu mốc P | Chuyển tuyến sang Resolved | L3 |
| Mọi chương của arc đã Frozen | Đóng arc | A2 |
| Mọi tuyến đến hạn trong arc đã xử lý | Đóng arc | L13 |

| Hành động | Hệ quả không đảo ngược |
|---|---|
| Lưu kịch bản | Phiên bản bất biến có SHA-256 |
| Khoá Canon | Không mở khoá; đổi thiết kế bằng thời kỳ mới (Q53) |
| Gate 1 | Kịch bản Frozen vĩnh viễn, khoá số chương (Q32) |
| Ghi dấu mốc tuyến | Chỉ thêm; sửa bằng cờ rút lại |
| Đóng arc | Lựa chọn xử lý từng tuyến lưu vào `StoryRevision` |

### 7.7. Quy ước số lượng và thời gian

**Số chương**

| Mã | Quy ước |
|---|---|
| N1 | Mọi cột số chương là `decimal(5,1)`: `PlannedPayoffChapter`, `StoryFact.FromChapter`, `StoryFact.ToChapter` |
| N2 | `PlannedPayoffChapter` lưu theo số. Đổi số chương còn `PreProduction` thì cảnh báo, liệt kê tuyến trỏ số cũ, không tự sửa |
| N3 | Luật tuyến dùng `ChapterNumber`. Luật `StoryFact` dùng `InStoryOrder` (T2) |
| N4 | **Chương hiện tại liên tục (WQ6):** số chương lớn nhất mà mọi chương có số nguyên đứng trước đã Frozen. Không tính chương `Archived`. Số chương bỏ trống (có 4, không có 3) không chặn dãy. Chương lẻ như 5.5 không chặn dãy nhưng vẫn được luật xét khi đã Frozen. Series chưa có chương Frozen thì chưa chạy L2, L12 |
| N5, N6 | L12 mặc định 10 chương. Đếm số chương Frozen có số lớn hơn chương của dấu mốc còn hiệu lực gần nhất, tính cả chương lẻ đã Frozen |
| N7 | Ngữ cảnh gửi AI: nguyên văn tối đa 5 chương Frozen gần nhất, mọi `ChapterSummary` trước đó, tuyến Open, `StoryFact` đang hiệu lực. Trần 12.000 token đầu vào; vượt thì bỏ nguyên văn chương cũ nhất trước, giữ tóm tắt |

Lý do của N4: khi Producer chọn chương lệch thứ tự, cách tính cũ (lấy số lớn nhất đã Frozen) sẽ báo quá hạn sai cho tuyến hẹn trả ở chương nhỏ hơn chưa sản xuất.

**Arc**

| Mã | Quy ước |
|---|---|
| A1 | Arc `Planned → Active` khi chương đầu của arc qua Gate 1 (WQ2) |
| A2 | Arc đóng khi mọi chương gắn vào arc đã Frozen, và qua L13 |
| A3 | Writer mở lại arc (`Closed → Active`) với lý do bắt buộc |
| A4 | L13 chỉ có ba lựa chọn, không có "treo sang arc sau" |
| A5 | Chỉ Writer đóng và mở lại arc |
| A6 | Chương thuộc 0..n arc |
| A7 | Chương dự kiến nằm ở hai arc: tuyến đến hạn ở arc đóng trước |

**Thời gian, độ dài, lịch sử**

| Mã | Quy ước |
|---|---|
| T1 | `StoryTimeLabel` chuỗi tự do tối đa 100 ký tự, cộng `InStoryOrder` (int, nullable) để sắp xếp |
| T2 | Luật `StoryFact` bỏ qua dòng có `NarrationMode` khác Present. Dòng Present so theo `InStoryOrder` nếu hai chương đều có, ngược lại theo `ChapterNumber` |
| T3 | Tên arc, tên tuyến: 150 · `StoryTimeLabel`: 100 · mục tiêu arc và mọi trường lý do: 500 · `QuotedText`: 300 · `ChapterSummary.Text`: 2.000 ký tự |
| T4 | Writer hoàn tác về bất kỳ revision nào, không thời hạn |
| T5 | Báo Writer khi vai khác sửa: ngay, gộp theo đối tượng trong 5 phút |
| T6 | Số beat mỗi chương không giới hạn |

### 7.8. Lệnh nghiệp vụ

| Lệnh | Vai | Luật kiểm | Ghi lịch sử |
|---|---|---|---|
| `CreateStoryArc`, `UpdateStoryArc` | Writer; Editor, Producer sửa có báo | RowVersion | StoryRevision |
| `CloseStoryArc` | Writer | A2, L13, L3, L11 | StoryRevision cho arc và từng tuyến |
| `ReopenStoryArc` | Writer | Lý do bắt buộc | StoryRevision |
| `AssignChapterToArcs` | Producer, Writer | — | StoryRevision |
| `CreatePlotThread` | Writer | L5 | StoryRevision |
| `AddThreadBeat` | Writer | L4–L7, B1–B3; finding L1, L9, L10 | Append-only |
| `RetractThreadBeat` | Writer | Lý do bắt buộc | Cờ `RetractedAt` |
| `ResolvePlotThread`, `AbandonPlotThread`, `ReopenPlotThread` | Writer | L3, L11, §11-A2 | StoryRevision |
| `MovePlannedPayoff` | Writer | Chương mới ≥ chương của mọi dấu mốc còn hiệu lực (B4) | StoryRevision giữ giá trị cũ |
| `RecordStoryFact` | Writer; Editor duyệt | Luật nhất quán tầng 1 | StoryRevision |

Đóng arc gửi lại `rowVersion` và danh sách lựa chọn. Backend tính lại danh sách tuyến đến hạn; danh sách đổi hoặc thiếu lựa chọn thì trả `409` kèm danh sách mới.

---

## 8. Kiểm nhất quán cốt truyện [Chờ chốt] Q62

V2.6 Q56(6) chỉ đối chiếu Bible. Q62 đề xuất đối chiếu thêm chương trước. Chi tiết ở plan 32 §4.

- **Tầng 1, luật code** trong `ConsistencyChecker`:
  - nhân vật xuất hiện sau khi chết;
  - dùng đạo cụ trước khi có;
  - biết bí mật trước khi lộ;
  - ở hai nơi trong cùng chương mà không có dòng di chuyển;
  - Payoff đứng trước Setup;
  - tuyến quá hạn.

  Luật đọc `StoryFact` thay cho `DetailsJson`. Cần sửa lỗi F4 (`BibleDetailsParser` xoá dữ kiện) trước.
- **Tầng 2, AI đọc chương trước:** workflow `StoryContinuity` với ngữ cảnh theo N7. Bằng chứng trích nguyên văn từ kịch bản đã Frozen (`ChapterEvidence`). Kết quả là finding `AI_CONTINUITY_*`. Gợi ý sửa vẫn là `AiSuggestion` chờ Writer chấp nhận (BR-02, Q29).

---

## 9. Đối chiếu với V2.6

| Chỗ trong V2.6 | V2.6 | V3 |
|---|---|---|
| §Module 1 mục 2; code `ChaptersController` | Spec: Writer tạo chương. Code: chỉ Producer | Writer và Producer đều tạo (X1) |
| §Module 1 mục 4, D3 | Chỉ Producer xoá cứng chương trống | Writer cũng xoá chương trống do mình tạo |
| §Module 1 mục 4, Gate 1 | Producer bấm Bắt đầu sản xuất trên chương `InReview` | Producer chọn từ Kho kịch bản, chỉ tầng Sẵn sàng (O3) |
| Gate 1, D2 | Manifest chỉ kiểm lúc bấm | Kiểm thêm ở truy vấn sẵn sàng (`MANIFEST_IN_SYNC`) |
| Gate 1, điều kiện | Bản gửi, manifest, Bible Canon | Thêm: có trang, sinh được việc (X6) |
| Gate 1, thứ tự | Không nói | Lệch thứ tự: cảnh báo, lý do bắt buộc, Audit Log (WQ3) |
| Thông báo | Báo Writer khi Gate 1 | Thêm báo Producer khi `InReview` và nhắc sau N ngày (X9) |
| Q32 | Không mở khoá kịch bản | Giữ (X7) |
| Q41 | Luồng trang có Duyệt Pencil, Duyệt Final | Giữ cho chế độ Thủ công |
| Q45 | Editor sinh ảnh AI thuần; Producer duyệt ảnh AI từng trang; `DraftPerStep` | Ẩn `DraftPerStep`, API trả `400`, code deprecated (X12). Chế độ AI mới làm sau (§6.2) |
| §5.1 ma trận quyền | Không có lớp cốt truyện | Thêm quyền lớp cốt truyện (Q61, §3) |
| Q56(6) | Kiểm nhất quán chỉ đối chiếu Bible | Đề xuất đối chiếu chương trước (Q62, chờ chốt) |
| Series Bible, kịch bản | — | Không đổi |
| Gỡ thành viên Studio | Không nói; code tự trả ô dở về Unassigned | Giữ, thêm hộp thoại xem trước và thẻ "Việc chưa giao" (§12.1) |
| Trả sửa khi người nộp đã rời | Không nói; code gắn phiếu cho người đã rời | Chọn người nhận hoặc để Producer phân công (§12.2) |
| Số trang chương | Chỉ kiểm có ít nhất 1 trang (BR-28) | Thêm trần 100, mục tiêu, cảnh báo lệch (§14) |
| Q21(1) | Gửi duyệt chặn khi còn mục Bible nháp chưa định nghĩa | Gửi duyệt chỉ cảnh báo, Gate 1 chặn (Q21-V3) |
| Định nghĩa Độc giả (D11) | User không thuộc Studio nào và chưa có quyền tạo Studio | Chủ không gian viết riêng là thành viên workspace (vai `Member`, giữ việc Kịch bản, SWS-D1), không còn là Độc giả (COL-Q4). Không sửa file V2.6 |
| Tạo Series | Chỉ Producer, trong Studio | Thêm không gian cá nhân: chủ không gian tạo Series dạng chữ rồi đề nghị hợp tác (§15, COL-Q1) |
| Sở hữu Series | Series thuộc Studio | Thêm `OwnershipMode = CoProduced`: bản sao nhập từ nguyên tác, ghi "Nguyên tác: <Writer>" (COL-07) |
| Sửa thông tin Series | Chỉ Producer | Thêm Writer là tác giả gốc (COL-16) |
| Lịch sử phiên bản kịch bản | Log, so sánh, khôi phục (SCR-23) | Thêm nguồn bản, số góp ý theo bản, Producer và Editor xem bản đã gửi (VER-1..4) |
| Gate 2, Gate 3, ấn bản, phát hành, Ví | — | Không đổi |

---

## 10. Còn chờ chốt

| Mã | Câu hỏi | Nguồn |
|---|---|---|
| Q62 | Kiểm nhất quán đọc chương trước (§8) | Plan 30 §3 |
| Q63 | Giữ ba hành động tự động có sẵn. **Chốt một phần 2026-12-16:** gỡ thành viên vẫn tự trả ô dở về Chưa giao (UHC-P3, §12.1). Còn chờ: tự giao bước sau khi duyệt ô, đánh dấu run AI treo `Interrupted` | Plan 30 §3, plan 31 |
| WQ7 | Trần số chương `InProduction` cùng lúc | Báo cáo 13.7 |
| WF3 | Dấu mốc trong chương chưa Frozen chỉ tính là dự kiến | Báo cáo 13.7 |
| — | ~~Writer, Editor có thấy tab Kho kịch bản không~~ Đã chốt 2026-12-16: có, nút theo vai (V-Q1, §5.3) | Spec này |
| GY-1..7 | ~~Góp ý kịch bản giữa Writer, Editor, Producer~~ Đã chốt 2026-12-16 theo đề xuất (§5.7) | Spec này |
| — | ~~`PIPELINE_STAGE_READY` hiện thành cảnh báo chung thay vì một tầng~~ Đã chốt: MK-9, cảnh báo Ê-kíp ở Gate 1 (§5.4) | Spec này, plan 33 V-Q6 |
| V-Q2..V-Q7 | Cách dựng UI V3: nhãn `hold`, tab là route con, chỗ nút Ê-kíp, vào thẳng Studio, thứ tự làm | Plan 33 §6.7 |
| O4–O8 | Tối ưu nhóm P1, P2 của Kho kịch bản | Báo cáo 13.9 |
| COL-11 | Sau khi kết thúc hợp tác, nguyên tác có được đề nghị Studio khác không. Kết thúc hợp tác chưa làm (§15.4) | Spec này §15 |
| P4–P10 | Chi tiết chế độ AI | Báo cáo 12.6 |
| — | Trụ tình huống hỏng (trừ §12) và thiết kế lại UI (trừ điều hướng Producer §13) chưa vào spec | Plan 31, 33 |

---

## 11. Việc triển khai

Task ở [plan 32](../note/plans/32_V3_STORYLINE_PLAN.md) §6:
- STY-00..10: lớp cốt truyện.
- STY-11..15: tạo chương, Kho kịch bản, Gate 1, thông báo, ẩn `DraftPerStep`.

- STY-16: số trang chương (§14).

Task ở [plan 31](../note/plans/31_V3_UNHAPPY_CASE_PLAN.md) §7: UHC-07 hộp gỡ thành viên (§12.1), UHC-08 yêu cầu sửa khi người nộp đã rời (§12.2).

Task ở [plan 33](../note/plans/33_V3_UI_REDESIGN_PLAN.md) §3: RDS-09 khung và điều hướng, RDS-12 màn Producer (§13). Plan 33 §6 (`RDS-V`) là kế hoạch refactor UI hiện có theo luồng V3, 6 đợt V0–V5 theo vai; câu hỏi V-Q2..V-Q7 ở §6.7.

Đợt backend đầu đã chốt gồm X1 (STY-11), X5 (STY-12), X12 (STY-15).

Task ở [plan 34](../note/plans/34_V3_MIGRATION_PLAN.md) §6 (TASK-94): hợp tác Writer–Studio COL-01..05, COL-16 và phiên bản kịch bản VER-1..4. **Đã code 2026-12-17**, BE `3435d2bd`, FE `05a5266c`, E2E hai luồng 17/17.

---

## 12. Đổi người giữa chừng (trụ Tình huống hỏng, phần đã chốt) [Mới]

Nguyên tắc: thu hồi quyền không phụ thuộc việc giao xong; không bỏ bài đã nộp (BR-01); không giao việc hay phiếu sửa cho người đã rời. Tên người trong các câu mẫu là ví dụ.

Chữ trên giao diện theo skill `ux-microcopy`, Sổ nhãn `panelforge-fe/scripts/copy-labels.json` và [DESIGN_RULES](../spec/DESIGN_RULES.md) §4.1 Modal, §4.4 Alert, §4.5 Toast, §4.11 Badge. Bản soát 2026-12-16 đã sửa nhãn trong đề xuất ban đầu; lý do ở §12.3.

### 12.1. Gỡ thành viên khỏi Studio (UHC-P3)

**Hộp thoại xem trước, không chặn.** Dùng `Modal` cỡ `md` (danh sách dài thì `lg`), không dùng `ConfirmDialog` vì thân hộp có danh sách giao việc.
- Tiêu đề: *Gỡ Minh Anh khỏi Studio?*
- Dòng mô tả (slot `description`, không dùng banner): "Minh Anh mất quyền vào Studio ngay. Bài đã nộp vẫn giữ."
- Khối việc dở, chia 4 nhóm thu gọn được. Tiêu đề nhóm kèm số đếm trong `Badge`. Chỉ hiện nhóm có việc:

| Nhóm (vi · en) | Gồm | Lệnh giao lại |
|---|---|---|
| Ô việc · Tasks | Ô `Assigned`, `InProgress`, `ReworkRequired` của người đó | Reassign của lưới việc (ASG-11) |
| Phiếu sửa · Change requests | `ChangeRequest` `Open` người đó chịu trách nhiệm | Chuyển phiếu (UHC-P5) |
| Ấn bản dịch · Translations | Ấn bản, trang dịch người đó giữ | Lệnh giao lại ấn bản (UHC-P6, chưa có trong code) |
| Thiết kế Bible · Bible designs | Mục Bible giao cho người đó vẽ concept | `AssignBibleDesignCommand` (UHC-P7) |

- Mỗi dòng: tên việc (vd "Trang 5 · Tô mực"), ô chọn người nhận, mặc định *Chưa giao*. `aria-label` của ô chọn nêu tên việc. Danh sách chỉ gồm thành viên đang hoạt động nhận được loại việc đó ở Series đó (luật xung đột SWS-D4).
- Nút *Giao tất cả cho…* ở đầu khối: áp một người cho mọi dòng người đó đủ vai; dòng không hợp lệ giữ *Chưa giao*.
- Không có việc dở: ẩn khối, hiện chữ phụ "Không còn việc dở." (không tô màu, vì đây là trạng thái bình thường).
- Ô `Submitted`, `UnderReview` không nằm trong danh sách: giữ nguyên để Editor chấm tiếp. Nếu sau đó bị trả sửa thì theo §12.2.

**Nút** (căn phải, nút chính đứng cuối): *Giữ lại* · nút chính kiểu nguy hiểm (`.btn-cta-danger`), nhãn theo lựa chọn:
- *Gỡ thành viên* khi chưa chọn người nhận nào;
- *Giao việc và gỡ* khi đã chọn cho ít nhất một dòng.

Focus đầu tiên vào *Giữ lại*, như biến thể `danger` của `ConfirmDialog`.

**Xử lý, một transaction:**
1. Giao các dòng đã chọn. Lý do bàn giao ghi là thành viên rời Studio, vào Audit Log.
2. Dòng còn lại về Chưa giao (Unassigned). Phiếu sửa không có người giữ.
3. Nhả khoá duyệt người đó đang giữ (`ReleaseReviewerAsync`).
4. Gỡ `WorkspaceMember`, kết thúc mọi khe việc của người đó trong Studio (đặt `EndedAt`, không xoá; dòng `Review` giữ làm dấu đã từng Duyệt, plan 41 Q-8). Request kế tiếp của người đó vào Studio này nhận `403`.
5. Báo Producer, Owner, Editor các Series liên quan (như code hiện có).

Phiên đăng nhập không bị thu hồi, vì phiên gắn với tài khoản, người đó có thể đang làm ở Studio khác. Chỉ thu hồi phiên (`DELETE /api/workspaces/{id}/sessions/{sessionId}`) khi nghi lộ tài khoản.

**Toast sau khi gỡ:**

| Trường hợp | Tone | vi | en |
|---|---|---|---|
| Còn việc chưa giao | `warning`, nút *Giao việc* mở báo cáo | Đã gỡ Minh Anh. 8 việc chưa giao. | Removed Minh Anh. 8 tasks unassigned. |
| Đã giao hết | `success` | Đã gỡ Minh Anh, giao xong 8 việc | Removed Minh Anh, reassigned 8 tasks |
| Không có việc dở | `success` | Đã gỡ Minh Anh | Removed Minh Anh |

**Báo cáo hậu kiểm** trên dashboard Producer:
- Thẻ *Việc chưa giao* (en *Unassigned work*) + `Badge` số đếm. Chữ phụ "Từ người đã rời Studio".
- Mỗi dòng là một người đã rời. Chữ phụ "6 ô việc · 2 phiếu sửa", nút *Giao việc*.
- Admin vô hiệu hoá tài khoản (UHC-P4) không có hộp thoại: mọi việc dở về Chưa giao và hiện ở thẻ này của từng Studio.

### 12.2. Yêu cầu sửa khi người nộp đã rời Studio (UHC-P2)

**Khi nào:** Editor yêu cầu sửa (BR-39) một ô, hoặc lớp Chữ định tuyến sang ô Letter, mà người giữ ô không còn là thành viên hoạt động của Studio.

**Hộp xác nhận** giữ nguyên nhận xét, Panel đích, lớp Tranh hoặc Chữ Editor đã nhập. Ngay trên hàng nút có `Alert` tone `warning` (hổ phách, `role="alert"`):
- Tiêu đề: *Người nộp đã rời Studio*.
- Thân: "Chọn người sửa thay Minh Anh."
- Ba lựa chọn (radio), chọn sẵn lựa chọn đầu nếu có:
  1. **Người được gợi ý:** tên người, chữ phụ cho biết lý do. Ưu tiên người làm công đoạn trước của trang ("Làm bước trước của trang"), không có thì người cùng công đoạn ở trang kế bên ("Làm trang kế bên"). Chỉ gợi ý người đủ vai và khác người duyệt (BR-06). Lý do là chữ phụ, không phải badge.
  2. **Người khác:** ô chọn lọc đúng vai của công đoạn. Chưa chọn người thì nút chính bị khoá.
  3. **Để Producer giao.**

**Nút:** *Quay lại* · *Yêu cầu sửa* (nút chính, giữ đúng kiểu nút *Yêu cầu sửa* đang có ở màn duyệt). Nhãn không đổi theo lựa chọn; người nhận đã hiện ở radio.

**Xử lý, một lệnh:**
- Chọn người: giao ô cho người đó (Editor của Series được giao ô ở công đoạn có cổng duyệt, ASG-11), rồi trả sửa; phiếu sửa gắn người mới.
- Để Producer giao: ô về `ReworkRequired` không có người nhận; phiếu sửa lưu, không gắn người; báo Producer mức cao.
- Không bao giờ gắn phiếu sửa cho người đã rời (sửa `HolderOf` trong `RequestStageTaskChangesCommand`).

**Toast:**

| Trường hợp | Tone | vi | en |
|---|---|---|---|
| Giao người | `success` | Đã giao Hùng Trần sửa trang 5 | Hùng Trần will fix page 5 |
| Để Producer giao | `info` | Đã lưu yêu cầu sửa. Chờ Producer giao người. | Change request saved. Waiting for Producer to assign. |

**Hàng đợi Chưa giao của Producer:** dòng của ô có badge *Cần sửa* (rose) và `Badge` số phiếu sửa mở (tooltip "2 phiếu sửa mở"). Không thêm badge "Chưa có người nhận": hàng đợi đã là Chưa giao.

### 12.3. Nhãn đã đổi khi soát

| Đề xuất ban đầu | Nay | Luật |
|---|---|---|
| Banner đỏ "Quyền truy cập vào Studio sẽ bị thu hồi ngay lập tức. Toàn bộ lịch sử bài đã nộp vẫn được giữ nguyên." | Dòng mô tả "Minh Anh mất quyền vào Studio ngay. Bài đã nộp vẫn giữ." | `ux-microcopy` §7 thân hộp xác nhận nói hậu quả, §9 bỏ chữ đệm; §11 banner chỉ cho trạng thái cần xử lý |
| "Ô việc đang làm (4)" | *Ô việc* + `Badge` 4 | §2 số đếm đặt trong Badge. Nhóm gồm cả ô Cần sửa nên "đang làm" sai nghĩa |
| *Chưa giao người mới* | *Chưa giao* | Sổ nhãn `status.unassigned` |
| Dòng xanh "Thành viên này không còn đầu việc nào đang mở." | Chữ phụ "Không còn việc dở." | §8 danh sách hết việc: một câu ngắn; DESIGN_RULES §4.11 không tô trạng thái bình thường |
| *Hủy* · *Gỡ ngay* / *Giao & Gỡ* | *Giữ lại* · *Gỡ thành viên* / *Giao việc và gỡ* | §7 hai nút ghi hành động; §10 viết *huỷ*; §4 động từ + danh từ |
| Toast "… chuyển về mục Chưa giao — xem tại Báo cáo bàn giao." | "Đã gỡ Minh Anh. 8 việc chưa giao." + nút *Giao việc* | §7 toast ngắn; DESIGN_RULES §10 Q1 cấm "—" trong câu; Toast có nút thao tác |
| Thẻ *Việc chưa bàn giao*, nút *Phân công ngay* | *Việc chưa giao*, nút *Giao việc* | Sổ nhãn: *Bàn giao* là `handOff` (chương sang Publisher), *Phân công* là bí danh của `assign` |
| *Giao & Trả sửa* / *Trả sửa (Chưa giao)*, lựa chọn *Để Producer phân công sau* | *Yêu cầu sửa* (cố định), *Để Producer giao* | Sổ nhãn `requestChanges` (*Trả sửa* là bí danh); §2 không chú thích trong ngoặc |
| Nhãn *Giữ bước trước*, *Vẽ trang kế bên*; badge xám *Chưa có người nhận*; "Trang 05" | Chữ phụ lý do; bỏ badge xám; "trang 5" | DESIGN_RULES §4.11 mỗi dòng tối đa 1 badge trạng thái + 1 số đếm, không lặp ngữ cảnh |

---

## 13. Điều hướng của Producer [Đổi]

Chốt 2026-12-16. Giữ cấu trúc 4 cấp hiện có (RDS-Q4, plan 33), không gộp thành 2 ngữ cảnh, không bỏ mục nào trong `app/nav/buildNav.ts`. V3 chỉ thêm 2 tab ở cấp Series, chuyển Ê-kíp Series thành popup, và vào thẳng Studio khi người dùng chỉ có 1 Studio. Khung và hình dáng mới làm ở plan 33 (RDS-09, RDS-12).

| Cấp | Mục cho Producer (đối chiếu `buildNav.ts`) | V3 |
|---|---|---|
| 1. Danh sách Studio `/workspaces` | Tất cả Studio | [Mới] Chỉ có 1 Studio thì vào thẳng cấp 2. Từ 2 Studio trở lên mới hiện danh sách. Code chưa có luật này |
| 2. Studio | Tổng quan (danh sách Series, nút tạo Series) · Bảng việc · Lịch · Nhân sự · Doanh thu · Cài đặt Studio | Giữ. Nhân sự là nơi duy nhất mời và gỡ thành viên (hộp thoại §12.1). Tổng quan có thẻ "Việc chưa giao" (§12.1) |
| 3. Series | Tổng quan Series (gồm danh sách chương) · Series Bible · Đọc series · Doanh thu Series | Giữ. Thêm tab **Kho kịch bản** (§5.3, X11) và tab **Cốt truyện** (§7: StoryArc, PlotThread, StoryFact; plan 32 STY-10). Hai tab, không thêm mục sidebar. Mục Ê-kíp chuyển thành popup (xem dưới) |
| 4. Chương (vd "Chương 5") | Sản xuất chương (lưới tiến độ và giao việc, Gate 2, Gate 3) · Kịch bản | Giữ |

Ghi chú đối chiếu code:
- Mục **Phát hành** cấp Series hiện chỉ có ở vai Publisher; Producer không có mục này. Giữ nguyên.
- **Lịch** cấp Series chỉ hiện cho vai khác Producer; Producer dùng Lịch cấp Studio. Giữ nguyên.
- **Danh sách chương** không phải mục sidebar riêng; nằm trong Tổng quan Series. Chọn chương thì vào cấp 4.

**Màn đầu tiên sau đăng nhập** (chốt 2026-12-22, code ở `app/memberLanding.ts`). Áp dụng luật đầu tiên khớp:

| Thứ tự | Người dùng | Vào màn |
|---|---|---|
| 1 | Có trang đích trong link đăng nhập (`redirect`, lời mời) | Trang đó |
| 2 | Admin; độc giả | `/admin`; `/catalog` |
| 3 | Writer ở ít nhất một nơi, kể cả chỉ có không gian viết riêng | Dashboard riêng của Writer `/writer` |
| 4 | Thuộc đúng 1 Studio, kể cả Producer | Tổng quan Studio đó |
| 5 | Từ 2 Studio, có vai Producer | Danh sách Studio `/workspaces` |
| 6 | Từ 2 Studio, không có vai Producer | `/my-work` |
| 7 | Chưa thuộc Studio nào | `/workspaces` |

Người vừa là Writer vừa là Producer theo luật 3. Điểm này suy ra từ yêu cầu "sau khi writer login, sẽ vào dashboard", chờ Kiên xác nhận.

**Dashboard riêng của Writer `/writer`** (Kiên chốt 2026-12-22). Writer không dùng chung `/my-work`; Artist, Letterer giữ `/my-work` như cũ. Tài khoản nhiều vai vẫn được phép: menu có thêm mục *Việc của tôi* mở `/my-work`. Người chỉ làm Writer mở link `/my-work` thì được chuyển sang `/writer`; người không phải Writer mở `/writer` thì về `/my-work`. Thứ tự trên màn:
- **Series của tôi**: series trong không gian viết riêng, số chương, trạng thái hợp tác (§15), nút *Tạo series*.
- **Series ở Studio**: series mà người này giữ việc Kịch bản, kèm tên Studio, ghi rõ *Nguyên tác của bạn* hay *Studio giao*.
- Nguyên tác và bản ở Studio có link qua lại. Mỗi nhóm hiện 4 series đầu, có ô tìm và nút xem tất cả.
- **Việc viết cần làm tiếp**: chỉ việc của vai Writer ở mọi nơi, lọc theo trạng thái và theo nơi (`?studio=`), hiện 8 việc đầu.

**Luồng màn hình của Writer** (Kiên duyệt 2026-12-22). Ba cấp, mỗi cấp một lối về: Tổng quan `/writer` ⇄ Tổng quan series ⇄ Soạn kịch bản. Với người chỉ làm Writer, Studio là nhãn trên series và bộ lọc trên `/writer`, không phải một tầng điều hướng.

| Cấp | Mục trong menu | Việc làm ở đây |
|---|---|---|
| 1. `/writer` | Tổng quan · Thông báo · Hồ sơ | Tạo series, mở series, mở việc viết |
| 2a. Series ở Studio | Tổng quan series · Series Bible · Đọc bộ truyện | Nơi duy nhất quản lý chương: tạo, đổi số, mở chương. Tab Kho kịch bản và Cốt truyện |
| 2b. Series riêng | Tổng quan series · Cốt truyện · Series Bible | Màn quản lý series (mô tả bên dưới). Không có dải tab: mọi phần của series nằm ở menu |
| 3. Soạn kịch bản | Như cấp 2 | Luôn quay lại Tổng quan series |

**Tổng quan series riêng:** Writer tự làm nên không có *Tới lượt bạn* và số việc trên menu.
- Danh sách chương là phần chính. Mỗi dòng có số trang kịch bản, arc, phần còn thiếu (kịch bản, tên, tóm tắt chương, arc khi series đã có arc) và thao tác tại dòng: viết, sửa tên và số chương.
- Khi đang hợp tác (§15), dòng có thêm nút gửi chương sang Studio. Chương đã ở Studio có link mở bản ở Studio kèm số góp ý đang mở.
- Nút chính: *Tạo chương* khi series chưa có chương; còn lại là viết chương nhỏ nhất chưa có kịch bản, đủ kịch bản thì viết tiếp chương cuối. Chương đã ở Studio không được gợi ý.
- Cốt truyện, Series Bible, Hợp tác với Studio chỉ tóm tắt và dẫn tới chỗ làm. *Đề nghị hợp tác* chỉ hiện khi có chương đã có kịch bản và không còn đề nghị đang chờ hay hợp tác đang chạy (COL-06).

Link cũ của Writer:

| Mở | Tới |
|---|---|
| Trang cấp Studio (tổng quan, `my-work`, `schedule`, `board`), người chỉ làm Writer | `/writer?studio=<id>` |
| Trang cấp Studio của không gian viết riêng | `/writer` |
| `script`, `script/editor` có chương | Trình soạn của chương đó |
| `script`, `script/editor` không kèm chương | Tổng quan series |
| `production` ở series riêng | Trình soạn của chương; không kèm chương thì Tổng quan series |

- Series ở Studio vẫn mở được `production` từ nút của chương đang sản xuất trong Tổng quan series (chương còn việc kịch bản thì nút mở trình soạn); menu không có mục này.
- Tổng quan series của Writer hiện cả chương đã phát hành, vì đây là danh sách chương duy nhất.
- Tài khoản còn vai khác Writer giữ nhóm Studio, *Việc của tôi* và các trang cấp Studio.
- `/workspaces` vẫn mở được để xem gói Studio, chỉ không nằm trong menu của người chỉ làm Writer.
- Luồng của Producer, Editor, Artist, Letterer không đổi.

**Phân việc Series thành popup (SWS-D2):**
- Nút *Phân việc* trên thanh tiêu đề Series, icon Lucide `Users` kèm số người đang giữ khe. Chỉ Producer thấy. Bỏ mục sidebar `crew`; route cũ chuyển hướng về Tổng quan Series và mở popup.
- Hộp `SeriesWorkSlotsDialog` (`shared/features/series-work/`) có 5 khe: Kịch bản, Vẽ, Chữ, Dịch, Duyệt. Mỗi khe nhiều người, chọn từ thành viên Studio (trừ Publisher). Hộp cũng mở ngay sau khi tạo Series, bỏ qua được.
- Danh sách người lấy từ `GET /api/series/{id}/assignable-members?workType=`. Người bị luật xung đột chặn hiện mờ kèm lý do (*Đang giữ việc Vẽ, Chữ hoặc Dịch*, *Đã nhận Duyệt ở Series này*). Lưu khe qua `PUT /api/series/{id}/work-slots/{workType}`; bị chặn thì `409 WORK_CONFLICT`.
- Người giữ nhiều việc ở một Series có bộ chuyển bàn làm việc (Kịch bản, Vẽ, Chữ và dịch, Duyệt).
- Không thêm "người phụ trách mặc định theo công đoạn"; giao công đoạn kế vẫn theo Q56 R1.

**Hộp tạo Series:** chỉ chế độ Thủ công; không hiện lựa chọn chế độ AI (X12).

**Không đưa vào V3 đợt này:** cờ At Risk (ngưỡng 2 ngày, 80%), "chia việc 1 chạm" tại Gate 1, người phụ trách mặc định theo công đoạn.

**Nhãn và icon** (Sổ nhãn, chỉ icon Lucide, không emoji):

| Chỗ | Dùng | Không dùng |
|---|---|---|
| Ô chưa có người | *Chưa giao* | Chưa có người nhận, Unassigned |
| Bible đã khoá | *Đã khoá Canon* + icon `Lock` | Đã khoá chuẩn, 🔒 |
| Nút qua Gate 1 | *Bắt đầu sản xuất* | Mở Gate 1 |
| Kịch bản đóng băng | *Kịch bản đã khoá* + icon `Snowflake` | ❄️ |
| Phân việc | icon `Users` | 👥 |
| Số chương | *Chương 5* | Chương 05 |
| Gỡ thành viên | *Gỡ thành viên*, *Giao việc và gỡ*, thẻ *Việc chưa giao* (§12) | Gỡ ngay, Giao & Gỡ, Việc chưa bàn giao |

---

## 14. Số trang của chương [Mới]

Chốt 2026-12-16. Trang của chương sinh từ cấu trúc kịch bản (Writer thêm, bớt trang trong màn soạn), nên trần số trang chặn ở chỗ thêm trang, còn sàn số trang kiểm ở hai cổng.

| Mã | Mức | Luật | Giá trị | Hành vi | Hiện trạng code |
|---|---|---|---|---|---|
| PG-1 | Chặn cứng | Số trang tối thiểu | ≥ 1 | Gate 1 (điều kiện 6, `CHAPTER_PAGES_READY`) và Gate 3 (BR-28 `ChapterLockGate`) trả `409` khi chương chưa có trang | Đã có: `GetChapterReadinessQuery.cs:427`, `ChapterLockGate.cs:27` |
| PG-2 | Chặn cứng | Số trang tối đa | ≤ 100 | Thêm trang thứ 101 (màn soạn kịch bản, nhập cấu trúc trang) trả `409`. Lý do: giữ tốc độ tải lưới việc và ghép trang | Chưa có |
| PG-3 | Cấu hình | Số trang mục tiêu `Chapter.TargetPageCount` | Mặc định 20, nhập 1–100; ngoài khoảng → `400` | Người tạo chương (Writer hoặc Producer) đặt khi tạo; sửa được tới Gate 1. Dùng để hiện tiến độ viết "x trên y trang" ở Kho kịch bản và màn soạn, và ước lượng khối lượng việc trước Gate 1. Tiến độ sản xuất sau Gate 1 vẫn tính theo ô việc | Chưa có trường |
| PG-4 | Cảnh báo mềm | Lệch mục tiêu | Ngoài ±20% của mục tiêu (mục tiêu 20 → ngoài 16–24 trang) | `Alert` tone `warning` trong hộp thoại Gate 1 và Gate 3. Không chặn, không bắt nhập lý do. Nút của cổng giữ nhãn cũ | Chưa có |

**Chữ của cảnh báo PG-4** (theo `ux-microcopy`):
- vi: "Chương có 2 trang, mục tiêu 20 trang."
- en: "This chapter has 2 pages. Target is 20."
- Không thêm câu hỏi "Vẫn tiếp tục chốt?": nút *Bắt đầu sản xuất* hoặc nút duyệt Gate 3 đã là bước xác nhận.

**Ghi chú:**
- PG-4 dùng biên ±20% thay cho "khác mục tiêu", vì lệch 1–2 trang là thường và báo mọi lần sẽ thành nhiễu. Với mục tiêu mặc định 20, biên này trùng dải chuẩn 16–24 của đề xuất.
- Chương có sẵn trước khi thêm trường: `TargetPageCount` lấy theo mặc định 20. Chương đã qua Gate 1 không hiện cảnh báo ở Gate 1 nữa, chỉ ở Gate 3.

---

## 15. Hợp tác Writer–Studio [Mới]

Chốt 2026-12-17 (COL-Q1, COL-Q2). Writer viết sẵn trong không gian cá nhân, rồi đề nghị hợp tác. Studio chấp nhận thì hệ thống **nhập một bản sao** vào Studio; từ đó Series chạy luồng V3 (§5, §7). Không chuyển Series giữa hai workspace, vì `WorkspaceId` gắn với khoá lưu trữ R2, hạn mức, doanh thu và audit.

### 15.1. Luồng

| Bước | Ai | Việc | Hệ thống |
|---|---|---|---|
| 1 | Writer | *Viết riêng* ở màn chọn khởi đầu sau đăng ký, ở thanh đầu trang khu Độc giả (mục *Bàn viết*) và ở danh sách workspace (COL-Q4) | Tạo `StudioWorkspace` `Kind = Personal`, người tạo là chủ, vai Studio `Member`; mỗi Series người đó tạo có khe `Script` (SWS-D1). Không cần `CanCreateStudio`. Mỗi người tối đa 1; đã có thì mở không gian đó (`409`). Từ đây tài khoản không còn là Độc giả (§9, V2.6 D11) |
| 2 | Writer | Tạo Series, arc, tuyến, Bible dạng chữ, kịch bản; sửa tên, mô tả Series (COL-16) | Màn P0 giữ nguyên. Ẩn Phân việc, Bảng việc, Kho, Doanh thu, Gate 1, tải ảnh, cài đặt chỉ của Studio |
| 3 | Writer | *Đề nghị hợp tác*: email Producer, chọn chương mẫu, lời nhắn, tick xác nhận điều khoản (COL-09) | `SeriesCollaboration` `Pending`, chụp phiên bản hiện tại của chương mẫu, lưu `TermsAcceptedAt`, báo Producer |
| 4 | Producer | Đọc chương mẫu, chỉ đọc | Không thấy chương khác, không góp ý (COL-02) |
| 5 | Producer | *Chấp nhận* (chọn hướng đọc, COL-19) / *Từ chối* (có lý do). Writer *Rút* khi còn `Pending` | `Active` / `Declined` / `Withdrawn` |
| 6 | Hệ thống | Khi chấp nhận, trong một giao dịch | Tạo Series mới trong Studio: `OwnershipMode = CoProduced`, `SourceSeriesId`, `OriginAuthorUserId`. Sao chép arc (về `Planned`), tuyến, mục Bible dạng chữ (về Nháp, COL-17), mọi chương kèm trang, khung, dòng; mỗi chương có `ScriptVersion` v1 `Source = Import`, `InReview`, `LastSubmittedVersionId` = v1. Thêm Writer vào Studio với vai `Member` và khe `Script` của Series mới (SWS-D1). Ghi audit (BR-18) |
| 7 | Producer, Editor, Writer | Góp ý, sửa, gửi duyệt, Kho, Gate 1, sản xuất | Như §5.7 và V2.6. Writer chỉ thấy Series này trong Studio (BR-07). Chương ở tầng *Chờ Bible* tới khi nhân vật có tên của chương được khoá Canon (COL-17) |
| 8 | Writer | *Gửi sang Studio* cho chương viết sau | Chương mới vào Studio thành v1 `Import`, `InReview`. Gửi lại chương đã gửi trả `409` |

### 15.2. Luật

| Mã | Luật |
|---|---|
| COL-01 | Không gian cá nhân chỉ có chữ: không Phân việc, không Gate 1, không tải ảnh |
| COL-02 | Khi `Pending`, Producer chỉ đọc chương mẫu, không góp ý |
| COL-03 | Nhập là sao chép một lần. Bản gốc không đổi khi Studio làm việc |
| COL-04 | Trong Studio chỉ Writer sửa chữ (Q33). Producer, Editor góp ý trên bản gửi (GY-1..7) |
| COL-06 | Một nguyên tác tối đa 1 hợp tác `Pending` hoặc `Active` |
| COL-07 | Catalog và đầu Series ghi "Nguyên tác: <Writer>" cho Series `CoProduced`. Không xoá dữ liệu |
| COL-09 | Gửi đề nghị phải tick xác nhận: Series sản xuất thuộc Studio, không rút về; hình ảnh do Studio làm thuộc Studio |
| COL-10 | Từ `Active`, Series phía Studio không rút về. Bản gốc trong không gian cá nhân vẫn của Writer |
| COL-12 | Chấp nhận thì nhập mọi chương đã có kịch bản lưu. Chương còn trống ở lại không gian cá nhân, khi viết xong thì sang Studio qua *Gửi sang Studio*, như chương viết sau |
| COL-18 | *Gửi sang Studio* mang theo mục Bible dạng chữ mà chương dùng và Studio chưa có; mục Studio đã có thì giữ bản của Studio. Writer thấy từng chương đã ở Studio hay chưa |
| COL-14 | Mọi ảnh tải lên trong Studio thuộc Studio |
| COL-15 | `Pending` rút được; từ `Active` không rút |
| COL-16 | Sửa tên, mô tả Series: Writer sửa được Series trong không gian cá nhân của mình và Series `CoProduced` có `OriginAuthorUserId` là mình. Bìa chỉ tải được ở Series `CoProduced`, vì không gian cá nhân không tải ảnh (COL-01). Series `OwnershipMode = Studio` do Producer tạo thì Writer không sửa, giữ luật cũ (trả `403`). Cài đặt chỉ của Studio (pipeline, Phân việc, chế độ sản xuất) vẫn chỉ Producer. API trả cờ `canEditBasics` để FE ẩn, hiện |
| COL-17 | Mục Bible nhập vào ở trạng thái Nháp. Canon chỉ khoá trong Studio theo BR-06: Artist nộp concept, Editor khác người khoá. Gate 1 chỉ đòi Canon cho mục gắn vào chương, bỏ qua vai quần chúng, nên chương mẫu nên giữ ít nhân vật có tên |
| COL-19 | Kiên chốt 2026-12-22: ở không gian cá nhân, hộp tạo Series hỏi tên và tóm tắt; tóm tắt không bắt buộc, để trống thì lưu `null`. Thể loại để trống; định dạng, kiểu hiển thị, màu dùng mặc định và Producer đặt khi Series đã sang Studio. Hướng đọc không cần ở giai đoạn kịch bản: Producer bắt buộc chọn khi *Chấp nhận* hợp tác để vẽ, không lấy từ nguyên tác. Series `CoProduced` đổi được hướng đọc tới khi có chương qua Gate 1; Series do Studio tạo vẫn khoá khi đã có chương |
| COL-20 | Màn chọn khởi đầu (*Viết truyện ngay* / *Đọc truyện* / *Mở Studio*) chỉ điều hướng, không lưu nghề trên tài khoản; không chặn *Viết riêng* theo vai (COL-Q4) |

### 15.3. Phiên bản kịch bản

Đã có (SCR-23, Q25, Q29, GY-2): *Lưu* tạo `ScriptVersion` (nội dung trùng thì dùng lại), *Gửi duyệt* đánh dấu `SubmittedAt`, lịch sử dạng log, so sánh hai bản, *Khôi phục* dựng lại kịch bản và tạo **bản mới** ở đầu lịch sử, không sửa bản cũ (BR-01, BR-08), chặn khi Frozen. Góp ý gắn `ScriptVersionId`; đóng "Đã sửa" ghi `ResolvedInVersionId`.

Bổ sung:

| Mã | Luật |
|---|---|
| VER-1 | `ScriptVersion.Source`: `Save`, `Restore`, `Import`. Lịch sử hiện nhãn "Nhập từ nguyên tác", "Khôi phục từ vN" |
| VER-2 | Mỗi bản trong lịch sử hiện số góp ý mở trên bản đó và số góp ý đã sửa trong bản đó; bấm để xem |
| VER-3 | Producer, Editor xem lịch sử gồm các bản đã gửi duyệt, so sánh hai bản gửi liên tiếp |
| VER-4 | Khôi phục không mở lại góp ý đã đóng; góp ý giữ `ScriptVersionId` cũ |

Khôi phục ra bản trùng nội dung bản đã gửi thì không có gì mới để gửi: *Gửi duyệt lại* khoá, Gate 1 chạy trên bản đã gửi (Q25).

### 15.4. Chưa làm

- Kết thúc hợp tác (`Ended`), gỡ Writer, chương chưa qua Gate 1 về chỉ đọc. COL-11 (bản gốc có đề nghị Studio khác sau khi kết thúc) chờ chốt.
- *Đề xuất gộp*: sửa ở bản gốc đưa vào bản nháp chương phía Studio, Writer gửi duyệt như thường, chặn khi Frozen. Không demo.
- Nhập lại chương đã nhập, chép ngược bản sản xuất về bản gốc, chuyển giao ảnh nhân vật, điều khoản doanh thu.
- Chép biến thể nhân vật theo khung và lựa chọn cast của chương khi nhập.
- Tự nhận lời mời khi đặt mật khẩu qua link mời. Hiện người được mời đặt mật khẩu, đăng nhập rồi bấm nhận (plan 40 T6).
- Lời mời ngược chiều: Producer mời Writer mang truyện cá nhân vào hợp tác. Hiện Writer gửi đề nghị (plan 40 T17).
- Nhắn trao đổi trong đề nghị hợp tác (plan 40 T18).
- Portfolio cho Artist, Letterer (plan 40 phương án C).

