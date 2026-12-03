---
id: TASK-10
title: >-
  Dịch thuật đa ngôn ngữ (TRN): AI dịch + quota + duyệt bản dịch trên nền ấn bản
  BR-34
status: Done
assignee: []
created_date: '2026-11-30T06:40:08Z'
updated_date: '2026-12-03T08:23:58Z'
labels:
  - translation
  - edition
dependencies: []
references:
  - >-
    C:/Users/ASUS/Downloads/PanelForge_Translation_Module_Implementation_Plan.txt
  - >-
    PanelForge_FA26SE251/src/PanelForge.Domain/Entities/Content/ChapterEdition.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.API/Controllers/ChapterEditionsController.cs
  - panelforge-fe/src/shared/features/language-edition/TranslationDeskView.tsx
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
priority: high
type: feature
ordinal: 267000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dịch thuật đa ngôn ngữ trên nền BR-34. Admin quản lý nhà cung cấp Azure, Gemini, OpenAI và cấp quota ký tự/token cho Studio. Producer cấu hình dịch theo Series, mở ấn bản và phân công Letterer ngay từ đầu. Letterer bắt đầu dịch từng trang sau khi Editor duyệt Pencil và Letterer Original nộp trang, không cần chờ Editor duyệt Original. Trong Bàn Letterer, tab Dịch hiện từ lúc mở ấn bản và khóa sửa theo điều kiện trang. Chỉ Letterer được giao mới gọi dịch và gợi ý chỉ lưu khi được chấp nhận. Bản dịch dùng lớp riêng, có thể dựa trên bóng gốc hoặc thêm bóng riêng. Thay đổi bản gốc là cảnh báo, còn sửa lớp dịch đã duyệt phải duyệt lại. Editor duyệt từng trang, Producer nghiệm thu ấn bản và bàn giao, Publisher định giá VNĐ, đặt số trang đọc thử và phát hành theo ngôn ngữ. Reader và Catalog chỉ thấy ngôn ngữ đã phát hành.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
02/12: tiếp tục nhóm TRN từ TASK-10.3. Xác minh các phần đã tích hợp; làm lần lượt disposition tương thích event cũ, resource quota/ledger và cấu hình, sau đó mới nối provider/API/UI theo dependency.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## 2026-11-30: Kien đã chốt 9 quyết định (chi tiết ở TASK-10.1, đã Done)
- Quota: Azure/Libre trừ ký tự, Gemini trừ token; reset 00:00 ngày 01 giờ VN; giảm dưới usage → Exhausted; mở rộng Resource Governance + Usage Ledger.
- Chỉ Letterer chạy dịch tự động (thay D10 cho phần này).
- Nộp trang: mọi element có disposition Translated/KeepOriginal/NotApplicable.
- Stale + tràn chữ cứng chặn nộp và duyệt; cảnh báo khác không chặn.
- Editor duyệt từng trang, Producer duyệt + bàn giao Edition, Publisher đặt giá/tiền tệ/trang xem thử và phát hành.
- **Rolling page review thay luật BR-34 hiện tại** (trang qua Gate 2 là dịch được, không chờ chương gốc duyệt).

Xung đột 1, 2, 3, 6 trong mô tả đã giải quyết. Đã cập nhật TASK-10.3/10.5–10.10 và thêm TASK-10.12 (TRN-19 Publish gate) + TASK-10.13 (TRN-20 kiểm thử).

Bảng ánh xạ TRN → task: TRN-01..04→10.3 · TRN-05..08→10.4 · TRN-09→10.5 · TRN-10→10.6 · TRN-11/13→10.7 · TRN-12/18 + Producer TRN-14→10.8 · Editor TRN-14→10.9 · TRN-17→10.10 · TRN-15/16→10.11 · TRN-19→10.12 · TRN-20→10.13.

01/12 phân loại: CLAUDE làm 10.3/10.4/10.5/10.6/10.7/10.11/10.12 (BE, migration, luồng AI); GIAO AGY 10.8/10.9/10.10 (FE theo hợp đồng API, sau BE) và 10.13 (test theo danh sách case).

Điều phối với TASK-16. Ưu tiên IMP-0.3 / TASK-10.5 để khóa truy cập dịch tự động sai phạm vi; triển khai provider/quota theo DAG TRN hiện tại, sau đó nối UI và QA. Không đảo dependency TASK-10.3 → TASK-10.4 → TASK-10.5 vì mô hình ledger/config là đầu vào; guard IMP-0.3 có thể giao trước trong cùng TASK-10.5. Quyết định hiện hành ở TASK-10.1; BC-01 tại TASK-16.1, BC-07..09 tại TASK-16.2, BC-10/11 tại TASK-16.3.

02/12: bắt đầu từ TASK-10.3, hoàn thành phần disposition backend và tài liệu module; quota/ledger/config, provider, UI và QA vẫn theo các task con.

02/12: các đoạn ghi ngày 30/11 phản ánh kế hoạch cũ. Baseline hiện hành theo TASK-16.1/16.2/16.3 và quyết định mở quyền dịch theo Pencil đã duyệt + Lettering Original đã nộp. Azure tính ký tự, Gemini/OpenAI tính token và không còn LibreTranslate.

03/12 đồng bộ theo TASK-16.1 (BC-01): dòng mô tả "Stale + tràn chữ cứng chặn nộp và duyệt" đã cũ. Hiện hành: nguồn Original đổi chỉ cảnh báo, không chặn nộp/duyệt/bàn giao; chỉ bóng chờ dịch và tràn chữ cứng chặn nộp. ReopenChapter đánh dấu ấn bản cần soát trước bàn giao. Code đã theo: BE 8332557d, FE fd7eee02. Ghi ở Master Spec khối "Chốt bổ sung 2026-12-03".
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
14/14 task con trực tiếp và TASK-10.4.1 đều Done. Kiểm thử module và phạm vi liên quan đạt 225 backend trên fixture và PostgreSQL, 90 frontend module dịch và 11 frontend Reader/Series Reader. Xác minh API chỉ cho Letterer được giao dịch, không lưu trước khi chấp nhận, thu quota đúng meter, và luồng duyệt đến phát hành theo ngôn ngữ với provider giả lập. Các commit theo từng task trên nhánh làm việc.
<!-- SECTION:FINAL_SUMMARY:END -->
