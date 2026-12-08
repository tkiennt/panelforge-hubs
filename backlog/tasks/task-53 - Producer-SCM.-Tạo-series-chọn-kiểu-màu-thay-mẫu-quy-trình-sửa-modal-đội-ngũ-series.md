---
id: TASK-53
title: >-
  [Producer] SCM. Tạo series chọn kiểu màu thay mẫu quy trình, sửa modal đội ngũ
  series
status: Done
assignee: []
created_date: '2026-12-07T04:21:16Z'
updated_date: '2026-12-07T04:51:48Z'
labels:
  - producer
  - fe
  - be
dependencies: []
references:
  - TASK-36
  - panelforge-fe/src/shared/views/studio-overview/SeriesModals.tsx
  - panelforge-fe/src/roles/producer/modals/SeriesMembersModal.tsx
  - >-
    PanelForge_FA26SE251/src/PanelForge.Application/Features/Series/Common/SeriesPipelineFactory.cs
priority: medium
type: enhancement
ordinal: 366000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu 2026-12-07 cho modal Producer tạo series:
- Ô "Mẫu quy trình sản xuất" (chọn PipelineTemplate) khó hiểu với Producer. Thay bằng câu hỏi Producer thật sự cần trả lời: truyện có màu, không màu, hay chỉ màu N trang đầu mỗi chương. Kiên chốt: kiểu "màu trang đầu" nhập luôn số trang N ngay lúc tạo series; N trang đầu mỗi chương tự là trang màu, không cần đánh dấu ở modal Bắt đầu sản xuất.
- Bật AI sinh ảnh thì không cần chọn mẫu quy trình: chỉ ẩn ô mẫu quy trình, vẫn giữ lựa chọn màu.
- Modal "Đội ngũ sản xuất Series" còn lỗi giao diện; Claude rà trên app local và liệt kê lỗi cụ thể ở subtask.

Quyết định này đổi một phần chốt 2026-12-03 của TASK-36 (không cấu hình màu lúc tạo series). Hiện BE tắt Color theo heuristic format chứa "MANGA".
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer tạo series chọn được một trong ba kiểu: có màu, không màu, màu N trang đầu (nhập N)
- [x] #2 Việc Color trên lưới việc chỉ sinh cho trang màu theo kiểu đã chọn
- [x] #3 Bật AI sinh ảnh thì ô mẫu quy trình ẩn, lựa chọn màu vẫn hiện
- [x] #4 Modal đội ngũ sản xuất series hết các lỗi giao diện đã liệt kê
- [x] #5 TASK-36 và Nhật ký quyết định ghi nhận thay đổi chốt màu
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Chia 3 subtask, chạy song song, mỗi agent một worktree, không chung file:
- TASK-53.1 BE (Claude): ColorMode + ColorFirstPageCount trên Series, migration, CreateSeries, SeriesPipelineFactory, GenerateStageTasks. Sandbox panelforge-agent-task-53-1.
- TASK-53.2 FE modal tạo series (Codex): sandbox panelforge-agent-task-53-2.
- TASK-53.3 FE modal đội ngũ (agy): Claude rà trên app local, liệt kê lỗi, giao agy. Sandbox panelforge-agent-task-53-3.
Claude review mọi diff, kiểm tra hẹp, gộp vào trungkien (BE, FE), không push. Cuối cùng ghi chú TASK-36 + Nhật ký quyết định spec.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 Claude: 3 subtask Done và gộp vào trungkien (chưa push). BE: 2080135b + 2412a36d, merge 4529c788. FE: 48f16f4f (Codex) merge 68c75434; 612d8979 (agy) merge 54612347. Spec: thêm Q46 vào Nhật ký quyết định, gạch phần chọn trang màu ở khối chốt 2026-12-03; TASK-36 có ghi chú. Đã dọn worktree panelforge-agent-task-53-1/2/3 và nhánh feature/task-53-*.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Producer tạo series chọn kiểu màu (không màu / có màu / màu N trang đầu) thay cho ô mẫu quy trình. Bật AI sinh ảnh thì ẩn ô mẫu quy trình. Lưới việc chỉ sinh việc Color cho trang màu, và trang không màu không kẹt chờ Color (BR-19 xét theo từng trang). Modal Đội ngũ sản xuất Series hết 5 lỗi giao diện. Kiểm tra: tsc, vitest đúng file và dotnet test lọc TaskGrid/Series đều xanh; ESLint không chạy được do ESLint v10 trong node_modules dùng chung. Còn mở: EditSeriesModal chưa đổi được kiểu màu; nếu studio không có mẫu quy trình mặc định thì pipeline dự phòng không có công đoạn Color; DB deploy cần migration AddSeriesColorMode; chưa xem lại hai modal trên trình duyệt sau khi gộp.
<!-- SECTION:FINAL_SUMMARY:END -->
