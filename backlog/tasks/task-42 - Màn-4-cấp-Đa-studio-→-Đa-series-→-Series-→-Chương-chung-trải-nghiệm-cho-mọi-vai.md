---
id: TASK-42
title: >-
  [Màn 4 cấp] Đa studio → Đa series → Series → Chương, chung trải nghiệm cho mọi
  vai
status: To Do
assignee: []
created_date: '2026-12-05T08:00:17Z'
updated_date: '2026-12-05T10:05:28Z'
labels:
  - writer
  - artist
  - letterer
  - fe
  - be
  - ui
dependencies: []
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
  - docs/spec/DESIGN_RULES.md
priority: high
type: feature
ordinal: 332000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 05/12 yêu cầu kế hoạch màn 4 cấp cho ba vai sáng tác. Theo spec D10, vai chuyên môn gán theo Series (ở Studio chỉ là Member), nên hai cấp trên (đa studio, đa series trong studio) phải gộp mọi vai của người dùng, còn cấp Series và Chapter mới rẽ theo đúng một vai. Hiện mỗi vai một khuôn: chỉ Letterer có tổng quan studio, không vai nào có tổng quan series, cấp chương có hai khuôn (Author và Letterer) cùng màn chọn chương V2 còn sót, thông báo từ studio khác có thể mở sai studio/vai. Plan chi tiết (sơ đồ, wireframe, ma trận màn × vai, API, câu hỏi Q1–Q8): panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md (prefix CTR). Ràng buộc: không vai mới, không đổi máy trạng thái, không phân công cho Bible (ô Bible suy ra từ trạng thái, theo plan của phiên bible-audit-41-5). Task cha gom 7 sub-task theo đợt; Q1–Q8 cần Kiên chốt trước CTR-03.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên đã chốt Q1–Q8 trong §8 của plan 17 và kết quả được ghi vào plan
- [ ] #2 Mọi sub-task CTR-01..07 ở trạng thái Done hoặc được Kiên chuyển đi có ghi lý do
- [ ] #3 Số việc của cùng một người khớp nhau ở cả 4 cấp với ba vai seed
- [ ] #4 Producer, Editor, Writer, Artist, Letterer, Publisher dùng cùng khung sidebar theo cấp như plan 17 §3.7
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 Kiên chốt K1–K4 (plan 17 §3.7): mở rộng ra Producer, Editor, Publisher. K1 Editor: sidebar ghi "Việc của tôi", màn/task gọi "Cần duyệt", không thêm Bảng việc riêng. K2 gộp Lịch về StudioScheduleView, bỏ EditorScheduleView. K3 khung chương chung hai bước (CTR-05 vai sáng tác, CTR-11 Producer/Editor dùng vỏ). K4 Publisher là vai cấp studio, vào mô hình cấp (spec phải sửa trước). Thêm CTR-08..12 = TASK-42.8..42.12. Q1–Q8 vẫn chờ (chặn CTR-03, CTR-04).

Đợt 1 (giao 05/12, điều phối: phiên Share UI). FE merge vào `trungkien-ui-fix-0512` (Kiên kiểm trước khi vào trungkien); BE vào `trungkien`.

| Task | Phiên giữ | Trạng thái |
|---|---|---|
| 42.1 CTR-01 [BE] API series của tôi | ctr-01-be (mới) | Đang làm |
| 42.8 CTR-08 buildNav | Share UI | Done (FE 50a2adde; L01: Letterer dùng trang chủ studio + my-work chung, a22bbb21) |
| 42.9 CTR-09 sidebar cấp 1 | Share UI | Done (FE e5f84b16, ui-fix ae5b3f37) |
| 42.10 CTR-10 một màn Lịch | Shared component | Done (1770cb8b); Editor kiểm phía Editor |
| 42.12 CTR-12 sửa spec Publisher | publisher-studio-role | Đang làm (đợt 1 chỉ phần spec) |

Lưu ý: CTR-02/08/10 đã lỡ vào `trungkien` (ee8b0235) trước khi có quy định ui-fix; đã gộp cùng nội dung vào `trungkien-ui-fix-0512` (541cafd2). `trungkien` chưa push; chờ Kiên quyết có lùi `trungkien` về f376d1cb hay giữ.

05/12 Kiên quyết "Giữ nguyên": không lùi FE `trungkien`; CTR-02/08/10 giữ ở cả `trungkien` (tới ee8b0235) và `trungkien-ui-fix-0512`. Từ giờ FE vẫn merge vào ui-fix.

05/12 CTR-09 (42.9) Done: FE e5f84b16, merge vào `trungkien-ui-fix-0512` = ae5b3f37 (chưa push, chưa vào `trungkien`). Còn của đợt 1: 42.1 (ctr-01-be), 42.12 (Publisher) đang làm; thêm vai PUBLISHER vào buildNav cấp studio/series (Share UI) khi Publisher báo xong. Q1–Q8 đã gửi Kiên chốt.
<!-- SECTION:NOTES:END -->
