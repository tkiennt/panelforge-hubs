---
id: TASK-14
title: >-
  [SFX] SFX từ kịch bản/ô nhập chữ, danh mục font/cỡ, công cụ SFX và AI dịch SFX
  (plan 12, 14)
status: Done
assignee: []
created_date: '2026-11-30T18:30:30Z'
updated_date: '2026-12-06T06:24:40Z'
labels:
  - letterer
  - translation
  - sfx
dependencies: []
references:
  - panelforge-hub/docs/note/plans/12_SFX_MULTILINGUAL_PLAN.md
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
ordinal: 88000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kế hoạch ở panelforge-hub/docs/note/plans/12_SFX_MULTILINGUAL_PLAN.md (commit hub d2fb858, chưa push), lập từ khảo sát Koharu, BallonsTranslator, comic-translate, manga-image-translator, TypeBubbleX… (giấy phép đã kiểm: GPL-3.0 chỉ học ý tưởng; Apache/MIT dùng được kèm thông báo; không giấy phép thì không chép). Giai đoạn: A (gắn TASK-11.5 lt-04) SFX-01 góc nghiêng — BE đã có NewRotation, FE overlay chưa vẽ xoay nên lệch ảnh xuất; SFX-02 màu 3 lựa chọn + viền nền; SFX-03 Vừa bóng (fitFontSize có sẵn); SFX-04 áp kiểu hàng loạt. B (cần TASK-10.3/10.4/10.5/10.7, TASK-11.6): SFX-05 Thay thế / Giữ gốc + chú thích / Không áp dụng; SFX-06 AI gợi ý dịch SFX qua AiSuggestion; SFX-07 đồng hồ vừa bóng bản dịch. C: SFX-08 bóng đổ, giãn chữ, font theo ngôn ngữ. D: SFX-09 chữ dọc + font CJK khi mở CJK. E (không làm): SFX-10 xoá chữ trên ảnh bằng ML.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12: Kiên đồng ý cả 9 đề xuất (plan 12 §5, hub ee04a23 + f8a5d19, chưa push): Q1 trường Gloss ≤40 ký tự trên bóng dịch KeepOriginal; Q2 SFX chữ mặc định Thay thế, SFX vẽ tay mặc định Giữ gốc + chú thích, chưa theo Bible; Q3 góc kéo tự do −45°…45° bước 5° + nút về 0°; Q4 không làm bóng đổ/giãn chữ đợt này; Q5 không cam kết CJK; Q6 lớp SFX vẽ tay riêng, bỏ ML; Q7 dịch máy + AI đều qua AiSuggestion (TASK-10.7); Q8 sửa đặc tả BR-34(2) theo code; Q9 chấp nhận lệch ±1px.

03/12: Đối chiếu code trungkien: giai đoạn A/B plan 12 phần lớn đã xong qua TASK-10/11 (nghiêng −45..45, 3 màu, viền, Vừa bóng, Disposition, đặt hàng loạt SFX). Còn thiếu Gloss (Q1). Lập plan 14_SFX_TOOL_PLAN.md (công cụ SFX: thư viện kiểu + từ điển, warp tham số, xem Gốc/Dịch/Song song, kiểm khi nộp, AI gợi ý SFX). Sub-task TASK-14.1..14.10, chờ Kiên chốt Q-T1..Q-T8 ở TASK-14.10.

03/12 (sau): Kiên chốt kho SFX riêng, nhỏ, dùng chung cả hệ thống, trọng tâm ô nhập font và cỡ, rồi đồng ý cả Q-T3..Q-T15 (plan 14 §6): warp tham số, viền kép, rỗng ruột, giãn chữ; bỏ SFX dưới tranh, trang chú giải, phiên âm trên ảnh, tải font riêng; kho Studio/Series để sau; Reader có nút Xem bản gốc (plan 07 RDR-15). Bắt đầu từ TASK-14.4 ‖ TASK-14.11.

2026-12-06: Đã rà soát và thu hẹp phạm vi theo Q-T16/Q-T17: bỏ hoàn toàn kho SFX hệ thống, SFX chỉ lấy từ dòng sfx của kịch bản bộ truyện hoặc nhập tay qua SfxInput (bàn chữ/bàn dịch). AI dịch phần SFX (TASK-14.9) đã hoàn thiện đầy đủ BE + FE.

2026-12-06 (thread SFX): mọi sub-task 14.1–14.11 đã Done. Lượt cuối: BE c845a8f7 (Dela Gothic One, kiểm hệ chữ theo ngôn ngữ), FE 34a8cbf3 / 43ab3637 / 327577f3, hub 40b3a18 (spec). Còn mở cho đợt sau: thêm 4–6 font SFX ứng viên (Q-T15) sau khi kiểm bằng mắt dấu tiếng Việt.
<!-- SECTION:NOTES:END -->
