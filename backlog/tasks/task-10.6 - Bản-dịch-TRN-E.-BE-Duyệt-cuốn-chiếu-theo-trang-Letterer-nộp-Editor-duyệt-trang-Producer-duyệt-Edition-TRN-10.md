---
id: TASK-10.6
title: >-
  [Bản dịch] TRN-E. [BE] Duyệt cuốn chiếu theo trang: Letterer nộp, Editor duyệt
  trang, Producer duyệt Edition (TRN-10)
status: Done
assignee:
  - '@agy'
created_date: '2026-11-30T06:41:19Z'
updated_date: '2026-12-05T08:54:24Z'
labels:
  - translation
  - backend
dependencies:
  - TASK-10.3
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 260000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã chốt (TASK-10.1, quyết định 9): Letterer nộp từng trang, Editor duyệt từng trang, Producer duyệt cả Edition. Quyết định này thay luật BR-34 hiện tại (chương gốc phải duyệt mới được dịch). Hiện Editor duyệt CẢ ấn bản (`POST .../editions/{lang}/review`, ReviewReject → Draft). Chi tiết ở Implementation Plan.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Trang đủ điều kiện Pencil và quyền ghi có thể dịch và nộp trước khi chương gốc được duyệt.
- [x] #2 Pending hoặc tràn chữ cứng chặn nộp; nguồn đổi chỉ cảnh báo trong lúc chờ BC-01.
- [x] #3 Editor không tự duyệt trang mình nộp (403); trả sửa bắt buộc note
- [x] #4 Producer không Approve Edition khi còn trang chưa Approved hoặc chương gốc chưa ChapterApproved (409)
- [x] #5 Sửa lớp dịch đã duyệt làm mất duyệt và gửi thông báo; riêng nguồn đổi không tự hạ duyệt.
- [x] #6 Test API 200/403/409 cho submit/review/approve
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đã chốt duyệt theo trang (TASK-10.1 quyết định 4, 5, 6, 9). **Thay luật BR-34 hiện tại**:
- Đổi `EditionWorkGuard`: trang đã qua Gate 2 ở bản gốc là dịch/nộp được, không cần chương gốc ChapterApproved. Xem lại cách rẽ nhánh (BaseSnapshotId/Open hiện lấy snapshot chương đã duyệt) — với rolling cần lấy theo trang tại thời điểm qua Gate 2.
- Entity PageTranslationReview (edition, page, status NotStarted/InProgress/Submitted/Approved/ReworkRequired, submitted_by, reviewed_by, review_note, xmin).
- `POST api/chapters/{chapterId}/editions/{lang}/pages/{pageId}/submit` (chỉ Letterer được giao): mọi element có disposition hợp lệ, không Stale, không hard overflow.
- `.../pages/{pageId}/review` (Editor): Approved/ReworkRequired, note bắt buộc khi trả sửa, chặn reviewed_by = submitted_by, chặn khi còn blocking.
- Edition Draft → InReview khi trang đầu được nộp; giữ EditorApproved khi Editor duyệt hết trang (hoặc bỏ nếu thừa).
- Producer Approve Edition: 100% trang Approved + chương gốc ChapterApproved; HandOff cho Publisher như luồng bàn giao chương hiện có (TASK-2).
- Kịch bản/bóng gốc đổi → bóng dịch liên quan Stale, trang Approved chuyển về cần xử lý lại (không giữ Approved).
- Gỡ submit/review cả ấn bản cũ (hoặc giữ tạm cho FE cũ tới khi E12 xong).
- Submit endpoint hiện mở cho Producer/Artist/Letterer/Writer → chỉ Letterer.

Chốt sau TASK-10.5 bằng kiểm thử API mã phản hồi và các test nghiệp vụ đã có: cổng Pencil/Original Letter, duyệt cuốn chiếu, Producer nghiệm thu, nguồn đổi chỉ cảnh báo, sửa bản dịch hạ duyệt và gửi thông báo.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11 Kiên chốt cho Letterer (TASK-11, quyết định 5.2): nộp bản dịch từng trang; giao agy làm task này trên worktree BE riêng (nhánh trungkien-letterer-api, cùng lt-be1), Kiên kiểm thử trước khi merge, không push. Nếu TASK-10.3 (TranslationDisposition) chưa có: điều kiện nộp trang tạm = mọi bóng của trang có chữ dịch, không Stale, không hard overflow; ghi rõ chỗ thay khi 10.3 lên. FE dùng ở TASK-11 lt-02 (L06) và lt-05 (L12).

30/11 19:50 agy trn-e xong: 677aeaa1 trên trungkien-letterer-api (entity PageTranslationReview + migration AddPageTranslationReview, 4 endpoint pages/{pageId}/submit|recall|review + GET pages, EditionWorkGuard rolling, Producer approve cần 100% trang). Review (subagent, build 0 lỗi, 34/34 test lớp liên quan): CHƯA ĐẠT. Nặng: sửa/xoá bóng gốc khi ấn bản EditorApproved gọi SubmitTranslation → 409/500; endpoint cả ấn bản cũ (E12) ra 500 khi có trang Approved / ấn bản InReview; ghi bóng dịch không kiểm Gate 2 và trạng thái trang. Vừa: sửa PanelForgeDbContextFactory ngoài phạm vi (catch rỗng, chuỗi kết nối cứng) → revert; AC#5 thiếu thêm bóng/ScriptLine, Reopen bỏ qua trang Submitted; N+1 GetEditionPages; trang thêm sau Open bị chặn vĩnh viễn (cần rẽ nhánh lười); approve bỏ qua kiểm tra khi chưa có review. Bản sửa: .agy-briefs/trn-e-fix.md (12 mục), agy trn-e-fix, hàng đợi 5 sau prod-testfix.

30/11 22:0x: trn-e-fix (1adc83c6) — factory đã revert, 166/166 test lớp liên quan xanh, 7/12 mục đúng. CHƯA ĐẠT: GET pages/workspace ghi event Marten (rẽ nhánh lười trong query); helper EditionSourceInvalidation tự SaveChanges → ScriptLineRules commit sớm thay đổi của handler gọi; Marten trước EF không nguyên tử; Upsert/Remove hạ Approved trước khi kiểm version; N+1 còn (Marten từng trang, workspace query); review cũ lên EditorApproved khi mới duyệt một phần. Bản sửa .agy-briefs/trn-e-fix2.md, hàng đợi 7 sau lt-01. Quyết định chờ Kiên: ghi bóng dịch khi ấn bản EditorApproved (hạ duyệt); trang không StageTask/Assignment chờ ChapterApproved.

30/11 22:3x: trn-e-fix2 xong (22814b12): query không còn ghi (Claude kiểm: không còn Ensure/Save trong 2 query), helper không tự SaveChanges (chỉ SaveWithRetryAsync do handler gọi sau Marten), Upsert kiểm version trước khi hạ duyệt, AddElement chỉ với loại element mang chữ, nạp batch trang (GetManyAsync), review cũ chỉ lên EditorApproved khi 100% trang. Nghiệm thu gộp với trn-e-fix3 (đang chạy) bằng một lượt review.

30/11 23:0x: review gộp trn-e-fix2 (22814b12) + trn-e-fix3 (6ace644c): build 0 lỗi, 178/178 test, không migration mới, factory không đổi. QU 12 (thông báo) và 15 (phân công) đạt. CHƯA ĐẠT: lớp ảo trả ElementId = Guid.NewGuid() → Upsert 409 hoặc bóng trùng; GetManyAsync Task.WhenAll trên cùng IDocumentSession; mở ấn bản (QU 14) nhận công đoạn vẽ bằng slug và fallback lấy PipelineStages mọi workspace (rò tenant); code Gate 2 chết; ScriptLineRules nạp mọi trang mỗi lần sửa. Bản sửa .agy-briefs/trn-e-fix4.md, hàng đợi 10 sau lt-01-fix. Chờ Kiên xác nhận: Admin được mở/đổi người làm; chỉ đổi người làm khi ấn bản Draft.

30/11 23:5x: agy hết hạn mức giữa lượt trn-e-fix4 (Kiên báo). Claude dừng hàng đợi, sao lưu code dở (.agy-runs/trn-e-fix4-paused-20261130) rồi tự làm (Claude tự code, agy hết hạn mức): commit 1e490922 — id lớp ảo = id bóng gốc + Page.FindTranslationElement (một chỗ), GetManyAsync thành extension tuần tự (bỏ nhánh null), mở ấn bản dùng TaskGridRules.LoadStagesAsync (bỏ dò slug, bỏ fallback mọi workspace), gỡ code Gate 2 chết, ScriptLineRules nạp trang theo lô. Build 0 lỗi, 180/180 test (thêm 2 test). Hợp đồng API cuối: .agy-out/trn-e-fix4.md. Còn chờ Kiên: Admin mở/đổi người làm; chỉ đổi khi Draft. AC còn lại theo TASK-10.3 (disposition) chưa làm.

01/12 06:1x: Kiên chốt: Admin nền tảng KHÔNG được tác động lên ấn bản (Admin là bên bán dịch vụ cho Producer/Studio). BE trungkien cfedd6d6: bỏ quyền Admin ở mở ấn bản và đổi người dịch (IsProducerOrAdminAsync → IsSeriesProducerAsync), thêm test PlatformAdmin_CannotOpenEdition_OrChangeAssignee; 67/67 test edition đạt. Còn chờ: chỉ đổi người dịch khi ấn bản Draft (code hiện đang áp dụng).

IMP-4.2 phối hợp TASK-16.8. Quyết định 01/12 thay mốc Gate 2 cũ bằng mốc Pencil và quyền ghi theo trang TASK-10.14. Nguồn đổi chỉ cảnh báo; sửa chính lớp dịch vẫn hạ duyệt và thông báo theo QĐ 12. Chờ BC-01 tại TASK-16.1 trước khi đổi chính sách stale.

03/12 đồng bộ theo TASK-16.1 (BC-01 đã chốt): AC#2 bỏ vế "trong lúc chờ BC-01", nguồn đổi chỉ cảnh báo là quyết định cuối. Dòng kế hoạch "Kịch bản/bóng gốc đổi → bóng dịch Stale, trang Approved chuyển về cần xử lý lại" đã bị thay: nguồn đổi không hạ trạng thái trang đã duyệt; chỉ ReopenChapter bắt soát lại trước bàn giao, và sửa nội dung bản dịch đã duyệt thì phải duyệt lại.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Duyệt cuốn chiếu theo trang. Mở dịch sau Pencil được Editor duyệt và Letterer Original nộp, độc lập với nghiệm thu chương gốc. Pending/tràn chữ cứng chặn nộp; nguồn đổi chỉ cảnh báo. Editor không tự duyệt, trả sửa cần lý do. Producer nghiệm thu khi đủ trang đạt và chương gốc đã duyệt. Sửa lớp dịch hạ trạng thái và thông báo đúng người. 42 test backend theo phạm vi đạt, gồm các phản hồi API 200, 403 và 409.
<!-- SECTION:FINAL_SUMMARY:END -->
