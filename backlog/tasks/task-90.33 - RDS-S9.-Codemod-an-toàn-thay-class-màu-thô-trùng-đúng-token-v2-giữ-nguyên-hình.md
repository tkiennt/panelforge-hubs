---
id: TASK-90.33
title: >-
  RDS-S9. Codemod an toàn: thay class màu thô trùng đúng token v2, giữ nguyên
  hình
status: Done
assignee: []
created_date: '2026-12-16T05:52:19Z'
updated_date: '2026-12-16T08:33:32Z'
labels:
  - v3
  - RDS
  - fe
  - sync
milestone: m-1
dependencies:
  - TASK-90.31
  - TASK-90.29
parent_task_id: TASK-90
priority: high
type: chore
ordinal: 565000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Trên trungkien có 6.782 class palette thô, 730 giá trị tuỳ ý và 703 mã hex trong 398 file; các chỗ này không đổi theo bộ UI. Một phần class thô có giá trị trùng đúng một token v2 ở cả sáng và tối (RDS-S4 đánh dấu). Thay những chỗ này bằng class token thì hình không đổi mà màn bắt đầu đổi theo bộ. Chỗ không trùng đúng để lại cho RDS-08 sau khi có bản sắc v3. Đây là bước đầu của RDS-08 làm sớm, chỉ với ánh xạ chắc chắn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Script codemod đọc danh sách trùng đúng từ RDS_TOKEN_MAP.md hoặc báo cáo ui:debt, không ghi cứng bảng
- [x] #2 Chỉ thay class có giá trị bằng nhau ở sáng và tối; mọi chỗ khác giữ nguyên
- [x] #3 Chạy theo thư mục, mỗi thư mục một commit kèm test của thư mục đó xanh
- [x] #4 Ảnh mốc RDS-S5 không đổi sau mỗi đợt
- [x] #5 Baseline ui:debt hạ sau mỗi đợt; báo cáo số chỗ đã chuyển và còn lại
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: giao Codex (Orca, dispatch ctx_55dfa37eb99d), worktree panelforge-agent-rds-s9, nhánh feature/rds-s9-fe từ trungkien 5635f6f1, brief _scratch/.agy-runs/tasks/rds-s9.md. Phát hiện RDS_TOKEN_MAP.md bị hỏng (byte UTF-16, NaN, 865/866 đánh dấu trùng): S9 tính lại bảng trùng đúng từ CSS (palette Tailwind v4 + lớp vá tối) và ghi lại file. Bỏ qua src/roles/admin và file có scope .pf-paper-light/.pf-band-dark. RDS-S5 (ảnh mốc) chưa có: bằng chứng giữ hình là bảng trùng giá trị sáng/tối.

2026-12-16 Claude review: Codex (Orca) commits 64570989..933d655f, merge trungkien 6d1a26a7. scripts/codemod-token-classes.mjs tính bảng trùng từ CSS nguồn (palette Tailwind v4 + lớp vá tối), không ghi cứng. Kết quả: 0 class thô trùng token ở cả sáng và tối (token ngữ nghĩa đổi màu khi tối), chỉ 45 class trùng giá trị tối nên chỉ đổi được 62 class biến thể dark: (vd dark:bg-stone-900 -> dark:bg-studio-paper-pure). palette 6782 -> 6720. Bỏ qua src/roles/admin và file render trong .pf-paper-light/.pf-admin. RDS_TOKEN_MAP.md viết lại UTF-8 (hub ffbe08b), có thêm mục màu CSS chưa trùng của RDS-S8. Test đỏ trên các thư mục (~20, gồm App.test, AppShell, routes.*, StudioOverviewView, AiAssistPanel, ArtistDeskView...) đã đỏ sẵn theo log base của worker; src/app không có thay đổi nào. tsc qua. Kết luận cho RDS-08: đổi class thô sang token chỉ làm được khi có bộ v3 hoặc chấp nhận đổi hình ở chế độ tối. Còn mở AC#4 (ảnh mốc RDS-S5 chưa có).

2026-12-16 đo lại trên trungkien 6d1a26a7: codemod-token-classes.mjs --dry-run src ra 0 chỗ còn thay được (110 file bỏ qua vì scope admin/pf-paper-light), nên phần trùng đúng đã hết. Còn AC#4: ảnh mốc RDS-S5 đang làm (Codex, TASK-90.29). Vì các đợt đã merge trước khi có ảnh mốc, ảnh trước/sau không chụp lại được; cần Kiên chốt: chấp nhận test so giá trị tính ra làm bằng chứng và dùng ảnh S5 làm mốc từ nay, hay chụp lại từ commit trước đợt.

2026-12-16 Kiên chốt nghiệm thu giữ hình bằng test giá trị; AC#4 đạt theo bảng trùng giá trị sáng/tối tính từ CSS nguồn của codemod. Các đợt sau so với ảnh RDS-S5.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
scripts/codemod-token-classes.mjs tính bảng trùng đúng từ CSS nguồn, không ghi cứng. Không có class thô nào trùng token ở cả sáng và tối; chỉ đổi được 62 class biến thể dark:, palette 6782 -> 6720. Chạy lại ra 0 chỗ. Kết luận cho RDS-08: đổi class thô sang token chỉ làm được khi có bộ v3 hoặc chấp nhận đổi hình ở chế độ tối. Giữ hình nghiệm thu bằng bảng trùng giá trị (Kiên chốt 2026-12-16).
<!-- SECTION:FINAL_SUMMARY:END -->
