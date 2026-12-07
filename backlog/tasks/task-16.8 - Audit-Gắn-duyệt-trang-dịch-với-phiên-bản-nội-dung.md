---
id: TASK-16.8
title: '[Audit] Gắn duyệt trang dịch với phiên bản nội dung'
status: Done
assignee:
  - codex
created_date: '2026-12-01T05:51:15Z'
updated_date: '2026-12-07T04:31:41Z'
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
- [x] #1 Kiểm tra phiên bản nguồn/lớp dịch khi duyệt nội dung; phủ TR-05–07, HP-03; dữ liệu cũ vẫn đọc được.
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
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Bản nộp lưu phiên bản stream trang và fingerprint của lớp dịch. Duyệt trang, duyệt cả ấn bản và snapshot Producer đều kiểm tra nội dung đã nộp. Nguồn Original đổi chỉ cảnh báo theo BC-01. Migration thêm hai cột nullable để bảo toàn bản cũ. Đã chạy TR-05–07 và HP-03 trong bộ 269 test backend Release, đồng thời kiểm tra SQL migration.
<!-- SECTION:FINAL_SUMMARY:END -->
