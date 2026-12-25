---
id: TASK-90
title: >-
  [V3] RDS. Thiết kế lại toàn bộ giao diện với bản sắc mới, đổi bộ UI được bằng
  token
status: To Do
assignee: []
created_date: '2026-12-14T07:07:33Z'
updated_date: '2026-12-25T07:42:38Z'
labels:
  - v3
  - RDS
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/note/plans/30_V3_MASTER_PLAN.md
priority: medium
type: feature
ordinal: 502000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt (V3-D5) làm lại toàn bộ UI. Ngày 2026-12-25 Kiên bỏ bước vẽ Figma: bản sắc lấy từ giao diện đã chốt trên code (nền trắng, không khung thẻ, không đổ bóng, nút phẳng cam, Inter, Base UI), ghi ở plan 33 §2B và DESIGN_RULES.

Mục tiêu kèm theo (plan 33 §2A): đổi bộ UI chỉ cần thay file token và ruột component, không sửa màn. Hiện 78,8% chỗ tô màu đã đi qua token (đo 2026-12-25), còn 3.013 chỗ ghi cứng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi subtask RDS ở trạng thái Done
- [ ] #2 Diễn tập đổi bộ UI (RDS-22a) đạt: thêm một bộ token mới không phải sửa file màn nào
- [x] #3 Plan 08, 20, 23, 27 được đóng hoặc ghi rõ phần thay bởi plan 33
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-14, Kiên chốt: chỉ làm task gom và đồng bộ, chưa chỉnh sửa giao diện. Đợt đang làm là milestone "V3 · Gom và đồng bộ" (m-1): TASK-90.25, 90.26, 90.27, 90.28, 90.29, 90.6 và TASK-87.7. Mọi task trong đợt phải giữ nguyên hình của app (so ảnh trước/sau). TASK-90.26 còn chờ Kiên chốt thư viện. Các task đổi giao diện (90.2–90.5, 90.7–90.24) mang nhãn hold, không nhận cho tới khi Kiên mở. TASK-90.1 (Kiên vẽ Figma) vẫn chạy song song.

2026-12-16 trạng thái B0 (FE trungkien 8ccb0db7): độ sẵn sàng đổi bộ UI 52,7% (ui:debt --readiness). Codemod trùng đúng đã hết chỗ thay. ui:debt xanh lại (agy 5a0ac5e3, merge b1679378). RDS-S5 đang làm (Codex). Còn chặn: Kiên chọn thư viện Menu/Popover/Tooltip (90.26); cách nghiệm thu AC ảnh chụp của 90.30–90.35 vì các đợt đã merge trước khi có ảnh mốc; bản sắc v3 trên Figma, DESIGN_RULES_V3, duyệt RDS_TOKEN_MAP (giai đoạn B, đang hold). Plan 33 thêm §6 RDS-V (refactor luồng V3, hub b8a7406), chưa tạo task backlog.

2026-12-25 (rà plan): plan 08, 20, 23, 27 đã lưu trữ và ghi rõ phần thay thế. TASK-90.26 lưu trữ vì trùng 90.36. Bản sắc đã chốt thẳng trên code (nền trắng, không khung thẻ, nút phẳng cam, Inter, Base UI), nên đề xuất bỏ các bước Figma và viết lại RDS-02..23 theo hướng đó. CHỜ KIÊN XÁC NHẬN, chưa đổi task con nào.

2026-12-25, Kiên chốt: bỏ Figma. Lưu trữ 90.1, 90.2; gộp 90.8 vào 90.9; viết lại tiêu chí của các task còn mở theo DESIGN_RULES. Nhãn hold giữ nguyên cho tới khi Kiên mở.
<!-- SECTION:NOTES:END -->
