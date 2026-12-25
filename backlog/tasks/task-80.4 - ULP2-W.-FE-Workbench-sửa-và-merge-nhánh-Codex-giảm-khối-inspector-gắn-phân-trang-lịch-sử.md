---
id: TASK-80.4
title: >-
  ULP2-W. [FE] Workbench: sửa và merge nhánh Codex, giảm khối inspector, gắn
  phân trang lịch sử
status: Done
assignee: []
created_date: '2026-12-10T18:53:55Z'
updated_date: '2026-12-25T07:28:10Z'
labels:
  - ui-loop
  - workbench
dependencies: []
parent_task_id: TASK-80
priority: medium
type: enhancement
ordinal: 492000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge: bàn vẽ chỉ mở một panel phụ mỗi lần, và breadcrumb dùng i18n (`2c6e8132`).

Chưa merge: nhánh `feature/ui-workbench-cx` (`1a4fbdae`, worktree `panelforge-agent-ui-workbench-cx`). Lượt Codex thứ hai bị chặn. Trước khi merge phải sửa 3 điểm trong `LettererDeskShell.tsx`:
1. `showStatus` đang so sánh nhãn đã dịch.
2. Số bóng đang lấy bằng regex cắt chuỗi `detail`, cần lấy từ dữ liệu.
3. `p.badge` đã bị bỏ, cần xem lại badge này chứa gì.
Writer Bible cũng chưa được xem trên màn hình.

Chưa làm:
- Gộp 2 tầng lọc ở bàn chữ. Việc này đụng component dùng chung `LetteringScriptPanel`, cần Main cho phép.
- Hồ sơ Artist đổi sang danh sách dòng.
- Inspector Artist giảm từ 5 khối còn 2.
- Gộp thanh trên của bàn viết.
- Gộp 2 rail ở bàn vẽ.
- Thêm "Xem thêm" hoặc phân trang cho lịch sử trang, lịch sử chương và phiên bản kịch bản.

Worktree còn giữ: `panelforge-agent-ui-workbench` và `panelforge-agent-ui-workbench-cx`.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đã sửa 3 lỗi trong `LettererDeskShell`:
- chip trạng thái chọn theo tone bad/warn thay vì so nhãn đã dịch;
- bỏ regex cắt chuỗi `detail`;
- trả lại nhãn "Của bạn" khi không có chip.
Đã bỏ bảng mã số danh mục Bible mà Codex tự đoán, vì API trả enum dạng chuỗi. Merge vào FE trungkien ở `4bfb26e6`. tsc sạch, test letterer và writer/script 231/231 pass. Các mục "Chưa làm" vẫn còn nguyên.

Ngày 2026-12-11 đã dọn worktree `panelforge-agent-ui-workbench-cx` và xoá nhánh `feature/ui-workbench-cx`. Worktree `panelforge-agent-ui-workbench` (`32e7d096`, đã nằm trong trungkien) vẫn còn, dùng tiếp cho các mục "Chưa làm".

2026-12-11 (ui-workbench, nhánh feature/ui-workbench-fe, chưa merge): inspector bàn vẽ còn 2 khối (lưới khung; hàng khung đang chọn + dòng phiên bản + nút AI). SplitPanelStrip bỏ ảnh xem trước lớn, tiến độ/lọc chỉ hiện khi còn khung thiếu. ArtworkVersionStrip ẩn chip khi chỉ 1 bản. VisualConsistency bỏ thẻ con. Lịch sử trang có nút Xem thêm theo trang API; ChapterHistoryDrawer 30/lần, ScriptVersionsDrawer 20/lần. Ảnh r3-inspector-* trong workbench-shots. Chờ Orchestrator OK merge.

### Sau deploy
- `badge:check` lỗi cứng ở `src/roles/writer/components/script/PanelStageModal.tsx`: chip Era tự dựng có glyph "·", `aria-label` "Gỡ …" viết cứng. Brief sẵn: `SEP490/.agy-briefs/ui-wb-1.md` (giao agy).
- `badge:check` lỗi cứng ở `src/shared/features/my-todos/RoleCountChips.tsx`: chuỗi "( series)" viết cứng, cần i18n vi/en và ẩn chip có số đếm 0. Brief sẵn: `SEP490/.agy-briefs/ui-wb-2.md` (giao Codex, `-Model gpt-5.6-sol`).
- Hai brief chưa chạy vì đã chuyển ưu tiên sang deploy (Orchestrator, 2026-12-11).
- Trang đọc ở 375 px: mục lục mở sẵn chiếm gần hết chiều ngang, nên thu mặc định dưới `md`.

### Dừng 2026-12-11 (Kiên: dừng task, lưu backlog)
- Nhánh `feature/ui-workbench-fe`, worktree `D:\FPT-STUDY\10_FALL-2026\SEP490\panelforge-agent-ui-workbench\panelforge-fe` (giữ nguyên, có junction `node_modules`: `cmd /c rmdir` trước khi `git worktree remove`).
- Commit: `f1662b3a` (artist), `eb131b61` (reader, TASK-80.3), `87bebe52` (merge trungkien `33be2a40` vào nhánh làn, đã có AIH `7dfd62ab` và Reader `2e96d9c3`). Commit cuối: `87bebe52`.
- Orchestrator đã audit OK dải `5c690580..eb131b61`. Sau khi gộp trungkien: tsc 0 lỗi, test các file đã sửa 98/99 (ca đỏ có sẵn: ArtistCanvaSidebar "switches to Script tab… slugline"), i18n vi/en khớp, badge:check không thêm lỗi, bàn vẽ không có lối vào sinh ảnh AI.
- **Chưa merge vào trungkien.** Việc còn lại: `git merge --no-ff feature/ui-workbench-fe` trong checkout chính `panelforge-fe` (khi sạch), rồi dọn worktree. Không push.
- Nút "Tự kiểm thiết kế" đã ẩn ở bàn vẽ (Kiên), API giữ nguyên.
- Còn sau deploy: mục "Sau deploy" ở trên (brief `ui-wb-1.md`, `ui-wb-2.md`).

2026-12-11 (gom nhánh): phần Artist (inspector gọn, phân trang lịch sử trang, ẩn nút Tự kiểm thiết kế) từ f1662b3a đã vào trungkien FE ở `3f506d54` (chưa push). Lỗi có sẵn trên trungkien, chưa sửa: ArtistCanvaSidebar.test 'switches to Script tab…' và ArtistChapterSelectionView.test 'renders one compact row per chapter…'.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Inspector bàn vẽ gọn lại và lịch sử có phân trang, merge FE 3f506d54 (2026-12-11). Hai test hỏng có sẵn của Artist đã sửa ở c40e4c47. Đóng khi rà plan 2026-12-25.
<!-- SECTION:FINAL_SUMMARY:END -->
