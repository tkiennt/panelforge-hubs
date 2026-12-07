---
id: TASK-56.2
title: >-
  [Bản dịch] MLE-02. [BE] Producer mở nhiều ấn bản dịch của một chương trong một
  lần
status: Done
assignee: []
created_date: '2026-12-07T06:21:58Z'
updated_date: '2026-12-07T08:06:16Z'
labels:
  - translation
  - backend
  - producer
dependencies:
  - TASK-56.1
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 391000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer hiện mở ấn bản dịch từng ngôn ngữ một, mỗi lần chọn một người dịch. Khi Series phát hành cả en và ja, Producer cần chọn nhiều ngôn ngữ trong một lần, mỗi ngôn ngữ kèm người dịch và hạn. Theo Master Spec Q49 (b), giao cùng một người cho nhiều ngôn ngữ hay mỗi ngôn ngữ một người là tuỳ Producer. Cần danh mục ngôn ngữ của MLE-01.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Một lệnh mở được nhiều ấn bản dịch của cùng một chương, mỗi ngôn ngữ có người dịch và hạn riêng
- [x] #2 Cùng một người được giao cho nhiều ngôn ngữ trong một lệnh, và mỗi ngôn ngữ vẫn là một việc riêng của người đó
- [x] #3 Tất cả hoặc không: một ngôn ngữ không hợp lệ (không thuộc ngôn ngữ phát hành, đã mở, người dịch sai vai, hạn ở quá khứ) thì không ấn bản nào được mở, lỗi nêu rõ ngôn ngữ nào
- [x] #4 Chỉ Producer của Series thực hiện được (403 cho vai khác); vi không mở được như ấn bản dịch
- [x] #5 Mỗi người dịch nhận thông báo giao việc theo từng ngôn ngữ; ô việc dịch trên lưới hiện theo từng ngôn ngữ
- [x] #6 Endpoint mở từng ngôn ngữ hiện có vẫn chạy như cũ
- [x] #7 Unit test cho mở en và ja cùng lúc (khác người và cùng người), một ngôn ngữ lỗi làm hỏng cả lệnh, và phân quyền; Hợp đồng API ghi vào task
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Hợp đồng API (2026-12-07, BE commit 2eb1f58e trên feature/tsk-56-backend)

**POST /api/chapters/{chapterId}/editions/open** (Producer của Series)
```json
{"editions":[
  {"languageCode":"en","assigneeUserId":"<guid>","dueDate":"2026-12-20T00:00:00Z"},
  {"languageCode":"ja","assigneeUserId":"<guid cùng hoặc khác>","dueDate":null}
]}
```
200 → `ChapterEditionDto[]` theo thứ tự gửi (mỗi phần tử `isOpened:true`, `status:"Draft"`, `assigneeUserId`, `assigneeName`, `dueDate`).

Tất cả hoặc không. Lỗi trả:
```json
{"error":"[ja] Người làm bản dịch phải là Letterer của Series.","code":"VALIDATION_FAILED",
 "errors":[{"languageCode":"ja","code":"VALIDATION_FAILED","error":"Người làm bản dịch phải là Letterer của Series."}]}
```
- 400 (có ít nhất một lỗi VALIDATION_FAILED): danh sách rỗng, mã sai/`vi`/ngoài `releaseLanguages`, trùng ngôn ngữ, người dịch sai vai, hạn ở quá khứ.
- 409 (mọi lỗi là CONFLICT): ngôn ngữ đã mở hoặc không còn Draft, xung đột phiên bản trang khi rẽ nhánh.
- 403 không phải Producer; 404 chương không tồn tại (không có `errors`).

Mỗi ngôn ngữ một thông báo `AssignmentAssigned` ("Được giao dịch ấn bản JA"), kể cả khi cùng người. `GET /api/me/edition-tasks` và danh sách ấn bản vẫn theo từng ngôn ngữ.

Endpoint cũ **POST /api/chapters/{chapterId}/editions/{lang}/open** giữ nguyên hợp đồng; dùng chung bước kiểm tra và mở với lệnh mới.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
The Producer opens several translation editions of a chapter in one request (Q49b).

Changes (BE 2eb1f58e, d7cb43be):
- `OpenEditionsCommand` + `POST /api/chapters/{chapterId}/editions/open` take `{ editions: [{ languageCode, assigneeUserId, dueDate }] }`.
- All or nothing: every language is validated first (release language, not vi, not opened, Draft, assignee role, future due date, no duplicates). Errors come back per language in `errors[]` (400 if any validation error, else 409).
- `EditionOpening` holds the shared validate/open steps, so the single-language endpoint keeps its contract.
- Each language gets its own edition and `AssignmentAssigned` notification, also when one person takes both.

Tests: `OpenEditionsCommandTests` 14 passed (en+ja with different and same translators, a task per language in `GetMyEditionTasks`, invalid/foreign/past-due/wrong-role/already-opened/duplicate/empty, non-Producers 403, old endpoint).
<!-- SECTION:FINAL_SUMMARY:END -->
