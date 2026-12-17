---
id: TASK-94
title: '[V3] P1-COL. Hợp tác Writer–Studio và phiên bản kịch bản'
status: Done
assignee: []
created_date: '2026-12-17T07:22:06Z'
updated_date: '2026-12-17T08:46:11Z'
labels:
  - v3
  - col
milestone: m-0
dependencies: []
priority: high
type: feature
ordinal: 582000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec V3 §15 (COL-Q1, COL-Q2). Plan 34 §6 P1-COL: COL-01..05, VER-1..4, E2E-COL. Kiên duyệt phạm vi 2026-12-17. Không làm kết thúc hợp tác, đề xuất gộp, nhập lại chương (§15.4).

Quyết định thiết kế:
- Workspace Kind=Personal: chủ workspace có vai Writer. Chủ workspace cá nhân được tạo Series. Không làm Producer vì Producer mở được Gate 1.
- Chấp nhận hợp tác: pipeline của Series mới lấy từ template hệ thống (SystemFlowPolicy.PipelineTemplateCode), giống CreateSeries.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Các việc con COL-01..05, VER-1..4 và E2E-COL đều Done
- [x] #2 Luồng E2E: Viết riêng, Đề nghị, Chấp nhận, Góp ý, Writer sửa thành v2, Khôi phục v1 thành v3, Gửi duyệt, Gate 1 chạy qua
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Gửi duyệt ở luồng 2: v3 (khôi phục từ v1) có nội dung trùng v1 đã gửi, nên nút Gửi duyệt lại bị khoá ('Chưa có thay đổi mới sau lần gửi trước'). Gate 1 chạy trên v1 là bản đã gửi. Đây là hành vi đúng, không phải lỗi.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
P1-COL xong; đã merge vào trungkien, chưa push.
- BE: 9cfdf8be (VER), 84c6e93c (COL-01, COL-03), 3435d2bd (COL-04, COL-16).
- FE: c9e4d632 (VER), 142264e3 (COL-02, COL-05), 05a5266c (E2E-COL kèm sửa cache).

Có 3 migration mới: AddScriptVersionSource, AddPersonalWorkspaceAndSeriesCollaboration, AddCoProducedSeriesImport. Đã áp vào DB dev cục bộ.

Cả hai luồng chạy được end to end trong trình duyệt (17/17). Rollback của import đã kiểm trên Postgres thật.

Lỗi test có sẵn từ trước (không do đợt này):
- BE: CreateSeries_WithoutTemplate…, OnlyPlatformLedger…, 2 test LanguageEditionsAndInsights.
- FE: 8 test trong AppShell và StudioOverviewView.

Còn lại cho sau:
- E2E cho Gửi sang Studio và nhãn Nguyên tác trên catalog.
- originAuthorName trên các bảng xếp hạng.
- Số góp ý theo bản trên màn của người duyệt.
- Không sao chép PanelBibleVariant và lựa chọn cast khi nhập.
<!-- SECTION:FINAL_SUMMARY:END -->
