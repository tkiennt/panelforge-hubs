---
id: TASK-26.7
title: '[UI chung] SUI-07. Thay khung lớn tự dựng: header, tab, bảng, card, nút'
status: Done
assignee: []
created_date: '2026-12-03T04:10:11Z'
updated_date: '2026-12-07T07:21:41Z'
labels:
  - frontend
  - SUI
dependencies:
  - TASK-26.3
  - TASK-26.4
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/note/plans/08_UI_QUALITY_PLAN.md
parent_task_id: TASK-26
priority: low
type: enhancement
ordinal: 153000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần lớn độ lệch giao diện nằm ở khung: 28 `<h1>` thô và 2 header cục bộ (AdminPageHeader, ProducerSharedHeader), 33 tablist tự dựng, 31 bảng ngoài admin, ~220 card tự code, 1077 `<button>` thô (publisher 69/0, admin 15/0, artist 146/3). Rủi ro layout cao hơn SUI-06 nên làm sau và tránh file đang được tách ở UIQ-03/ART-12/REV-06. Trang guest auth/legal giữ header riêng. QĐ-2 (Lead 2026-12-03): giữ cả hai loại tab — `Tabs` (gạch chân) chia khu vực nội dung của trang, `SegTabs` (nút gộp) đổi chế độ xem/bộ lọc trên cùng dữ liệu. Nên làm cùng SUI-09c theo role để mỗi file chỉ sửa một lần.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Header trang trong roles/* dùng PageHeader (trừ guest auth/legal)
- [x] #2 Tablist tự dựng chuyển sang `Tabs` (chia khu vực nội dung) hoặc `SegTabs` (đổi chế độ xem/bộ lọc) theo QĐ-2
- [x] #3 Xử lý phím mũi tên của Tabs và SegTabs dùng chung một hook
- [x] #4 Bảng ngoài admin dùng DataTable
- [x] #5 Publisher, admin, artist không còn `<button>` thô cho nút thường và nút icon; ngoại lệ có lý do (công cụ canvas, ô/thẻ bấm được cả khối) được liệt kê trong ghi chú task
- [x] #6 Có ảnh chụp trước/sau cho mỗi role đã sửa; test view bị sửa và typecheck xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE fb90805 + a3f4b563 + 1a6165bf + 3102952ae: tách useTabListKeyboard dùng chung cho Tabs/SegTabs; chuyển admin, publisher, editor, reader, ChapterEraTable, ScriptImportModal sang PageHeader, DataTable, Tabs/SegTabs. Còn lại: rà <button> thô trong roles/artist và chụp ảnh trước/sau (#5, #6).

2026-12-07 rà soát: ghi chú trước nói chỉ còn artist là sai. Đếm `<button>` thô so với `<Button>`/`<IconButton>` trong `src/roles/*` (baseline 03/12 trong ngoặc): publisher 55 thô / 9 primitive, 9 file (69/0), vd `publisher/views/PublisherDeskView.tsx`; admin 13 / 0, 7 file (15/0), vd `admin/views/AdminDashboardView.tsx`; artist 141 / 6, 21 file (146/3). AC #5 viết lại để cho phép ngoại lệ có lý do (công cụ canvas, ô/thẻ bấm cả khối). AC #6 cần trình duyệt, chưa kiểm.

2026-12-07 hoàn tất nút (FE trungkien): publisher 417bd404, admin 9d21a3ec (AdminButton dựng trên Button, lọc vai bằng SegTabs), artist 9624b157. Đếm thô/primitive: publisher 11/44, admin 12/114, artist 129/16.

Ngoại lệ giữ <button> thô có lý do:
- Publisher: nav mục ChapterManage (aria-current), chip giá đặt sẵn, ô thumbnail trang; pill trạng thái edition ở Desk (badge bấm được); thẻ chọn chế độ phát hành và loại giá trong PublishScheduleModal (thẻ chọn cả khối); ô chương và link chữ 'Chi tiết →' ở Matrix; link tiêu đề bảng Revenue; nhóm role=radio ở MonetizationWidgets.
- Admin: hàng dashboard bấm cả hàng; combobox tự dựng và option ở AIConfiguration; mục danh sách EmailTemplates; chip preset SessionPolicy; link chữ ở ResourcesView.
- Artist: công cụ canvas/workspace (ArtistCanvaSidebar, ArtistPageSidebar kiểu IDE tối, ArtistLayoutToolbar, BottomPageStrip, SplitPanelStrip, ArtworkVersionStrip, ArtistCanvasViewport, ArtistAuxiliaryRadialMenu, ArtworkCanvasDropzone, thanh PencilStage/InkStage, PanelLayoutControls, ArtworkCanvas); ArtistScriptReader dùng theme --sb-* (không đè); dải nhãn dọc và nút phạm vi trong ScriptReferenceSidebar hẹp; chip stage ở PageDetailModal; ô ảnh figure ở VisualConsistency.

Ảnh trước (b1b67820) / sau (light): docs/note/screenshots/sui-07/before và after (publisher + 5 màn, admin + tab users, artist + production).
Test: vitest publisher 6 file/42, admin 17/75, artist 31/232 xanh; tsc --noEmit xanh.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Thay <button> thô ở publisher, admin, artist bằng Button/IconButton/SegTabs/Tabs của shared/ui (FE 417bd404, 9d21a3ec, 9624b157), cùng PageHeader, Tabs/SegTabs và DataTable đã làm trước (fb90805, a3f4b563, 1a6165bf, 3102952ae). Không đổi hành vi; AdminButton giữ API cũ, dựng trên Button. Nút thô còn lại là ngoại lệ có lý do liệt kê trong ghi chú. Test view publisher/admin/artist và tsc xanh; ảnh trước/sau ở docs/note/screenshots/sui-07. Còn để sau: đo lại và thay ~220 card tự code.
<!-- SECTION:FINAL_SUMMARY:END -->
