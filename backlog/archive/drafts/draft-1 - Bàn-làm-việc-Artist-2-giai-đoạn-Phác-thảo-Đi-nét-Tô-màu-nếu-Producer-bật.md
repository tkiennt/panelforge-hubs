---
id: DRAFT-1
title: 'Bàn làm việc Artist: 2 giai đoạn (Phác thảo, Đi nét) + Tô màu nếu Producer bật'
status: Draft
assignee: []
created_date: '2026-11-30T10:10:24Z'
updated_date: '2026-12-03T08:33:22Z'
labels:
  - artist
  - fe
dependencies:
  - TASK-11.4
references:
  - layout-html/artist.html
  - .agy-runs/editor-ref/LETTERER_SPEC.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 30/11: sau khi tách useLetteringDesk khỏi ArtistDeskView (TASK-11 lt-03), bàn làm việc Artist chỉ còn các công đoạn vẽ: Phác thảo và Đi nét; thêm Tô màu khi Producer cấu hình công đoạn Color cho series (mock layout-html/artist.html: STAGES Phác thảo · Đi nét · Tô màu · Chữ, cờ colorStage theo series/chương). Phần Chữ chuyển hẳn sang bàn chữ Letterer. Danh sách công đoạn lấy từ pipeline thật của series (pipelineService), không ghi cứng tên. Worktree riêng; Kiên kiểm thử trước khi merge; không push. Cần đặc tả từ artist.html trước khi giao agy.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12: đặc tả + kế hoạch tối giản Artist & Writer từ layout-html/artist.html, writer.html: .agy-runs/editor-ref/ARTIST_WRITER_SPEC.md (A01–A09, W01–W09). Artist: ar-01 gỡ chữ khỏi ArtistDeskView (~15 vùng), bỏ tab lettering của ArtistCanvaSidebar, công đoạn lấy từ pipeline (Phác thảo → Đi nét, Tô màu khi bật; bỏ việc tự thêm 'Letter' trong artistDeskHelpers); ar-02 sidetab (Quản lý trang · Kịch bản · Hồ sơ · Sửa đổi · Lịch sử ảnh; Mẫu bố cục chỉ ở Phác thảo); ar-03 khung studio/series dùng chung với Letterer. Writer: wr-01 khung, wr-02 sidetab 4 tab + Nhất quán + Đề cương. 6 câu chờ Kiên.

03/12 dọn backlog: đã làm qua các đợt sau. Bàn Artist mặc định chỉ còn Pencil/Ink (`artistDeskHelpers.ts:20` DEFAULT_ARTIST_STAGES), công đoạn lấy từ pipeline thật (`ArtistDeskView.tsx:355`), chữ chỉ hiện cho vai Letterer/Editor/Producer (`ArtistDeskView.tsx:160`); bàn Letterer tách riêng (TASK-11, TASK-24). Phần Tô màu theo trang chuyển sang TASK-36. Archive.
<!-- SECTION:NOTES:END -->
