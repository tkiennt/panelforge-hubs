---
id: TASK-81
title: Gộp "AI chữ" và "AI dịch" thành một khái niệm "AI" (plan 28 AIU)
status: To Do
assignee: []
created_date: '2026-12-11T04:17:03Z'
labels:
  - ai
  - translation
  - be
  - fe
dependencies: []
documentation:
  - docs/note/plans/28_AI_UNIFIED_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
  - docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: medium
type: task
ordinal: 493000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên muốn bỏ sự phân biệt giữa "AI chữ" (tuyến Text: viết, rút gọn thoại, kiểm tra nhất quán) và "AI dịch" (tuyến Translation: dịch ấn bản, gợi ý SFX). Hiện Admin phải đặt hai tuyến và có hai công tắc riêng. Trên cùng bàn chữ, nút rút gọn và nút gợi ý dịch có thể một cái chạy, một cái không. Dịch còn có hạn mức, sổ dùng và kỳ tháng riêng. Bản đọc mã cũng thấy dịch không đi qua giới hạn lượt gọi AI (E1) và không vào báo cáo dùng AI (E2). Báo cáo đầy đủ: bảng điểm tách đôi, lỗi E1–E7, ba mức gộp, câu hỏi Q1–Q9 ở plan 28. Phần đổi enum/DB/API chờ Kiên chốt Q1–Q9; Mức 3 cần sửa spec Q51(5).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên đã chốt Q1–Q9 của plan 28 và kết quả được ghi vào plan 28 (và spec nếu đổi Q51(5))
- [ ] #2 Người dùng Producer/contributor thấy một tên gọi "AI" thống nhất, vi và en đầy đủ, i18n:check xanh
- [ ] #3 Theo mức đã chốt: Admin đặt được một tuyến AI cho cả viết và dịch, một công tắc tắt cả hai
- [ ] #4 Dịch tính vào giới hạn lượt gọi AI nếu Q3 được chốt có
- [ ] #5 Hạn mức ký tự dịch không còn hiện ở chỗ nó không có tác dụng
- [ ] #6 Test module ai/translation/quota liên quan xanh; không có migration nào chạy khi chưa được Kiên đồng ý
<!-- AC:END -->
