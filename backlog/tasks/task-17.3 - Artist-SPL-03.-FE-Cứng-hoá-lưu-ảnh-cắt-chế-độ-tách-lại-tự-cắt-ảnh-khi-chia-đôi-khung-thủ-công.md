---
id: TASK-17.3
title: >-
  [Artist] SPL-03. [FE] Cứng hoá lưu ảnh cắt, chế độ tách lại, tự cắt ảnh khi
  chia đôi khung thủ công
status: Done
assignee: []
created_date: '2026-12-02T03:41:15Z'
updated_date: '2026-12-05T08:59:12Z'
labels:
  - artist
  - fe
  - panel-split
dependencies:
  - TASK-17.1
  - TASK-17.2
references:
  - panelforge-fe/src/roles/artist/utils/panelArtworkCarry.ts
  - panelforge-fe/src/roles/artist/utils/splitPanel.ts
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
parent_task_id: TASK-17
priority: high
type: bug
ordinal: 229000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Xử lý các điểm hở làm mất tranh hoặc giữ nhầm tranh cũ trong vòng đời lưu bố cục, tách lại và chia đôi khung thủ công:
- **Tách lại (`mergeResplitArtworks` trong `panelArtworkCarry.ts` & hộp thoại xác nhận trên `ArtistDeskView.tsx`):** Khi trang đã có tranh trước đó và Họa sĩ nạp ảnh phác thảo mới để tách lại, cho phép chọn rõ *"Áp ảnh vừa cắt cho toàn bộ khung"* (mặc định khi tách từ bản phác thảo mới, đẩy ảnh cũ vào lịch sử/orphans) hoặc *"Giữ lại các khung đã tải lẻ"*, khắc phục lỗi tách lại nhưng các khung đầu vẫn hiện ảnh cũ trên server.
- **Tiền kiểm an toàn trước khi `replacePageLayout` (`handleSaveLayout`):** Đọc hết `Blob` của các khung `pendingUpload`, kiểm tra kích thước từng file và tổng dung lượng trước khi gọi `replacePageLayout`; nếu có khung lỗi đọc blob hoặc vượt trần thì dừng trước khi xoá bố cục cũ trên server.
- **Chia đôi khung thủ công (`splitPanelWithRollback` & caller trên `ArtistDeskView`):** Khi Họa sĩ chia đôi một khung đang có sẵn ảnh, tự động cắt ảnh của khung đó theo tỷ lệ đường chia thành 2 mảnh `pendingUpload` thay vì nhét nguyên ảnh cũ thu nhỏ vào nửa đầu và bỏ trống nửa sau.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khi tách lại từ ảnh phác thảo mới, Họa sĩ nhận được đúng ảnh vừa cắt thay vì bị ảnh cũ đè lên ngoài ý muốn, đồng thời ảnh cũ vẫn được bảo toàn trong lịch sử trang
- [ ] #2 handleSaveLayout tiền kiểm toàn bộ blob pendingUpload hợp lệ trước khi gọi replacePageLayout để không làm hỏng bố cục cũ vì lỗi file cục bộ
- [ ] #3 Chia đôi thủ công một khung đang có tranh sẽ cắt tương ứng phần tranh sang hai nửa khung mới
- [ ] #4 Có unit test cho mergeResplitArtworks, tiền kiểm lưu bố cục và chia đôi khung có tranh
<!-- AC:END -->
