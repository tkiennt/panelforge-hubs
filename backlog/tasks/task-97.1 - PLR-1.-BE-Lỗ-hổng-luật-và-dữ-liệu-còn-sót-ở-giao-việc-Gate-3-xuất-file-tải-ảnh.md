---
id: TASK-97.1
title: >-
  PLR-1. [BE] Lỗ hổng luật và dữ liệu còn sót ở giao việc, Gate 3, xuất file,
  tải ảnh
status: In Progress
assignee:
  - '@claude'
created_date: '2026-12-25T07:35:11Z'
updated_date: '2026-12-25T08:37:47Z'
labels:
  - v3
  - PLR
  - be
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
  - docs/note/plans/04_ARTWORK_PLAN.md
  - docs/note/plans/06_RELEASE_PLAN.md
parent_task_id: TASK-97
priority: high
type: bug
ordinal: 601000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà plan 2026-12-25 thấy vài chỗ luật nghiệp vụ hở hoặc API thiếu: dời khung sau khi Phác thảo đã duyệt không báo cho công đoạn sau (ASG-04); chương không có lưới việc vẫn qua được Gate 3 với cảnh báo (REL-02); xuất file và link xem thử chỉ ra ngôn ngữ gốc (REL-05, REL-08); hai người tải cùng một ảnh mới cùng lúc thì người sau bị 409 (ART-17); chưa ai kiểm tách khung chạy trong Docker (ART-13).

Khôi phục lịch sử cốt truyện (trả về bản trước bản được chọn) chờ Kiên chốt cách chạy. Lưu snapshot trên ExportJob cần migration nên cũng chờ duyệt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Dời hoặc đổi cỡ khung sau khi Phác thảo được duyệt khiến ô công đoạn sau đã làm được đánh dấu đầu vào đã cũ, có test
- [x] #2 Cách xử lý chương không có lưới việc ở Gate 3 khớp spec V3; nếu spec không nói rõ thì ghi câu hỏi cho Kiên thay vì đổi luật
- [x] #3 API xuất file và link xem thử nhận ngôn ngữ; không truyền thì giữ kết quả như hiện nay
- [x] #4 Tải song song cùng một ảnh mới: cả hai lượt thành công và dùng chung asset
- [x] #5 Có kết quả chạy tách khung trong ảnh Docker Linux hoặc ghi rõ lý do chưa chạy được
- [ ] #6 Không thêm migration; hợp đồng API mới ghi vào task
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Nhánh feature/plr-be (worktree panelforge-agent-plr-be). Mỗi mục: test đỏ, sửa, test xanh, một commit.
1. ASG-04: UpdatePanelCoordinates dùng lại StageTask.MarkInputOutdated cho ô công đoạn sau của trang khi khung đổi sau lúc ô vẽ đầu tiên đã duyệt.
2. REL-02: đối chiếu spec V3 và plan 06; chỉ đổi thành chặn nếu spec nói rõ.
3. REL-05, REL-08: thêm tham số ngôn ngữ tùy chọn, không migration.
4. ART-17: UploadArtwork dùng lại asset đã có khi trùng băm song song.
5. ART-13: chạy OpenCvPanelSplitter trong ảnh Linux nếu bật được Docker.
6. Phần BE của TASK-97.6.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
**Kết quả ngày 2026-12-25, nhánh `feature/plr-be`, chưa gộp vào `trungkien`, chưa push**

- **REL-05 / REL-08** (`4b3a211f`): xuất file và link xem thử nhận ngôn ngữ ấn bản. Kiên duyệt thêm cột ngày 2026-12-25 (trả lời trong phiên plr-be). Job và link lưu snapshot của ấn bản lúc tạo, nên ảnh, khung, phiên bản canvas và lớp chữ không đổi khi ấn bản mở lại hoặc nghiệm thu lần nữa. Mở lại một ấn bản sẽ thu hồi link xem thử còn hiệu lực của riêng ấn bản đó, giống khi mở lại chương (BR-17).
- **ASG-04** (`89bc757d`): dời/đổi cỡ khung, thay bố cục hoặc áp khung mẫu sau khi Phác thảo đã duyệt thì đánh dấu ô công đoạn sau của đúng các khung đó và báo người giữ việc một lần. Lưu lại toạ độ cũ thì không đánh dấu. Test đỏ trước, xanh sau.
- **REL-02** (`b220a0e9`): `PAGES_WITHOUT_WORK` giờ chặn duyệt (409). Căn cứ: spec V3 dòng 603 "100% trang Approved | Gate 3" và BR-12 của V2.6. Chương cũ không có lưới phải tạo lưới, giao và duyệt việc trước khi duyệt chương. Nhánh chương AI cũ chưa có lưới giữ nguyên.
- **ART-17** (`efd7f99b`): hai lượt tải cùng file mới vào hai chỗ khác nhau đều thành công, chung một asset, quota tính một lần. Hai lượt vào cùng trang và công đoạn thì người sau vẫn nhận 409 như trước (BR-11). Đã chạy đua trên Postgres 18 tạm.
- **ART-13**: chưa chạy tách khung trong Docker. Docker Desktop không bật và máy chỉ còn khoảng 4 GB RAM, bật WSL cùng build image có nguy cơ làm treo các server đang chạy. Đã kiểm tĩnh: `libOpenCvSharpExtern.so` có mặt trong bản build linux-x64, chỉ cần glibc 2.27, GLIBCXX 3.4.22 và thư viện C/C++ chuẩn, không cần GTK hay FFmpeg. Việc này chưa thay được một lần chạy thật.

**Migration (Kiên đã duyệt)**

`20261225081046_AddSnapshotToExportJobsAndPreviewLinks`: thêm `chapter_snapshot_id uuid NULL` vào `export_jobs` và `preview_links`, kèm index và khoá ngoại tới `chapter_snapshots` (Restrict). Dữ liệu cũ giữ null = bản gốc. CHƯA áp lên DB dev hay VM: phải áp trước khi chạy bản mã này, nếu không mọi truy vấn hai bảng này sẽ lỗi. Tiêu chí #6 bỏ dấu vì phần "không thêm migration" không còn đúng sau khi Kiên duyệt; phần hợp đồng API đã ghi bên dưới.

**Hợp đồng API, ĐÃ có trong mã. FE chưa nối.**

`POST /api/chapters/{chapterId}/exports`

Body: `{ "presetCode": "PDF", "languageCode": "en" }`

`POST /api/chapters/{chapterId}/preview-links`

Body: `{ "recipientEmail": "khach@example.com", "expiresInHours": 72, "languageCode": "en" }`

- `languageCode` không bắt buộc. Bỏ trống hoặc "vi" = bản gốc, chạy như trước.
- Mã lỗi thêm cho cả hai: 400 mã ngôn ngữ không hợp lệ; 404 chương chưa có ấn bản đó; 409 ấn bản chưa Approved/Published, chưa có snapshot, hoặc manifest không khớp hash. Các mã lỗi cũ giữ nguyên, kể cả điều kiện trạng thái của chương.
- DTO trả về thêm `languageCode` (null = bản gốc): bản xuất (tạo, danh sách, huỷ), link xem thử (tạo, danh sách) và nội dung khi mở link.
- Tên file của ấn bản dịch có thêm mã ngôn ngữ, vd `Đèn biển - Chuong 2 - en.pdf`. File OPEN_JSON có thêm trường `snapshot.languageCode`, kể cả bản gốc.
- Tên truyện và tên chương trong file và trang xem thử vẫn là tên gốc, chưa dùng tên bản địa hoá.

**Kiểm tra**

- REL-05/REL-08: 6 test mới đỏ trước khi sửa. Sau khi sửa, 312/312 test liên quan đạt, có Postgres 18 tạm chạy toàn bộ chuỗi migration. Build cả solution 0 lỗi, EF báo không còn thay đổi model.
- Các mục trước: 519 test liên quan, 518 đạt, 1 lỗi do dữ liệu mẫu của test tích hợp duyệt chương; đã sửa và chạy lại 4 test Postgres của hai lớp liên quan, cả 4 đạt.
- Không chạy cả bộ test.

**Quyết định 2026-12-25 (trả lời trong phiên plr-be):** giữ luật chặn duyệt ở Gate 3 khi trang chưa có việc trong lưới (REL-02, `b220a0e9`), áp dụng cả cho chương cũ. Không đổi mã.
<!-- SECTION:NOTES:END -->
