---
id: TASK-16.15
title: '[Audit] Khép khoảng trống kiểm thử và tài liệu workflow'
status: Done
assignee:
  - '@claude'
created_date: '2026-12-01T05:51:33Z'
updated_date: '2026-12-07T07:41:13Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.8
  - TASK-16.11
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 106000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-3.1/9.1/9.2; 9.3 tùy chọn theo môi trường. TASK-10.11/10.13 sở hữu QA dịch; TASK-2.4 sở hữu kiểm tra đầu-cuối bàn giao chương. Ưu tiên SEC/HP, rồi các ca thiếu khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `TEST_COVERAGE_MATRIX.md` cập nhật lại theo test hiện có (nhiều dòng MISSING đã có test)
- [x] #2 Có test TR-05, HP-03, PP-06, PP-07 (sau khi TASK-16.8 và TASK-16.11 xong)
- [x] #3 `CODEBASE_MAP.md` và `CODEBASE_INDEX.json` không còn trỏ tới file không tồn tại (vd `ProjectDetailView.tsx`)
- [x] #4 Glossary mục Publisher và trạng thái ấn bản khớp Q44 và BC-10
- [x] #5 Gỡ `NewPageCardModal` và các route `ReviewView` trùng nếu không còn dùng
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đối chiếu nguyên nhân AR-06 với lịch sử test. Kiểm lại nhóm SEC, HP, TR theo module và bổ sung hồi quy nếu thiếu. Cập nhật ma trận, Codebase Map, glossary và phần triển khai BR-34.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-3.1 xong (a263c0d3 sửa test thông báo nhóm). IMP-9.1 chưa làm: TEST_COVERAGE_MATRIX còn thiếu TR-02/05/08/09/11/12, HP-03..06, SEC-02..05. IMP-9.2 làm một phần: nhật ký quyết định 02/12 và 03/12 đã vào Master Spec (hub c23ce7c); Codebase Map còn `ProjectDetailView.tsx` cũ, glossary chưa có bảng tên trạng thái. IMP-8.9 (thuộc 16.6/16.7) còn: `NewPageCardModal`, `chapterEditionService.publishEdition`, route ReviewView và route cài đặt ngân hàng trùng.

2026-12-07 rà soát: viết lại AC theo phần còn thiếu. Đã xong: IMP-3.1 (`a263c0d3`); nhiều ca thiếu đã có test (`EditionHandoverTests.cs` HP-01..05, `BibleHandlerRoleAndChapterGuardTests.cs` SEC-02, `SeriesRoleGateFilterTests.cs`, `ArtworkUploadTests.cs`, `TranslationQuotaUnsetTests.cs`, `TranslationProviderHttpTests.cs`); Nhật ký quyết định đã có Q40–Q46; IMP-8.9 gỡ `publishEdition` và gộp route cài đặt ngân hàng (`routes.tsx:1048`). Còn: ma trận test chưa cập nhật từ 01/12; `CODEBASE_MAP.md:14`, `CODEBASE_INDEX.json:68` còn `ProjectDetailView.tsx`; glossary dòng 41 còn 'Publisher 1 tài khoản duy nhất' và 'không có lệnh trả về'; `NewPageCardModal.tsx` còn trong `GlobalModals.tsx`; `ReviewView` gắn ở 3 route (`routes.tsx:1433-1455`).

07/12 gộp origin/trungkien với rà soát local: remote (codex) đóng Done theo AC gộp cũ, local đã tách AC chi tiết. Đạt #1, #2 (ma trận có TR-05, HP-03, PP-06, PP-07), #4 (glossary không còn 'Publisher 1 tài khoản duy nhất'). Còn #3: `CODEBASE_MAP.md:14` và `CODEBASE_INDEX.json:68` vẫn trỏ `ProjectDetailView.tsx`, file này không còn trong FE. Còn #5: `NewPageCardModal.tsx` vẫn còn, `ReviewView` vẫn gắn ở 3 route (`routes.tsx:1422-1444`). Tạm để In Progress.

07/12 (claude) xong #3, #5. #3: sửa .agents/CODEBASE_MAP.md và CODEBASE_INDEX.json theo code hiện tại (ProjectDetailView/ProjectMembersView/project.service -> SeriesOverviewView/SeriesCrewView/SeriesSettingsView; ProducerWorkspaceView -> ChapterProductionView; LetteringWorkspace -> LettererDeskView; ExportView -> ChapterExportPanel; FrameTemplateModal, UploadPagesModal, NotificationBell, Asset.cs, Notification.cs, PreviewLink.cs theo đường dẫn mới; bỏ các màn review/preview và auth_modal_sheet đã gỡ khỏi mobile). Script kiểm mọi đường dẫn trong hai file: không còn file thiếu. #5 (FE ee9e5648): gỡ NewPageCardModal (gắn ở GlobalModals nhưng không chỗ nào mở) và route review/:taskId không có chương; buildTaskReviewUrl bắt buộc chapterId. Hai route ReviewView còn lại đều đang dùng (chapters/:id/review cho thông báo nhất quán, chapters/:id/review/:taskId cho Việc của tôi). tsc sạch, vitest src/app + shared/lib xanh (App.test.tsx lỗi 4 ca có sẵn trước thay đổi).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
AR-06 là assertion còn dùng văn bản thông báo cũ, đã được sửa ở BE b81e9c07. Đã chạy kiểm thử theo module SEC, HP, TR và PP, bổ sung hồi quy HP-06 cho ấn bản dịch chưa bàn giao. Cập nhật ma trận kiểm thử, Codebase Map, glossary theo Q44 và nhật ký BR-34. Backend Release đạt 269 ca. Kiểm tra E2E bàn giao vẫn theo TASK-2.4 và tích hợp Postgres IMP-9.3 tùy chọn.
<!-- SECTION:FINAL_SUMMARY:END -->
