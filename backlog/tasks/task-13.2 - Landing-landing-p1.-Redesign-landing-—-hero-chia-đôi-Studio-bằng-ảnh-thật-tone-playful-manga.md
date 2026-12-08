---
id: TASK-13.2
title: >-
  [Landing] landing-p1. Redesign landing — hero chia đôi, Studio bằng ảnh thật,
  tone playful manga
status: Done
assignee: []
created_date: '2026-11-30T17:57:01Z'
updated_date: '2026-12-05T08:56:06Z'
labels:
  - fe
  - landing
  - hallmark
dependencies:
  - TASK-13.1
parent_task_id: TASK-13
priority: high
type: enhancement
ordinal: 240000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan §4 P1.1–P1.8. Hero chia đôi có h1 + 1 câu + nút cam "Mua gói & Mở Studio" (BUY_STUDIO_PLAN/OPEN_STUDIO), trái truyện nổi bật thật + Đọc thử (nút phụ); StudioValueStrip thay icon bằng 4 ảnh chụp màn Studio thật; bỏ SectionLabel eyebrow; bỏ chuỗi nối "·"; thêm :active/:disabled; switch dùng transform; fetchpriority cho bìa hero. Giữ wiring LandingGate, LANDING_SECTION_IDS, test hooks. Chạy sloplint --before trước khi sửa. Câu hỏi mở: font-comic trong bóng thoại; series nào làm hero; ai chụp ảnh màn Studio.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ở 1280x800 thấy đủ h1, câu giá trị và đúng 1 nút cam Mở Studio (gate 44b)
- [ ] #2 Khối Studio dùng ảnh màn thật, alt song ngữ
- [x] #3 sloplint gate 9/54/63/67/10a/26b/28a = 0 trên landing
- [x] #4 LandingPageView.test.tsx, LandingReaderSections.test.tsx, pendingAction.test.ts xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-01 FE commit 9c32d72c: thêm landing/HeroSplit.tsx (h1 + 2 lối, nút cam duy nhất "Mua gói & Mở Studio" → OPEN_STUDIO; mobile lối Studio lên trên), HeroSpotlight thành section "Truyện nổi bật", nút nav Mở Studio đổi sang viền mực, bỏ SectionLabel/dấu ·/transition left. Đã xem 1280x800, dark, 375px. 17 test landing xanh. Còn lại: ảnh Studio trong hero đang là ảnh tạm /images/auth-manga-script.jpg; StudioValueStrip vẫn là icon + chữ — chờ ảnh chụp màn Studio thật (AC#2).

2026-12-01 FE 7ac6b827: hero đổi thành dải trượt ngang HeroCarousel (slide Studio + slide truyện nổi bật thật), xoá HeroSplit/HeroSpotlight/SamplePreviewReader. User yêu cầu không dùng mock trên UI: đã bỏ truyện mẫu + gói Studio mẫu, rỗng/lỗi hiện khung trống/lỗi + Thử lại, dữ liệu thật tự lấp. Tham khảo B2B2C ghi ở plan §8.
<!-- SECTION:NOTES:END -->
