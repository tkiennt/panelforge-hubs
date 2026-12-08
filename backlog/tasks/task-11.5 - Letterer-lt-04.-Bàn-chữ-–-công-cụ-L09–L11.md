---
id: TASK-11.5
title: '[Letterer] lt-04. Bàn chữ – công cụ (L09–L11)'
status: Done
assignee:
  - '@claude'
created_date: '2026-11-30T09:49:50Z'
updated_date: '2026-12-05T08:55:14Z'
labels:
  - letterer
  - agy
dependencies: []
parent_task_id: TASK-11
ordinal: 248000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
LETTERER_SPEC §4.2, §6 hàng lt-04. Header trạng thái/nộp/rút lại; tab Thoại & SFX; Thuộc tính theo mock; viền màu bóng lệch/va; gợi ý vị trí thoáng; tab Sửa đổi (resolve/object V2). Trường chưa có backend (Vừa bóng, góc SFX) thì ẩn. Phụ thuộc lt-03.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 01:4x: agy hết hạn mức → Claude (subagent) code theo .agy-briefs/lt-04-desk-tools.md từ 8c141262 (bước 0 a–g sửa nốt lt-03 + nối nudge, rồi header trạng thái/nộp, 3 tab, canvas).

01/12 02:0x: khảo sát SFX (plan 12) phát hiện BE đã nhận rotation (MoveElementCommand NewRotation) và ảnh xuất có vẽ xoay nhưng LetteringBalloonOverlay không vẽ → đã báo agent lt-04: không ẩn góc nghiêng SFX, overlay vẽ đúng rotation (cả Artist), thêm điều khiển góc −45°…45° bước 5° (chờ Kiên chốt Q3); Vừa bóng dùng fitFontSize có sẵn, lưu fontSize.

01/12 02:0x: lt-04 code xong (Claude subagent): afb5286a bước 0 (lỗi canvas theo nguồn, Esc vùng cấm bỏ qua IME, matchPath, khung chỉ đợi series+chương, luồng nộp ô dùng chung stageTaskSubmit.ts với Artist, 5 khoá cũ, nudge mũi tên 2/10px bật cả hai bàn), 257065bb tách AI rút gọn dùng chung, 15b67385 header LettererCellStatus, tab Thoại & SFX (Đặt n SFX), tab Thuộc tính (góc −45…45 bước 5, Vừa bóng, 3 màu SFX, viền nền), tab Sửa đổi, viền bóng theo trạng thái, overlay vẽ rotation (cả Artist). Theo báo cáo: khoá 0 thiếu, tsc/eslint 0, 11 file test 108/108. Chờ Kiên: checkLettering kiểm cả chương nên nộp từng trang bị chặn bởi trang khác. Đang nghiệm thu độc lập.

01/12 01:4x: lt-04 code xong (Claude subagent; phiên cũ đóng trước khi nó báo cáo): afb5286a bước 0 a–g, 257065bb dùng chung khối AI rút gọn, 15b67385 header trạng thái ô Chữ, 3 tab, viền canvas theo trạng thái, góc nghiêng SFX −45…45 bước 5 (newRotation), Vừa bóng (fitFontSize), overlay vẽ rotation trên cả hai bàn. Đang nghiệm thu độc lập song song với lt-05.

01/12 02:1x: Kiên chốt: điều kiện kiểm đủ chữ (checkLettering) khi nộp ô Chữ chỉ xét trang đang nộp, không xét cả chương. Đã chuyển cho phiên fork đang chạy lt-05 để sửa cùng (code dùng chung).

01/12 01:5x: lt-04 commit afb5286a, 257065bb, 15b67385 (Claude subagent phiên gốc; agent đã dừng sau khi commit). Nghiệm thu độc lập lt-04 và lượt lt-05 do phiên 'Letter' (local_f201c477) phụ trách; phiên gốc không ghi vào fe-letterer-screens nữa. Việc còn: checkLettering chỉ kiểm trang đang nộp → bước 0 lượt sau lt-05.

01/12 02:4x nghiệm thu lt-04 (reviewer độc lập): CHƯA ĐẠT, 1 Vừa + 3 Nhỏ. Kiểm: khoá 0 thiếu, tsc 0, eslint 0, 16 file test 139/139. Artist chỉ đổi 4 điểm đã báo + 2 điểm nhỏ có lợi (chip lệch kịch bản ở bàn vẽ, Enter từ phần tử con). Vừa: checkLettering kiểm cả chương chặn nộp từng trang (Claude sửa, theo quyết định của Kiên). Nhỏ: Đặt n SFX không dừng khi lỗi (agy), khung vẫn chờ lô việc khi chưa có chương, Đã sửa nộp lại ở trang khác phải bấm hai lần (agy). Đã chuyển sang phiên Letter.

01/12 02:2x: nghiệm thu độc lập lt-04 (reviewer phiên gốc, 8c141262..15b67385): CHƯA ĐẠT, 1 Vừa + 3 Nhỏ. Khoá 0 thiếu, tsc 0, eslint 0, 16 file test bàn vẽ/bàn chữ 139/139; Artist không đổi hành vi ngoài các điểm có chủ đích (nudge, rotation, khối AI, luồng nộp ô chung) + 2 cải thiện nhỏ. Lỗi: (1 Vừa, Claude làm — code dùng chung) useLetterCellActions.ts:51-53, 275-277 checkLettering kiểm cả chương → checkLettering(pageIds?), bàn chữ truyền [page.id], Artist mặc định cả chương; (2 Nhỏ, agy) LettererLetterPanels.tsx:116-123 Đặt n SFX nuốt lỗi từng lần addElement → dừng ở lỗi đầu, gộp 1 toast k/n; (3 Nhỏ, ghi nhận) khung chương chờ lô việc khi chưa có chương hiển thị; (4 Nhỏ, agy) Đã sửa, nộp lại với CR trang khác phải bấm 2 lần (LettererDeskView.tsx:269-274). Ghi nguồn token cho SFX_COLORS/SFX_OUTLINE (textStyle.ts:42-45). Làm ở bước 0 lượt kế sau khi lt-05 commit.

01/12 02:5x: Claude sửa lỗi Vừa (code dùng chung) 1251e77c: checkLettering(pageIds?) — bàn chữ chỉ kiểm trang của ô đang nộp (cell.pageId), bàn vẽ Artist không truyền nên vẫn kiểm cả chương; bóng mọi trang vẫn nạp để dòng đặt ở trang khác không bị tính thiếu. tsc/eslint sạch, 11 file test (letterer, lettering, ArtistDeskView) 105/105. Còn lỗi Nhỏ 2, 4 + ghi nguồn token SFX → lượt sửa gộp với nghiệm thu lt-05.

01/12 03:3x: lỗi nhỏ 2 (Đặt n SFX) và 4 (Đã sửa nộp lại trang khác) sửa trong ca2b8121, nghiệm thu đạt. lt-04 DONE.
<!-- SECTION:NOTES:END -->
