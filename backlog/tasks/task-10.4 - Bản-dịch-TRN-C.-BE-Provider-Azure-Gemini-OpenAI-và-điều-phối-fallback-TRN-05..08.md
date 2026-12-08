---
id: TASK-10.4
title: >-
  [Bản dịch] TRN-C. [BE] Provider Azure/Gemini/OpenAI và điều phối fallback
  (TRN-05..08)
status: Done
assignee: []
created_date: '2026-11-30T06:40:47Z'
updated_date: '2026-12-07T05:15:32Z'
labels:
  - translation
  - backend
dependencies:
  - TASK-10.3
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 263000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
- Xây luồng provider dịch theo batch gắn elementId, mở rộng cặp ngôn ngữ theo ContentLanguages.
- Provider đích: Azure Translator, Gemini và ChatGPT/OpenAI. LibreTranslate đã ra khỏi phạm vi. Model và cách đo token riêng của OpenAI còn cần chốt.
- Kiểm tra sức khỏe từng provider. Điều phối theo strategy, bỏ provider tắt/hết quota, timeout/retry, primary → fallback, kiểm kết quả 1-1 theo elementId, ghi log và reserve/settle theo quyết định BC-07–BC-09.
- Giữ các mã lỗi nghiệp vụ ổn định cho lỗi provider, sai elementId, hết quota và nguồn chưa sẵn sàng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Unit test: primary OK; primary 429 → fallback; fallback tắt; tất cả lỗi; hết token → machine; hết tất cả → lỗi QUOTA_EXCEEDED
- [x] #2 Kết quả thiếu/thừa/trùng elementId bị từ chối, không lưu
- [x] #3 attempt_chain ghi đúng thứ tự provider
- [x] #4 Hiển thị mức dùng dịch theo từng provider và đúng đơn vị; provider dùng cùng meter phải ghi rõ hạn mức Studio dùng chung, không nhân đôi quota.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Tách read model usage theo provider từ sổ giữ chỗ hiện có và hiển thị trong chi tiết tài nguyên Admin. Giữ quota theo meter Studio và ghi rõ giới hạn dùng chung. Provider/model OpenAI chưa chốt meter; không gán mặc định khi chỉ hiển thị. Sau đó tiếp tục provider và orchestrator theo AC 1–3.

Tích hợp client Azure Translator, Gemini generateContent và OpenAI Chat Completions qua cấu hình máy chủ, không mặc định model hoặc meter OpenAI. Azure đối chiếu số dòng theo thứ tự API; Gemini/OpenAI trả JSON chứa elementId. Dùng orchestrator với cấu hình Series, kiểm batch theo tập ID, giữ chỗ/quyết toán theo ledger, retry có giới hạn và fallback theo cấu hình. Kiểm tra provider bằng mẫu tổng hợp qua client; nối API nghiệp vụ ở TASK-10.5. Kiểm thử hợp đồng HTTP và điều phối, sau đó chỉ commit/push phạm vi task và các phụ thuộc chưa commit bắt buộc.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.1/5.4. Provider và fallback; lỗi rõ, kết quả batch một phần, retry chống tính trùng, dịch tay tiếp tục. Phí lỗi/fallback chờ TASK-16.2.

Chốt lại 2026-12-02: bỏ LibreTranslateService và không chuyển Libre sang provider mới. Provider đích: Azure, Gemini và ChatGPT/OpenAI. Bỏ Libre khỏi phương án fallback và quota; cấu hình model/meter OpenAI còn cần chốt. Việc gỡ luồng cũ theo dõi tại TASK-10.4.1.

Đã hiển thị mức dùng/giữ chỗ theo provider trong Tài nguyên → Chi tiết Studio → Quota dịch. API nhóm theo provider + meter từ ledger. Hạn mức theo ký tự/token vẫn cấp theo Studio. Test PostgreSQL xác nhận Gemini và OpenAI dùng cùng quỹ token trong dữ liệu thử nghiệm. Kiểm thử mục tiêu: 32 backend, 10 frontend, TypeScript typecheck đạt. AC1–3 tiếp tục theo kế hoạch provider/fallback.

Đã xác minh theo từng AC: primary/fallback/429/quota/retry trong unit test; thiếu/thừa/trùng/ID lạ/từ chối tính phí; PostgreSQL lưu đúng thứ tự Azure (429, không phí) → Gemini (thành công) và requestId lặp không tính thêm. 65 backend và 10 frontend đạt. Client provider dùng phản hồi HTTP giả lập. Chưa có kiểm thử gọi dịch vụ thật bằng API key; OpenAI cần model/meter khai báo. Backend commit 9190f737; frontend commit 85672643.

2026-12-07 nhận từ TASK-16.2 (đã đóng): còn mở câu hỏi đơn vị đo cho OpenAI (ký tự hay token). Master Spec dòng 86 ghi 'cần chốt'; code hiện nhận cả hai meter cho OpenAI (`TranslationUsageLedger.cs:124`). Cần Kiên chốt rồi ghi vào Nhật ký quyết định.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Tích hợp Azure Translator, Gemini và OpenAI qua HTTP; xác thực batch 1-1 theo elementId và trả đúng thứ tự. Điều phối primary/fallback theo Series, giữ chỗ trước HTTP, retry có giới hạn và quyết toán đúng một lần khi batch hợp lệ. Sổ ghi thứ tự lần thử; kiểm tra sức khỏe chỉ dùng mẫu cố định. Quota Admin hiển thị mức dùng theo provider và số dư chung theo đơn vị. Đạt 65 test backend (gồm PostgreSQL) và 10 test frontend. TASK-10.5 nối API nghiệp vụ và bàn dịch. OpenAI yêu cầu model/meter cấu hình rõ.
<!-- SECTION:FINAL_SUMMARY:END -->
