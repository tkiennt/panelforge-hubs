---
id: TASK-42
title: >-
  [Màn 4 cấp] Đa studio → Đa series → Series → Chương, chung trải nghiệm cho mọi
  vai
status: Done
assignee:
  - codex
created_date: '2026-12-05T08:00:17Z'
updated_date: '2026-12-07T05:24:17Z'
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
  - docs/audit/ctr-07/CASES.md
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
- [x] #2 Mọi sub-task CTR-01..07 ở trạng thái Done hoặc được Kiên chuyển đi có ghi lý do
- [x] #3 Số việc của cùng một người khớp nhau ở cả 4 cấp với ba vai seed
- [x] #4 Producer, Editor, Writer, Artist, Letterer, Publisher dùng cùng khung sidebar theo cấp như plan 17 §3.7
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
2026-12-06 · Sửa hồi quy ba vai theo yêu cầu người dùng: thống nhất dữ liệu việc mở và badge ở bốn cấp, kể cả ấn bản; dùng lại đường dẫn bàn làm việc, giữ chương/trang/tab khi về từ Lưới chương; dùng cùng breadcrumb chương và nhãn tab; sửa trạng thái kịch bản tiền sản xuất và thu gọn bộ chọn chương. Chạy test frontend liên quan và kiểm tra i18n/typecheck.

### 2026-12-06 · Đề xuất cải thiện UI dashboard web bốn cấp

Phạm vi theo plan 17 §3.2–3.7. Cấp 1–2 gộp vai khi tổng hợp việc cá nhân. Cấp 3–4 dùng ngữ cảnh vai Series; Publisher là vai cấp Studio và đi theo luồng phát hành. Admin nằm ngoài luồng này. Áp dụng DESIGN_RULES và bất biến component. Tái sử dụng PageHeader, Panel/Surface, Badge/Tone, Button, SegTabs, EmptyState, Alert và Skeleton theo API hiện có. Xử lý các vấn đề dùng chung cùng TASK-26.2/26.3 nếu cần thay đổi diện rộng.

- P0 · Chốt số đo trình duyệt ở các trạng thái thường/hover/focus/selected của nút chính, badge, deadline, bộ lọc và tabs trên cả hai theme. Tính từ token hiện tại: Button primary light chữ trắng trên #ea580c = 3,56:1 (hover #c2410c = 5,18:1); ink-subtle #78716c trên nền trang #f3f0e9 = 4,22:1; focus Lucian #f97316 trên nền card #fcfbf8 = 2,71:1 khi quy tắc này áp dụng. Kiểm tra computed styles/tổ hợp màu thực tế trước khi sửa; ưu tiên token semantic và biến scoped. WCAG 2.2 AA: 4,5:1 chữ thường, 3:1 chữ lớn và dấu hiệu phi văn bản thiết yếu so với màu kề; trạng thái có nhãn/ký hiệu và focus nhìn thấy khi dùng bàn phím.
- P1 · Pilot Cấp 4 → Cấp 3. Cấp 4: đưa tên chương, hạn, công đoạn/lý do chặn và hành động theo quyền vào cùng vùng chính; phân biệt “chưa được giao việc” với “có thể mở trình soạn”; giữ ngữ cảnh chương/tab/trang khi quay lại. Chi tiết toàn pipeline nằm trong tab Tiến độ chương; bảng/lưới tiếp tục giữ chức năng và nhãn nghiệp vụ. Cấp 3: đưa chương → đang chờ công đoạn/ai → hạn → hành động thành luồng quét chính. Giữ danh sách việc và ngoại lệ đặc thù Writer/Artist/Letterer ở vùng ưu tiên, gom mục trùng; đặt tiến độ tổng/việc người khác sau nội dung tác nghiệp, dẫn phần đầy đủ sang Bảng việc. Có biến thể Producer/Editor và luồng ấn bản Publisher.
- P2 · Cấp 2: ưu tiên theo việc cần xử lý trong studio (Producer: series/chương có rủi ro, Editor: chờ duyệt, Publisher: chờ phát hành, người đóng góp: việc và series của mình). KPI gắn với danh sách được lọc hoặc đích cụ thể; hạn ở rail chỉ bổ sung thông tin hoặc thu gọn khi trùng. Cấp 1: ưu tiên một hàng đợi đa studio, sắp việc cần sửa/quá hạn/sắp hạn theo quy tắc nghiệp vụ, hiển thị studio + vai + series/chương và mở thẳng việc; cân bằng bản dịch trong cùng thứ tự ưu tiên, giới hạn 5 thông báo chưa đọc theo Q8. Mỗi khối phải hỗ trợ một quyết định, một hành động hoặc giải thích một trạng thái.
- Nghiệm thu CTR-07 có phạm vi ở 1440×900, 768 và 390 CSS px, sáng/tối, VI/EN và bàn phím. Có dữ liệu, rỗng, lỗi một phần, tên dài; kiểm tra Writer, Artist, Letterer, Producer, Editor, Publisher và tài khoản nhiều vai/đa studio. Đối chiếu số việc theo cùng phạm vi/định nghĩa, kể cả ấn bản; mở đúng deep link, đúng vai và giữ chương/tab/trang khi quay lại. Đo lại WCAG trên UI thực, kèm ảnh trước/sau ở cả 4 cấp. Dùng test module liên quan theo ma trận và CTR-07 khi đủ môi trường seed. JSON lần chạy 05/12 có 3 ca đạt, 23 ca không đạt, gồm lỗi login, timeout và assertion; không dùng làm bằng chứng cho bố cục hiện tại hoặc để suy ra nguyên nhân từng hồi quy.
- UI tham chiếu: Lucian UX/UI Prompt https://lucianlabs.dev/uxui-prompt/ (#124 đo tương phản, #415 breadcrumb, #416 tabs, #439 skeleton, #440 empty state); Linear Triage https://linear.app/docs/triage và Inbox https://linear.app/docs/inbox cho danh sách ưu tiên và hành động theo dòng. Ánh xạ qua --studio-* và giữ phạm vi theme của Shell/Sidebar.

Đề xuất lập từ mã frontend tại workspace ngày 06/12, ảnh có sẵn CTR-07 và SSOT. Mẫu cấp 4 là minh họa thiết kế. Cần bổ sung baseline runtime của Cấp 1–3 và biến thể vai trước khi chốt thay đổi component.

Đối chiếu trạng thái CTR-01–07 và bằng chứng CTR-07; kiểm tra sidebar sáu vai theo mục 3.7 trên studio, chạy kiểm thử liên quan và cập nhật tiêu chí task cha.
<!-- SECTION:PLAN:END -->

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

2026-12-06 · FE dùng chung danh sách việc mở cho cấp tài khoản/studio/series/chương và badge, gồm cả ấn bản dịch. Lưới chương mở bàn theo vai và giữ chương/trang/tab nguồn khi quay về. Breadcrumb dùng chung nhãn tab với khung chương. Đã thu gọn bộ chọn khi nhiều chương và sửa trạng thái phần việc kịch bản ở tổng quan series. Typecheck và i18n đạt. Kiểm bàn Artist/Writer 68/68 và khung chương 10/10 đạt.

2026-12-06 · Commit FE fc412364. Chạy lại bộ test AppShell/Focus, số việc/badge, Tổng quan, khung chương và bàn Letterer đạt 139/139. Bộ test bàn Artist/Writer đạt 68/68. Đã xác minh keep tab nguồn qua test mở bàn và URL quay lại.

07/12: CTR-01–07 đều Done, cùng 8 task con mở rộng. AC3 dựa trên các ca C2 đã đạt ở lần chạy CTR-07 ngày 06/12 (26/26). AC4 đối chiếu mục 3.7 và xác minh qua các test ứng dụng. Studio đạt 146/146 test frontend cho sidebar, FocusWorkspace, tổng quan studio/series, khung chương và các luồng Editor/Publisher. E2E chưa chạy lại trong phiên này.

Sau khi tích hợp các thay đổi phân vai TASK-16.7, chạy lại bộ frontend kết hợp trên studio đạt 358/358 ca, gồm những ca điều hướng và sidebar của TASK-42. Commit frontend 93738841.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn 4 cấp (Đa studio → Đa series → Series → Chương) đã xong cho mọi vai:
- Cả 15 sub-task 42.1–42.15 đều Done. Q1–Q8 đã chốt trong plan 17.
- Số việc khớp nhau qua 4 cấp với ba vai seed. Bằng chứng là lần chạy CTR-07 (TASK-42.7) ngày 06/12: 26/26 ca đạt trên DB `panelforge_ctr07`. Báo cáo ở `panelforge-fe/test-results/ctr07-run.json`, 12 ảnh ở `panelforge-fe/e2e/screenshots/ctr-07/`.
- Sáu vai dùng chung một `buildNav` (`panelforge-fe/src/app/nav/buildNav.ts`). Nhánh Producer, Editor và Publisher có cấu hình riêng. Nav studio/series của Publisher ở FE `881fcf3b`.

Đóng theo rà soát backlog 07/12. Mình chưa tự mở app để kiểm sidebar của sáu vai.

Đã nghiệm thu task cha theo quyết định Q1–Q8, trạng thái CTR-01–07, kết quả E2E CTR-07 đã ghi và kiểm thử frontend trên studio. Đủ bốn tiêu chí. Bằng chứng và điều kiện tái chạy nằm trong docs/audit/ctr-07/CASES.md.
<!-- SECTION:FINAL_SUMMARY:END -->
