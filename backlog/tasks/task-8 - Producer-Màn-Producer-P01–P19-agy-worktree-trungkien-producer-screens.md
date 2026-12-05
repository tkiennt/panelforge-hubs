---
id: TASK-8
title: '[Producer] Màn Producer P01–P19 (agy, worktree trungkien-producer-screens)'
status: Done
assignee: []
created_date: '2026-11-29T10:25:09Z'
updated_date: '2026-12-05T08:53:00Z'
labels:
  - producer
  - frontend
  - agy
dependencies: []
references:
  - .agy-runs/editor-ref/PRODUCER_SPEC.md
  - .agy-briefs/studio-ui-common.md
priority: high
ordinal: 278000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dựng lại màn Producer theo PRODUCER_SPEC.md (.agy-runs/editor-ref). agy code, Claude viết brief + nghiệm thu diff. Worktree .worktrees/fe-producer-screens, nhánh trungkien-producer-screens tách từ trungkien; không merge vào trungkien (Kien tự kiểm thử), không push. Phase 0a (component dashboard) do TASK-7 (Editor) dựng, sẽ merge vào nhánh này. Phần chưa có API: dựng UI, đọc qua src/services/pending/*.adapter.ts.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
TẠM DỪNG 29/11 theo yêu cầu Kien. agy hết quota từ prod-04; từ đó Claude tự code. Nhánh trungkien-producer-screens (worktree .worktrees/fe-producer-screens), HEAD e0485d03, chưa merge vào trungkien, chưa push.

Đã xong: prod-01 nav (806c2818, 76608bba), Phase 0a merge (c8e6c8a6), prod-02 khung SX chương (110b7b36, 628210cc), prod-03 P11+P13 (8b58f481, 703d7290), prod-04 P14 (6d7b9c3d), prod-05 P16/P19 phần lớn (e0485d03, còn thiếu test — xem TASK-8.5).

Bước tiếp theo: hoàn tất TASK-8.5 (test + dời buildGateRows) → prod-06 P15 Đọc chương + drawer Lịch sử → prod-07 P17/P18 + P12 → prod-08 P06+P01 → prod-09 P02+P03/P08 → prod-10 P07, P04/P09, P05/P10. Brief prod-05 ở .agy-briefs/prod-05-postproduction.md; prod-06+ chưa viết brief, dùng PRODUCER_SPEC.md §3.11.6, §4.5 trở đi.

Test lỗi sẵn trên trungkien (không do nhánh này): App.test.tsx, TaskGridBoard.test.tsx, ExportView.test.tsx case B3. Phần chưa có API C1/C2 dùng src/services/pending/<tên>.adapter.ts (rỗng mặc định, mock khi VITE_PENDING_API_MOCK=true).

30/11 Kiên yêu cầu tự động hoàn thành lần lượt TASK-7 và TASK-8, cách làm và quy tắc test thu hẹp ghi ở TASK-7. Không merge, không push.
Thứ tự: 8.7 (đang chạy prod-07b) → 8.8 → 8.9 → 8.10. TASK-8.6 (e1d91629) nghiệm thu riêng; nếu chưa đạt thì sửa trước 8.8.

30/11 12:24 TẠM DỪNG theo yêu cầu của Kiên, không có lượt agy nào chạy. TASK-8.5, 8.6, 8.7 Done. TASK-8.8 In Progress: có 4 file sửa dở chưa commit trên d92db515 (xem ghi chú TASK-8.8). Thứ tự còn lại: 8.8 → 8.9 (gồm bảng khối lượng theo người của SeriesDashboardView) → 8.10 (gồm nút Thêm ngôn ngữ phát hành). Nhánh trungkien-producer-screens chưa merge, chưa push, chưa kiểm trên trình duyệt.

30/11 07:46 UTC Kiên: không test từng bước; code xong hết (prod-09, prod-10) rồi test một lần. prod-09 đã chạy trước lệnh này (brief có test thu hẹp). prod-10 brief .agy-briefs/prod-10-bible-revenue-settings.md: viết test nhưng không chạy, chỉ tsc + eslint. Sau prod-10: chạy một lượt test các file test Producer.

30/11 19:0x: code TASK-8 xong hết (prod-10 + prod-10-fix). Lượt test một lần Producer (Claude, subagent, 8a8ae1cd): 35 file + 1 file mới; 5 test đỏ. Lỗi code: StudioMembersView t() thiếu tham số ({count}/{name} hiện nguyên); SeriesRevenueView ô chưa có bản dịch hiện — thay vì chip; bộ lọc ngôn ngữ sai role. Test sai: Producer yêu cầu vẽ lại — đặc tả gốc Q22 cho phép, giữ code. Gộp với 11 điểm còn lại của nghiệm thu prod-10-fix → .agy-briefs/prod-testfix.md (13 mục), agy chạy sau editor-testfix (hàng đợi 4). Lệch nhỏ chưa làm: P05 UpdateWorkspaceRequest chưa có RowVersion (cần BE).

30/11 21:0x: prod-testfix (agy, a7c3902e, 374ef60c) ĐẠT theo diff; Claude bỏ comment 'Item N' (ded6a2f6). Claude tự chạy: tsc 0, 8 file test (5 view, ProducerBibleLayout, revenue lib, AppShell) 63/63 xanh. Bỏ câu 'đang chặn Ch.x' vì không có nguồn readiness trong BibleEntryDto. Producer XANH → bước #6b: merge editor + producer vào trungkien (local, không push) đang chạy (subagent).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Màn Producer P01–P19 xong và đã merge vào trungkien local (b864d8a9, 14 file conflict đã giải, chưa push). Test một lần (8a8ae1cd) rồi sửa (prod-testfix, ded6a2f6). Sửa sau merge c3536c9d: bỏ 2 khoá chuỗi 'confirm'/'actions' trong common.json đè object dùng chung toàn app; trả nhãn seriesDashboard cho SeriesDashboardView, nhãn ê-kíp P06 sang producer.crew.*; workspace.service đọc lỗi theo hình dạng response (409 hiện đúng). Sau merge: tsc 0, eslint 0, test Producer xanh (6 file nhạy cảm 82/82); lỗi có sẵn còn: ExportView case B3, App.test.tsx, TaskGridBoard. Còn ngoài phạm vi: P05 UpdateWorkspaceRequest chưa có RowVersion (cần BE). Chưa kiểm trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->
