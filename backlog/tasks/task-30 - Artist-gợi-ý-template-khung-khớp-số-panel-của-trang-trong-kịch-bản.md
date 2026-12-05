---
id: TASK-30
title: '[Artist] Gợi ý template khung khớp số panel của trang trong kịch bản'
status: Done
assignee: []
created_date: '2026-12-03T07:59:33Z'
updated_date: '2026-12-05T09:01:10Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/artist/components/desk/ArtistCanvaSidebar.tsx
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - .agy-briefs/agy-artist-tpl.md
priority: medium
type: enhancement
ordinal: 318000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kịch bản đã khoá cho biết mỗi trang có bao nhiêu panel, nhưng tab template của Artist chỉ lọc tay theo nhóm (tất cả/1-2/3/4+), nên Artist phải tự đếm và tự chọn. Gợi ý theo số panel kỳ vọng giúp chọn khung nhanh và khớp kịch bản. Nguồn: note chung #24. Lúc tạo task (03/12) đã có worktree agy `panelforge-agent-agy-artist-tpl` (brief `.agy-briefs/agy-artist-tpl.md`), chưa có thay đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mở tab template khi đang ở một trang: template có số khung bằng số panel kỳ vọng của trang đó hiện lên đầu hoặc được lọc sẵn
- [ ] #2 Trang không có số panel kỳ vọng thì tab giữ hành vi lọc tay hiện tại
- [ ] #3 Artist vẫn bỏ được gợi ý để xem mọi template
- [ ] #4 Chuỗi giao diện có đủ vi/en; có test cho trang có và không có số panel kỳ vọng
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12: đã có code trên FE trungkien b821108a (merge 89f4bc4f, sửa chuỗi dc444392): `ArtistCanvaSidebar.tsx` gợi ý template theo số panel của trang, có test và chuỗi vi/en. Chưa nghiệm thu tay.

03/12: đã có trên FE trungkien (1b797a14).
<!-- SECTION:NOTES:END -->
