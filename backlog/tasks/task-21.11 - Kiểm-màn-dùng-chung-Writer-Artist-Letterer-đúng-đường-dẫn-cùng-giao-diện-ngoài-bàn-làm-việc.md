---
id: TASK-21.11
title: >-
  Kiểm màn dùng chung Writer, Artist, Letterer: đúng đường dẫn, cùng giao diện
  ngoài bàn làm việc
status: Done
assignee:
  - Claude
created_date: '2026-12-05T08:04:57Z'
updated_date: '2026-12-05T08:05:28Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - ui
dependencies: []
references:
  - TASK-42.3
  - TASK-42.4
  - TASK-42.5
  - .agy-runs/editor-ref/LETTERER_SPEC.md
  - .agy-runs/editor-ref/ARTIST_WRITER_SPEC.md
modified_files:
  - panelforge-fe/src/app/contributorWorkNav.ts
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/app/AppShell.test.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/shared/features/collaboration/MyWorkView.tsx
  - panelforge-fe/src/shared/features/collaboration/MyWorkView.test.tsx
  - panelforge-fe/src/locales/vi/collaboration.json
  - panelforge-fe/src/roles/letterer/views/LettererScheduleView.tsx
parent_task_id: TASK-21
priority: medium
type: enhancement
ordinal: 343000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 05/12: kiểm các màn dùng chung của Writer, Artist, Letterer: đúng đường dẫn chưa, giao diện ba vai giống nhau chưa (chỉ khác bàn làm việc riêng). Kiểm code (routes.tsx, AppShell.tsx, contributorWorkNav.ts, FocusWorkspaceLayout.tsx) và trình duyệt localhost:3000 ở 1440×900 với writer@/artist@/letterer@ seed, Toei Animation › One Piece và KomaForge Studio (letterer có vai LETTERER ở cấp studio; ở Toei letterer chỉ là MEMBER).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bảng màn × vai trước/sau ghi trong ghi chú
- [x] #2 Mục sidebar cấp series cùng nhóm và thứ tự cho ba vai (trừ mục riêng có lý do)
- [x] #3 Tiêu đề màn Việc của tôi khớp nhãn sidebar cho ba vai
- [x] #4 Lịch của ba vai dùng cùng một màn
- [x] #5 Lệch cần quyết định được ghi lại, không tự sửa
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Bảng màn × vai (route → component). "=" là cùng component cho cả ba vai.

| Màn | Writer | Artist | Letterer (vai LETTERER ở studio) | Trước → sau |
|---|---|---|---|---|
| Trang chủ studio `/ws/:w` | StudioOverviewView | = | chuyển sang `/overview` → LettererStudioOverview | để lại (quyết định) |
| Việc của tôi (studio) | `/my-work` MyWorkHubView | = | sidebar trỏ `/overview` (L01) | để lại (quyết định) |
| Bảng việc studio `/board` | TaskBoard creator | = | = | đã giống |
| Lịch `/schedule` | StudioScheduleView readOnly | = | LettererScheduleView riêng | → StudioScheduleView readOnly (đúng LETTERER_SPEC L02) |
| Danh sách Series (sidebar studio) | `/series` (redirect) | = | không có mục | → trỏ thẳng trang chủ studio; Letterer để lại |
| Việc của tôi (series) `/my-work` | MyWorkView, h1 "Không gian sáng tác" | MyWorkView, h1 "Công việc của tôi" | = Artist | → h1 "Việc của tôi" cả ba (nội dung theo vai giữ nguyên) |
| Bảng việc series `/work` | TaskBoard | = | = | đã giống |
| Series Bible `/bible` | SeriesBibleView (soạn) | = (badge cần vẽ) | = (chỉ xem, badge đang cập nhật) | đã giống, quyền khác theo spec |
| Thành viên `/crew` | SeriesMembersView | = | = | đã giống |
| Sản xuất chương `/production` | AuthorChapterProductionView, KHÔNG có mục sidebar | AuthorChapterProductionView, có mục | LettererChapterProductionView (tab Đặt chữ/Bản dịch/Kịch bản/Tiến độ) | → Writer có mục "Sản xuất chương" trước "Kịch bản"; view Letterer để lại |
| Kịch bản `/script` | ScriptChapterSelectionView (soạn) | = (chỉ xem, khoá) | = (chỉ xem) | đã giống |
| Đọc bộ truyện `/read` | SeriesReaderView | 403 | 403 | để lại (quyết định) |
| Tổng quan series `/overview` | 403 | 403 | 403 | không có lối vào trên UI; TASK-42.4 |
| Thông báo / hồ sơ | `/notifications`, `/profile` toàn cục | = | = | đã giống |

Trình duyệt 1440×900: mọi mục sidebar ba vai mở đúng màn, không 404, không vòng chuyển hướng, mục đang mở tô sáng đúng; breadcrumb series → Việc của tôi của series.

Commit FE (trungkien, local): dde91b03 Writer có Sản xuất chương; e99b720d tiêu đề Việc của tôi; ea6075d5 Lịch dùng chung cho Letterer + Danh sách Series trỏ trang chủ studio + test (ba thay đổi này từng lọt vào 7a69b608 của phiên Editor rồi bị dde91b03 hoàn tác do index git dùng chung lệch, ea6075d5 áp lại). Typecheck sạch; AppShell, FocusWorkspaceLayout, MyWorkView, routes.producer: 81/81.

Để lại, cần Kiên quyết:
1. Letterer cấp studio còn trang tổng quan riêng (L01 LettererStudioOverview), "Việc của tôi" trỏ `/overview`, không có mục Danh sách Series, trang chủ studio bị chuyển sang overview. Writer/Artist dùng MyWorkHubView + StudioOverviewView. MyWorkHubView đã có khối "Việc dịch của tôi" nên gộp về màn chung được; liên quan TASK-42.3.
2. Sản xuất chương của Letterer là view riêng (chứa tab đặt chữ và bản dịch) còn Writer/Artist dùng AuthorChapterProductionView; TASK-42.5 dự kiến một khung chương chung.
3. "Đọc bộ truyện" chỉ Writer có (guard WRITER); Artist/Letterer 403.
4. Mô tả màn Việc của tôi cấp studio nói "ở tất cả Studio, kèm hàng chờ duyệt... Editor" dù đang lọc studio hiện tại.
<!-- SECTION:NOTES:END -->
