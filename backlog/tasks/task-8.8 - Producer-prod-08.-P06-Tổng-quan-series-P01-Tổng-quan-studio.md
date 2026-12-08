---
id: TASK-8.8
title: '[Producer] prod-08. P06 Tổng quan series + P01 Tổng quan studio'
status: Done
assignee:
  - agy
created_date: '2026-11-29T10:25:28Z'
updated_date: '2026-12-05T08:53:34Z'
labels:
  - producer
dependencies: []
parent_task_id: TASK-8
ordinal: 269000
---

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Làm tự động theo yêu cầu của Kiên (30/11), nhánh trungkien-producer-screens, chia hai lượt. Mỗi lượt được nghiệm thu riêng; cả hai đạt mới chuyển Done.
1. prod-08a (từ c50d6a85, .agy-briefs/prod-08a-series-overview.md): P06 Tổng quan series, và hai điểm dọn còn lại của TASK-8.6.
2. prod-08b: P01 Tổng quan studio, viết brief sau khi 08a đạt.
Dữ liệu: chỉ dùng API có thật. Đã tìm nhưng không thấy endpoint dashboard, throughput và change-requests/reasons trong backend; các khối này dùng adapter pending, mặc định rỗng. Không làm mất chức năng của SeriesDashboardView.
Test thu hẹp, -SkipVerify, không i18n:check, không sửa backend, không merge, không push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Nghiệm thu prod-08a (agy: c5e319f7, 526dcbe3, f8365eb2, 20ac675e): CHƯA ĐẠT, giữ In Progress. Claude tự chạy npm run typecheck trên toàn nhánh Producer: 0 lỗi. Theo báo cáo agy: 81 test được chỉ định đạt (Claude không chạy lại). Log có npm run i18n:check dù brief cấm. Chưa kiểm trên trình duyệt.
Đạt theo diff: phần dọn TASK-8.6 (ReadTab, hasValidBoundingBox); tách logic điều kiện Tiền SX dùng chung với PreProductionTab.
Còn: lỗi/đang tải danh sách chương hiện 0; thiếu số liệu hiện 0; progress lỗi làm hỏng khối khác; ngày phát hành lấy updatedAt; chương bàn giao chưa phát hành bị tính là đã phát hành; waitingReview là số việc nhưng ghi là trang; pipeline nuốt lỗi; chưa có API lý do nhưng ghi 'Chưa có yêu cầu sửa'; thiếu 4 khoá vi/en và còn chữ viết cứng; mất link Việc đang làm của SeriesDashboardView (bảng khối lượng theo người: làm ở TASK-8.9).
Bản sửa: .agy-briefs/prod-08a-fix.md, run id prod-08a-fix. Đạt rồi mới làm phần 2 (P01).

Nghiệm thu prod-08a-fix (7b2b7f02): GẦN ĐẠT, giữ In Progress. Claude tự chạy npm run typecheck: 0 lỗi; 64 khoá được kiểm đều có ở vi và en; không thấy i18n:check trong log. agy báo 35 test được chỉ định đạt (Claude không chạy lại). Chưa kiểm trên trình duyệt.
Còn: chương hẹn giờ (publishedAt trong tương lai) bị tính là đã phát hành; nguồn đang tải hoặc lỗi vẫn hiện 'Chưa có chương đang sản xuất' hoặc '0 chương đã phát hành'; giai đoạn có thể sai khi chưa có thống kê duyệt; hướng đọc dạng số bị đảo; thiếu dòng tiến độ thì vẽ 0%; nhãn 'Manga B5'; hàm getReaderStats bị trùng.
Các lỗi này sửa ở commit đầu của prod-08b (từ 7b2b7f02, .agy-briefs/prod-08b-studio-overview.md), sau đó làm P01. P01 chỉ thay tab series của Producer/Admin trong StudioOverviewView, giữ các chức năng cũ. Ẩn khối doanh thu và trang theo tuần vì chưa có API cho Producer; bỏ các việc cr-dispute và edition-publish.

30/11 03:15 DỪNG vì hết hạn mức agy (cả Gemini và Claude) sau 50 phút chạy prod-08b. Đã commit c5013518 (lỗi còn lại của P06, chưa nghiệm thu). Phần P01 chưa xong và chưa commit, vẫn nằm trong .worktrees/fe-producer-screens (6 file sửa, 4 file mới); không checkout, reset, stash hay xoá. Bản sao: .agy-runs/prod-08b-paused-20261130 (tracked.patch, untracked.tar, HEAD.txt, log, task.md).
Khi chạy tiếp: run id mới (ví dụ prod-08b-b), viết brief resume ngắn: đọc git status và git diff trước, làm tiếp code dở theo .agy-briefs/prod-08b-studio-overview.md, không làm lại từ đầu. Lệnh chạy phải cho phép worktree có code dở. Chờ Kiên đổi tài khoản hoặc yêu cầu chạy tiếp sau khi có hạn mức.

30/11 11:2x: Kiên yêu cầu chạy tiếp. Giao làm tiếp code dở với run id prod-08b-b, từ c5013518, theo .agy-briefs/prod-08b-resume.md. Bản sao prod-08b-paused-20261130 vẫn giữ.

Nghiệm thu prod-08b-b (d70b12ea, 94665b0a) và c5013518: CHƯA ĐẠT, giữ In Progress. Claude tự chạy: typecheck 0 lỗi; eslint trên các file đổi từ 7b2b7f02 có 4 lỗi, đều ở file của c5013518 (3 prettier, 1 react-hooks/purity), trái với báo cáo 'eslint clean'. agy báo 60 test đạt (Claude không chạy lại). Không thấy i18n:check trong log. Chưa kiểm trên trình duyệt.
c5013518: các lỗi nghiệp vụ còn lại của P06 đã sửa đúng theo diff (hẹn giờ, trạng thái chưa biết, hướng đọc), chỉ còn eslint.
P01, nghiêm trọng: getChaptersBySeries trả PagedResult nhưng màn chỉ nhận mảng, nên mọi series bị coi là không có chương; test mock dạng mảng nên không bắt được. Cùng key với P06 nhưng chỉ tải 20 chương (P06 tải 100).
Còn: progress lỗi làm mất KPI; thống kê duyệt hoặc chương lỗi vẫn ghi 'Chưa có chương sản xuất'; null cộng như 0; lỗi dung lượng bị ẩn; một nguồn lỗi ẩn cả danh sách việc; số việc ghi thành số trang; đếm ô Cancelled; invitedAt không có trong DTO; mất lượt đọc trên thẻ, trạng thái trống có nút tạo và tabpanel; test cũ bị làm yếu; có thể hiện dữ liệu studio cũ khi đổi studio; chữ viết cứng.
Bản sửa: .agy-briefs/prod-08b-fix.md, run id prod-08b-fix, từ 94665b0a. Đạt rồi mới giao TASK-8.9.

30/11 12:24 TẠM DỪNG theo yêu cầu của Kiên (không phải do hết hạn mức). Lượt prod-08b-fix chạy từ 11:45, đã commit d92db515 (sửa ESLint và tách hàm dùng chung, theo tiêu đề commit; CHƯA nghiệm thu). Phần sửa P01 còn dở, chưa commit, nằm trong .worktrees/fe-producer-screens: 4 file sửa (vi/en workspace.json, studioOverview.ts, ProducerStudioOverview.tsx), không có file mới. Chưa chạy typecheck, ESLint hay test trên phần dở để nghiệm thu. Không checkout, restore, reset, stash, clean hay xoá.
Bản sao: .agy-runs/prod-08b-fix-paused-20261130 (tracked.patch đã kiểm khớp với worktree, HEAD.txt, status.txt, agy.jsonl, console.log, task.md).
Khi chạy tiếp: run id mới (ví dụ prod-08b-fix-b), base d92db515, viết brief resume ngắn: đọc git status, git diff và git show d92db515 trước, đối chiếu với .agy-briefs/prod-08b-fix.md, chỉ làm phần còn thiếu hoặc sai. Lệnh chạy phải cho phép worktree có 4 file dở. Nghiệm thu cả d92db515.

30/11 12:3x: Kiên yêu cầu kiểm tra và làm tiếp. Đối chiếu: HEAD d92db515 + 4 file dở đúng như ghi chú. Giao làm tiếp run id prod-08b-fix-b theo .agy-briefs/prod-08b-fix-b.md (giữ 4 file dở, chỉ làm mục A–E còn thiếu).

30/11 12:3x (UTC 05:3x): Kiên yêu cầu chạy tiếp. Đã đối chiếu: HEAD d92db515 + 4 file dở, khớp ghi chú. Giao agy prod-08b-fix-b theo .agy-briefs/prod-08b-fix-resume.md (đọc diff, làm nốt theo prod-08b-fix.md), -SkipVerify. Nghiệm thu cả d92db515.

Đính chính: lượt prod-08b-fix-b do thread Editor khởi chạy (brief prod-08b-fix-resume.md) đã bị dừng sau ~1 phút vì trùng với lượt của thread Producer (brief prod-08b-fix-b.md), không sửa code. Lượt hợp lệ là của thread Producer. Lưu ý: cùng Id nên .agy-runs/prod-08b-fix-b/task.md có thể bị ghi đè bởi brief của thread Editor (nội dung cùng mục đích).

Nghiệm thu prod-08b-fix-b (8d6546aa) + d92db515: ĐẠT. Claude tự chạy eslint trên mọi file .ts/.tsx đổi từ 7b2b7f02: 0 lỗi; tsc 0 lỗi. agy báo 83 test đạt (Claude không chạy lại). Kiểm theo diff: đọc PagedResult.items + totalCount, gọi (id,1,100), bỏ invitedAt, gửi lại bằng userId, lượt đọc trên thẻ, canCreateSeries, tabpanel 2 nhánh, chặn dữ liệu studio cũ (isSwitchingWorkspace + key). Claude bỏ 1 'as any' còn sót (659d1528). Báo cáo agy không có bảng A–E như brief yêu cầu. Chưa kiểm trên trình duyệt.
<!-- SECTION:NOTES:END -->
