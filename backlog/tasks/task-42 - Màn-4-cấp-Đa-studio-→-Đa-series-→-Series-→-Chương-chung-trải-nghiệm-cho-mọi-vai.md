---
id: TASK-42
title: >-
  [Màn 4 cấp] Đa studio → Đa series → Series → Chương, chung trải nghiệm cho mọi
  vai
status: To Do
assignee: []
created_date: '2026-12-05T08:00:17Z'
updated_date: '2026-12-05T10:29:10Z'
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
- [x] #1 Kiên đã chốt Q1–Q8 trong §8 của plan 17 và kết quả được ghi vào plan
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

05/12 Kiên chốt Q1–Q8 (ghi ở plan 17 §8). Q1 ≥2 studio có việc → /my-work, 1 studio → tổng quan studio. Q2 mở Tổng quan series; gộp Việc của tôi cấp series vào đó, `series/:sid/my-work` chỉ chuyển hướng. Q3 màn gộp + khối "Chờ bạn duyệt" cho Editor. Q4 tái dùng bảng việc hiện tại/bảng Producer (tên + trạng thái + hạn, chỉ xem). Q5 hạn ấn bản đã có (TASK-25, BE 8e863034). Q6 mở Đọc bộ truyện cho Artist/Letterer (chương đã duyệt). Q7 gỡ màn chọn chương V2 + /overview riêng, chỉ chuyển hướng. Q8 /my-work có khối 5 thông báo chưa đọc.

05/12 Kiên bỏ nhánh `trungkien-ui-fix-0512`: FE merge thẳng `trungkien` (không push). FE `trungkien` fast-forward tới 9d5e65f0 (gồm CTR-09, CTR-12 FE), nhánh ui-fix đã xoá, `panelforge.workBranch` = trungkien.

Chờ Kiên (từ phiên Editor, kiểm CTR-10): công tắc "Cả studio" ở Lịch không có tác dụng với vai ngoài Producer vì BE GetSeriesListQuery chỉ trả series người gọi là thành viên. (a) ẩn công tắc với vai không phải Producer (FE) hay (b) nới quyền đọc lịch cả studio ở BE (RBAC).

05/12 Share UI: FE trungkien 881fcf3b (f1fb1d6b) gồm:
- Nav Publisher trong studio (spec Q44). Cấp studio: Việc của tôi = Chờ phát hành, Lịch, Doanh thu, mọi series. Cấp series: Tổng quan, Ấn bản & giá, Doanh thu.
- AppShell không còn coi PUBLISHER là vai hệ thống, nên Publisher có sidebar cấp tài khoản.
- Q2: series 'Việc của tôi' mở Tổng quan series.
- Q6: Artist/Letterer có 'Đọc bộ truyện'.

Kiểm tra:
- 79 test nav/AppShell/FocusWorkspaceLayout pass, typecheck sạch.
- Trên trình duyệt mới kiểm được cấp tài khoản. BE đang chạy là bản cũ: /auth/me vẫn trả role Publisher và GET series trả 403. Cần restart BE từ trungkien rồi kiểm lại cấp studio và series của Publisher.

05/12 Kiên chọn (a) cho công tắc "Cả studio" ở Lịch: ẩn ở FE, không đổi quyền đọc ở BE, không sửa spec RBAC. FE trungkien 81622d44 (9e9fae31): StudioScheduleView bỏ hẳn công tắc. Vai không phải Producer chỉ thấy series mình là thành viên; Producer vẫn thấy cả studio. Câu gợi ý ở trạng thái trống không còn nhắc công tắc. Bỏ key scopeAria/scopeMine/scopeStudio vi/en. Kiểm tra: typecheck sạch, 30 test StudioScheduleView + routes.producer pass. Chưa push.
<!-- SECTION:NOTES:END -->
