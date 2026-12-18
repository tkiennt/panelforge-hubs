---
id: TASK-95
title: WV3. Rà và hoàn thiện luồng soạn kịch bản Writer theo spec V3
status: Done
assignee: []
created_date: '2026-12-17T11:04:42Z'
updated_date: '2026-12-18T06:21:39Z'
labels:
  - writer
  - v3
  - fe
  - be
dependencies: []
references:
  - panelforge-hub/docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md §5.1–5.7
  - >-
    panelforge-hub/docs/note/plans/33_V3_UI_REDESIGN_PLAN.md §6.3
    RDS-V20/V23/V42
  - _scratch/writer-v3-audit/ (39 ảnh audit)
priority: high
type: bug
ordinal: 590000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu (2026-12-17) ưu tiên luồng sản xuất kịch bản của Writer theo V3 trước UI collab. Đã chạy audit trên trình duyệt thật (FE :5173, API :5045), kết quả: 0 lỗi chặn, 7 lỗi nặng, 5 lỗi nhẹ.

Q21: Kiên chọn A — giữ cảnh báo, không chặn gửi duyệt (spec Q21-V3, hub 4892b3d). Gate 1 vẫn chặn cứng.

Dữ liệu audit có thể bỏ qua: Series "Audit Writer V3 mxrda5t9" trong KomaForge Studio.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 [BE] Đổi số chương PreProduction trả threadsPointingAtOldNumber (N2)
- [x] #2 [BE] Gộp thông báo gửi duyệt/góp ý theo chương trong 5 phút, gửi lại có câu riêng (MK-5, MK-7)
- [x] #3 [FE] Tạo chương số thập phân (2.5)
- [x] #4 [FE] Hộp đổi số chương có cảnh báo tuyến trỏ số cũ
- [x] #5 [FE] ConfirmDialog trước Rút về bản thảo ở Kho và màn soạn (RDS-V42)
- [x] #6 [FE] Nút luôn là Gửi duyệt; nhãn Kịch bản đã khoá dùng icon Snowflake (RDS-V23)
- [x] #7 [FE] Chỉ hiện Xoá chương cho chương trống, PreProduction
- [x] #8 [FE] Sửa chữ: tiêu đề danh sách, hộp định nghĩa, bước mục nháp, Quần chúng không gắn Chưa có Canon
- [x] #9 [FE] Thẻ góp ý giữ cả chuỗi trả lời sau Mở lại; bỏ cờ Nội dung đã đổi sai
- [x] #10 [FE] Hộp gửi duyệt liệt kê mục nháp chưa định nghĩa với nút Định nghĩa / Quần chúng (Q21-V3)
- [x] #11 Merge FE vào trungkien, chạy E2E luồng Writer trên API mới
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Trạng thái khi tạm dừng (2026-12-17)

**BE — xong, đã merge vào trungkien 52a14f02 (chưa push).**
- 1c19af72 N2: `PUT /api/chapters/{id}` trả các trường ChapterDto cộng `threadsPointingAtOldNumber: [{threadId,title}]`. Khớp theo `PlotThread.PlannedPayoffChapter == số cũ`. Không tự sửa tuyến.
- 819a6b2c MK-5/MK-7: `Notification.Refresh`; `ScriptNotifications.GroupWindow` = 5 phút. Gửi lại có tiêu đề "Writer đã cập nhật bản gửi duyệt Chương N"; góp ý gộp thành "{n} góp ý mới trên Chương N".
- Test: 168/168 lớp liên quan pass. Không có migration.

**FE — worktree `panelforge-agent-wv3-fe/panelforge-fe`, nhánh `feature/wv3-fe-fe` (gốc 05a5266c). CHƯA merge.**
- Đã commit 9 việc (AC #3–#9):
  - 95341d3d số thập phân
  - 78c53a3d hộp đổi số chương
  - ae830049 xác nhận Rút về bản thảo
  - d0df4b19 nút Gửi duyệt
  - 22694a91 Snowflake
  - 1cf2fe86 Xoá chương
  - 61ade339 chữ
  - 9b2125cd chuỗi góp ý
  - 6bb2bc7b token
- AC #10 đang làm dở, CHƯA commit. Các file: `SubmitDraftEntries.tsx` (mới), `useScriptWorkingCopy.ts`, `ConfirmContext.tsx`, `ScriptEditorView.test.tsx`, `locales/{vi,en}/production.json`.
- Chưa chạy lại tsc, i18n:check hay vitest trên toàn nhánh sau khi bị dừng. Báo cáo cuối của worker không có.

## Việc tiếp theo
1. Xem và hoàn thiện AC #10. Riêng thay đổi ở `ConfirmContext.tsx` (shared) cần review kỹ vì là OCP.
2. Chạy tsc, i18n:check, ui:debt và vitest các file đã chạm, rồi review diff 9 commit.
3. Merge `feature/wv3-fe-fe` vào trungkien FE.
4. Dựng API từ BE 52a14f02 cùng FE, rồi chạy E2E luồng Writer (thêm spec).
5. Dọn worktree:
   - wv3-be: đã merge, có thể remove.
   - wv3-fe: rmdir junction node_modules trước, rồi mới remove.
   - Thư mục `_col-api` (detached, dùng chạy API audit).

## Kiểm tra 2026-12-18
- FE đã merge vào trungkien qua **f1796895** (10 commit: 9 commit cũ cộng cce03b1f, hộp gửi duyệt liệt kê mục nháp Q21-V3). Worktree wv3-fe đã được dọn.
- Review `ConfirmContext.tsx`: thêm `children?` tùy chọn, và hàm dự phòng `window.confirm` đưa lên hằng cấp module cho ổn định giữa các lần render. Không phá chỗ gọi cũ.
- Trên trungkien: tsc sạch, i18n:check sạch, vitest 7 file đã chạm **138/138**.
- **Còn AC #11 (phần E2E):** chưa có spec `e2e/specs/14-writer-v3-flow.spec.ts`. Brief cho Codex ở `_scratch/.agy-runs/tasks/wv3-e2e.md` gồm 9 ca. Cần dựng API từ BE ≥ 52a14f02 ở :5045 và FE ở :5173 trước khi chạy.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Luồng soạn kịch bản Writer theo V3 đã đi hết trong trình duyệt và sửa đủ 11 tiêu chí. Chưa push.

**BE trungkien:**
- 52a14f02: cảnh báo tuyến khi đổi số chương (N2), gộp thông báo gửi duyệt và góp ý trong 5 phút (MK-5, MK-7).
- efcb6905: tiêu đề thông báo hiện "Chương 1" thay vì "Chương 1.00" (BE-WV3-1, E2E tìm ra).

**FE trungkien:**
- f1796895: 9 lỗi giao diện từ audit, cộng hộp gửi duyệt liệt kê mục nháp kèm nút Định nghĩa / Quần chúng (Q21-V3: giữ cảnh báo, Gate 1 vẫn chặn).
- df88750d: E2E `e2e/specs/14-writer-v3-flow.spec.ts`.

**Kiểm tra:**
- FE: tsc và i18n:check sạch, vitest 138/138 trên 7 file đã chạm.
- BE: 168/168 và 38/38 trên các lớp liên quan.
- E2E: 10/10 trên Postgres thật (API e7f3f7da + efcb6905, FE trungkien), ảnh ở `_scratch/e2e-wv3/`.

**Chạy lại E2E:** `playwright.config.ts` dùng :3000 và tự dựng webServer, nên cần một config tạm có `webServer: undefined`, baseURL :5173, rồi đặt `E2E_API_URL=http://localhost:5045/api`.

**Dữ liệu thử còn trong DB local:** các series "E2E WV3 …" và "Audit Writer V3 mxrda5t9" trong KomaForge Studio.
<!-- SECTION:FINAL_SUMMARY:END -->
