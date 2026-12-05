---
id: TASK-8.10
title: '[Producer] prod-10. P07 Bible, P04/P09 Doanh thu, P05/P10 Cài đặt'
status: Done
assignee: []
created_date: '2026-11-29T10:25:29Z'
updated_date: '2026-12-05T08:53:40Z'
labels:
  - producer
dependencies: []
references:
  - .agy-briefs/prod-10-bible-revenue-settings.md
parent_task_id: TASK-8
ordinal: 268000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
30/11: giao agy run id prod-10 từ 023fa7f1, -SkipVerify, viết test nhưng không chạy (theo yêu cầu Kiên test 1 lần cuối). Bước 0 sửa các lỗi nghiệm thu của prod-09.

30/11 16:3x: lượt prod-10 bị ngắt lúc 15:49 (đang chạy tsc, không có kết quả cuối). Đã commit bước 0 (43ef72f6, sửa nghiệm thu prod-09). P04/P09 làm dở, chưa commit: sửa routes.tsx, vi/en production.json, SeriesRevenueView.tsx; mới StackedBarChart, langTokens, revenue.ts, StudioRevenueView, revenuePending.adapter. Bản sao: .agy-runs/prod-10-paused-20261130. Kiên yêu cầu giao tiếp: agy run id prod-10-b từ 43ef72f6 + code dở, theo .agy-briefs/prod-10-resume.md (làm nốt P04/P09 → P05 → P10 → P07, viết test không chạy, chỉ tsc + eslint), -SkipVerify. Nghiệm thu cả 43ef72f6 (thay cho lỗi prod-09 của TASK-8.9).

30/11 16:4x: prod-10-b bị ngắt khi phiên Claude đóng (chỉ sửa nhẹ langTokens.ts, chưa commit). Chạy lại run id prod-10-c, brief .agy-briefs/prod-10-resume-c.md, từ hàng đợi .agy-runs/Run-AgyQueue.ps1 trong tab terminal (không phụ thuộc phiên Claude); editor-e6 chạy nối sau.

30/11 17:43: prod-10-c xong (agy SUCCESS, 61 phút), commit e34ee3f5, bf66e8cd, f94bdabd, 27225d9e, bfb8be85, 24546b94 (P04/P09, P05, P10, P07 + test viết chưa chạy). Claude tự chạy: tsc 0 lỗi, eslint trên file đổi từ 023fa7f1 0 lỗi. Đang đọc toàn bộ diff (kể cả 43ef72f6) để nghiệm thu.

Nghiệm thu prod-10-c (subagent đọc toàn diff 023fa7f1..24546b94, Claude kiểm lại một số điểm): CHƯA ĐẠT. Nặng: dung lượng bịa ?? 38/100 GB; chuỗi công đoạn giả khi rỗng/lỗi; SeriesRevenueView nuốt lỗi 4 nguồn; StudioRevenueView làm mất chức năng ReaderStatsView cũ; ProducerBibleLayout mất luồng sửa/AI draft/stub/crowd/lịch sử, dùng trường bịa revisions/referenceImageUrl qua as any, nhiều chữ cứng, in GUID chương; switcher không đổi tên sau lưu. Vừa: maxSeats 50 bịa, 409 bắt bằng chuỗi (service mất status), lỗi chung che cả màn, panel bị ẩn khi adapter null, t() thiếu tham số, thiếu khoá bước 0, test as any + mock sai DTO. Bản sửa 27 mục: .agy-briefs/prod-10-fix.md, run id prod-10-fix, từ 24546b94, hàng đợi .agy-runs/Run-AgyQueue-2.ps1 (chạy sau editor-e6, trước BE).

Nghiệm thu prod-10-fix (61d18b75, ebe7f2fe, bc21f967): CHƯA ĐẠT nhưng gần. tsc/eslint sạch (Claude tự chạy). 21/27 đúng. Còn: SeriesRevenueView lỗi tải chương không hiện + catch nuốt editions; test 409 vẫn dựng lỗi bằng chuỗi, view còn dò chuỗi; seatQuota = activeMemberCount (hạn mức bịa); Producer thấy nút Yêu cầu làm lại trong workbench (canRequestRework gồm isProducer); ProducerBibleLayout tự gán trạng thái era (isActive ? CanonLocked : ConceptSubmitted, entry không revision = CanonLocked) và dùng chung ảnh. Lỗi mới: thiếu khoá settings.loadError/auditError; SeriesBibleView thêm query ['series',id,'chapters'] pageSize 20 trùng key với 100 và chạy cho mọi vai; any mới ở workspace.service; formatMonth trả 'T10' cả bản EN; aria-label cứng '+ Thêm mục'. Để gộp một lượt: chạy test một lần Producer ngay (subagent), rồi brief prod-testfix gồm các điểm này + lỗi test.
<!-- SECTION:NOTES:END -->
