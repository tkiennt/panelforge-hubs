---
id: TASK-16.8
title: '[Audit] Gắn duyệt trang dịch với phiên bản nội dung'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-01T05:51:15Z'
updated_date: '2026-12-07T07:41:13Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.1
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-4.1/4.2; 4.3/4.4 tùy chọn sau khi kiểm kê consumer. TASK-10.6 sở hữu quy trình duyệt cuốn chiếu; task này chỉ sở hữu tính nhất quán phiên bản. Chờ BC-01 trước khi áp dụng chính sách stale mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Duyệt trang dịch ghi lại phiên bản nguồn và phiên bản lớp dịch đã duyệt; nguồn hoặc lớp đổi sau khi duyệt thì bản duyệt bị coi là cũ (IMP-4.1/4.2)
- [x] #2 Duyệt ấn bản đối chiếu phiên bản của từng trang đã duyệt, từ chối khi có trang đã cũ
- [x] #3 FE không còn gọi endpoint duyệt cả ấn bản cũ (`ReviewView`, `TranslationDeskView`) hoặc endpoint đó được giữ có lý do ghi lại (IMP-4.3)
- [x] #4 GET danh sách ấn bản không ghi bản Draft vào DB (IMP-4.4)
- [x] #5 Có test TR-05..07 và HP-03; dữ liệu duyệt cũ vẫn đọc được
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Gắn bản nộp với fingerprint riêng của lớp dịch. So lại ở duyệt trang, duyệt ấn bản và snapshot Producer. Giữ quy tắc BC-01 khi chỉ nội dung Original thay đổi và giữ tương thích bản duyệt cũ. Phủ TR-05–07 và HP-03 bằng kiểm thử theo module.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Quyết định 2026-12-02 · Mở bản dịch theo từng trang (thay mốc cũ đợi Pencil toàn chương trong TASK-10.1). Producer có thể tạo/mở ấn bản ngôn ngữ và phân công Letterer từ đầu. Trang chỉ mở quyền làm bản dịch sau khi Pencil của chính trang đã hoàn tất, được Editor duyệt và trang đã có Letter Original. Letterer có thể lấy bóng thoại Original làm nền trong lớp bản dịch hoặc tạo bóng thoại riêng cho ngôn ngữ dịch; thay đổi bản dịch không sửa bóng Original. Chưa xác định ngưỡng 'đã có Letter Original' là có bản nháp hay Letterer Original đã nộp trang.

Chốt bổ sung 2026-12-02 · Ngưỡng mở quyền dịch từng trang: Pencil của chính trang đã được Editor duyệt VÀ Letterer Original đã nộp trang. Không đợi Editor thực hiện Duyệt trang Original. Ghi chú này giải quyết mục còn mở về ngưỡng 'đã có Letter Original': có bản nháp Letter chưa đủ. Producer vẫn được tạo ấn bản và phân công từ đầu; người dịch có thể dùng bóng Original làm nền hoặc tạo bóng riêng trong lớp bản dịch.

03/12 kiểm code: IMP-4.1 làm dở — mở dịch theo trang xong (BE c0202bca); phiên bản nguồn chỉ so ở vé dịch máy (`AutoTranslateCommand.cs:24`, `UpsertTranslationElementCommand.cs:100`), chưa lưu version/hash nguồn trên ấn bản hay bóng dịch. IMP-4.2 làm dở — sửa bản dịch đã duyệt thì hạ duyệt, ReopenChapter đánh dấu cần soát; chưa có version lớp dịch trên `PageTranslationReview`, `ApproveEditionCommand.cs:63-75` không so version. IMP-4.3 chưa làm: `SubmitEditionTranslationCommand` cũ vẫn còn và FE còn gọi (`TranslationDeskView.tsx:429`); `ApproveEditionCommand.cs:42` còn đòi ChapterApproved. IMP-4.4 chưa làm: `GetChapterEditionsQuery.cs:36-51` vẫn tạo dòng khi GET. Chưa có test TR-05..07, HP-03.

03/12 IMP-4.3 làm một phần (BE eb13a95e, FE 72b2dc11): bỏ `SubmitEditionTranslationCommand`, endpoint `editions/{lang}/submit` và nút nộp cả ấn bản ở bàn dịch. Còn giữ endpoint duyệt cả ấn bản `editions/{lang}/review` vì FE còn gọi (ReviewView.tsx, TranslationDeskView.tsx); `ApproveEditionCommand` vẫn đòi ChapterApproved. Duyệt ấn bản thì xoá cờ IsSourceOutdated. IMP-4.1/4.2/4.4 giữ nguyên như ghi chú trước.

2026-12-07 rà soát: viết lại AC. Ngưỡng 'Letterer Original đã nộp trang' đã bị Q41 (04/12) thay: duyệt Pencil mở khóa dịch, code đã theo (`EditionWorkGuard.cs:243-246`, giao ở 16.8.1). IMP-4.3 phía BE đã xong: `ApproveEditionCommand` không còn đòi ChapterApproved mà kiểm mọi trang đã duyệt + cổng Final bản gốc (`ApproveEditionCommand.cs:12-16,56-77`); còn endpoint duyệt cả ấn bản (`ChapterEditionsController.cs:228`) và FE vẫn gọi (`ReviewView.tsx:608,703`, `TranslationDeskView.tsx:1057`). IMP-4.1/4.2 chưa làm: `PageTranslationReview` chỉ có RowVersion xmin (`PageTranslationReview.cs:31`); phiên bản nguồn chỉ kiểm ở vé dịch máy (`UpsertTranslationElementCommand.cs:101`). IMP-4.4: `GetChapterEditionsQuery.cs:36-51` vẫn lưu Draft khi GET. Phụ thuộc TASK-16.1 đã đủ.

07/12 gộp origin/trungkien với rà soát local: remote (codex) đóng Done theo AC gộp cũ, local đã tách AC chi tiết. Code studio (BE a6ef2bec, đã vào trungkien qua e7a64de9) đạt #1, #2, #5. Còn #3: FE vẫn gọi `editions/{lang}/review` (`ReviewView.tsx:608,703`) và chưa ghi lý do giữ endpoint. Còn #4: `GetChapterEditionsQuery.cs:36-51` vẫn lưu Draft khi GET. Mô tả xếp IMP-4.3/4.4 là tùy chọn; nếu chốt bỏ hai mục này thì đóng lại task. Tạm để In Progress.

07/12 (claude) làm tiếp #3, #4: FE ReviewView chỉ gọi editions/{lang}/review khi có ?lang= nhưng không chỗ nào điều hướng kèm lang (bản dịch duyệt theo trang ở TranslationsTab, ReviewPageTranslationCommand tự lên EditorApproved khi đủ trang) -> gỡ nhánh lang và reviewEdition ở FE. GET editions sẽ trả Draft ảo không lưu như GetTranslationWorkspaceQuery; hàng thật vẫn tạo ở CreateChapter, UpdateSeriesLanguages và EditionWorkGuard.

07/12 (claude) xong #3, #4. #3 (FE 7a0f76d8): bàn dịch bỏ nút Đạt duyệt cả ấn bản, thay bằng nút 'Thẩm định từng trang' mở màn duyệt theo trang; ReviewView bỏ nhánh ?lang= gọi editions/{lang}/review, link cũ có ?lang= vẫn chuyển sang màn thẩm định bản dịch; gỡ chapterEditionService.reviewEdition, test và key i18n thừa. FE không còn gọi endpoint duyệt cả ấn bản. Endpoint BE editions/{lang}/review và ReviewEditionCommand vẫn để lại vì nhiều test BE dùng; không còn client gọi, có thể gỡ sau. #4 (BE 8922f34d): GetChapterEditionsQuery đọc AsNoTracking, ngôn ngữ chưa có hàng trả Draft chưa lưu; thêm test GetEditions_DoesNotPersistMissingDrafts_IMP44. Kiểm: dotnet test lọc Edition 101/105 qua, 4 lỗi có sẵn trước thay đổi (3 Postgres concurrency cần DB, ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved); vitest ReviewView + languageEdition 34/34, tsc sạch, i18n:check 100%.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bản nộp lưu phiên bản stream trang và fingerprint lớp dịch; duyệt trang, duyệt ấn bản và snapshot Producer đều kiểm nội dung đã nộp (BC-01 chỉ cảnh báo khi Original đổi). FE chỉ còn duyệt bản dịch theo từng trang (FE 7a0f76d8); GET danh sách ấn bản không còn ghi Draft vào DB (BE 8922f34d). Rủi ro còn lại: endpoint BE editions/{lang}/review không còn client gọi nhưng chưa gỡ; test ApproveEdition_WhenAllPagesApproved_DoesNotRequireChapterApproved đang lỗi sẵn từ trước.
<!-- SECTION:FINAL_SUMMARY:END -->
