---
id: TASK-53.3
title: '[Producer] SCM-TEAM. Sửa lỗi giao diện modal Đội ngũ sản xuất Series'
status: Done
assignee:
  - agy
created_date: '2026-12-07T04:25:23Z'
updated_date: '2026-12-07T04:51:36Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/producer/modals/SeriesMembersModal.tsx
  - PanelForge_FA26SE251 commit 441760ab
parent_task_id: TASK-53
priority: medium
type: bug
ordinal: 377000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Claude rà modal SeriesMembersModal trên app local 2026-12-07 (KomaForge / Trang Giấy Trắng, tài khoản producer seed). Lỗi thấy được:
1. Cột ứng viên liệt kê Publisher của studio (Grace Publisher) kèm ô chọn vai sản xuất; BE từ chối (spec Q44: Publisher là vai cấp studio, không gán vào series).
2. Ô chọn vai của mọi ứng viên mặc định "Họa sĩ (Artist)", kể cả người có vai studio Writer/Letterer/Editor.
3. Mỗi lần mở modal gọi GET /api/workspaces/{id}/publishers, endpoint đã bị bỏ ở BE 441760ab nên 404.
4. Chữ vai thô tiếng Anh trong giao diện tiếng Việt: thẻ vai ứng viên ("Writer"), ô lọc vai ("Producer", "Writer"...), nhãn "Publisher" ở khối publisher.
5. Cỡ chữ text-[10.5px] dưới mức tối thiểu text-xs của DESIGN_RULES (3 chỗ); email bị cắt ở thẻ thành viên mà không có cách xem đủ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Publisher của studio không còn trong cột ứng viên
- [x] #2 Vai mặc định của ứng viên theo vai studio nếu là Writer/Artist/Letterer/Editor, còn lại Artist
- [x] #3 Mở modal không còn gọi endpoint /publishers; Publisher của studio vẫn hiện chỉ đọc từ danh sách thành viên studio
- [x] #4 Mọi nhãn vai qua i18n vi/en, không còn chữ vai thô
- [x] #5 Không còn text-[10.5px]; email bị cắt có title đầy đủ
- [x] #6 Test SeriesMembersModal cập nhật và xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
agy chạy brief `.agy-briefs/agy-task-53-3.md` trong sandbox `panelforge-agent-task-53-3/panelforge-fe` (nhánh feature/task-53-3-fe). Chỉ sửa SeriesMembersModal.tsx + test của nó (+ production.json nếu thiếu key). Claude đọc toàn bộ diff, chạy tsc + eslint + vitest đúng file test đó, gộp vào trungkien.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-07 Claude: agy commit 612d8979 trong sandbox panelforge-agent-task-53-3; Claude review đủ diff theo 5 lỗi của brief (không đụng service, dùng key roles.* có sẵn ở production.json vi/en, helper getDefaultCandidateRole dùng chung cho select và nút Thêm), gộp vào trungkien bằng 54612347. Kiểm tra: npx tsc --noEmit xanh, vitest SeriesMembersModal.test.tsx 9/9 (có case Publisher bị loại, mặc định Writer gửi seriesRole Writer, không gọi getStudioPublishers). Chưa xem lại trên trình duyệt sau khi gộp; ESLint không chạy được (ESLint v10 trong node_modules).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Sửa 5 lỗi modal Đội ngũ sản xuất Series: loại Publisher khỏi cột ứng viên; vai mặc định theo vai studio (Writer/Artist/Letterer/Editor, còn lại Artist); bỏ gọi endpoint /publishers đã gỡ (404), khối Publisher chỉ đọc lấy từ danh sách thành viên studio; nhãn vai qua i18n, bỏ Publisher khỏi ô lọc; text-[10.5px] → text-xs, email bị cắt có title. Commit 612d8979 (agy), merge 54612347 trên trungkien, chưa push.
<!-- SECTION:FINAL_SUMMARY:END -->
