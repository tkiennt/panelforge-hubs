---
id: TASK-72
title: '[Phân cảnh] Rà soát logic kịch bản và bố cục trang/khung, sửa lỗi rõ ràng'
status: Done
assignee: []
created_date: '2026-12-09T06:12:05Z'
updated_date: '2026-12-09T06:27:38Z'
labels:
  - script
  - artwork
  - review
  - audit
dependencies: []
documentation:
  - panelforge-hub/docs/spec/CHAPTER_AND_SCRIPT_SPECIFICATION.md
  - panelforge-hub/docs/note/plans/01_SCRIPT_PLAN.md
  - panelforge-hub/docs/note/plans/04_ARTWORK_PLAN.md
priority: high
type: bug
ordinal: 436000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên yêu cầu ngày 2026-12-09: kiểm tra logic của phân cảnh. Phạm vi gồm hai phần:
- kịch bản của Writer: Scene, ScriptLine, khoá kịch bản ở Gate 1;
- bố cục của Artist: trang, khung, gắn dòng vào khung, thứ tự đọc, nộp Pencil;
- vòng Editor duyệt hoặc yêu cầu sửa.

Bản rà soát tìm ra:
- một số lỗi để BE cho phép thao tác mà spec cấm, ví dụ sửa sau khi khoá, lấy dòng khỏi trang người khác, trùng thứ tự đọc;
- một số lỗi để FE nuốt lý do API trả về;
- một số điểm lệch spec cần Kiên quyết định nghiệp vụ.

Các lỗi rõ ràng được sửa kèm test. Các điểm cần quyết định được ghi vào ghi chú để Kiên chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Sau Gate 1, mọi vai trò (kể cả Producer) bị chặn khi tạo, sửa hay sắp xếp Scene
- [x] #2 Lần lưu kịch bản chạy cùng lúc với Gate 1 không ghi được dòng sau khi kịch bản đã Frozen; hai lần lưu đồng thời nhận 409, không phải 500
- [x] #3 Xoá khung thì các dòng kịch bản gắn vào khung đó trở lại trạng thái chưa gắn
- [x] #4 Không lấy được dòng khỏi trang mà người gọi không có quyền bố cục; Ink/Color không đổi được việc gắn dòng hay Scene
- [x] #5 Nộp Pencil bị chặn khi hai khung trên cùng trang trùng thứ tự đọc
- [x] #6 Màn duyệt của Editor gửi đúng lần nộp đang xem và hiện lý do chặn từ API
- [x] #7 Có test cho từng lỗi đã sửa; test module script, artwork, review không thêm lỗi mới
- [x] #8 Các điểm cần quyết định nghiệp vụ được ghi lại và gửi Kiên
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Đã sửa (sandbox scene-check, BE 0740acc3 + 6d316aa4, FE chờ commit)
- SceneAssignmentGate: Producer bỏ qua khoá kịch bản → sau Gate 1 vẫn tạo/sửa/sắp xếp Scene. Đã kiểm khoá trước vai trò.
- ChapterScriptSaver: không khoá dòng chương → lưu kịch bản đua với Gate 1 ghi được sau Frozen; hai lần lưu cùng expectedRevisionId → 500 do unique index phiên bản. Đã LockChapterAsync.
- DeletePanel: xoá mềm nên FK SetNull không chạy, dòng vẫn trỏ khung chết, cổng Pencil (ART-03) coi là đã gắn. Đã nhả dòng.
- AssignPanelScriptLines: kéo được dòng khỏi trang người khác / đã duyệt. Đã kiểm quyền bố cục trang nguồn.
- Gắn dòng / Scene / auto-assign không dùng layout scope → Ink/Color đổi được storyboard. Đã thêm layout: true.
- Cổng Pencil chỉ kiểm ReadingOrder <= 0 (không bao giờ xảy ra), bỏ lọt thứ tự đọc trùng. Đã chặn trùng.
- FE ChapterReviewView duyệt ô không gửi submissionId (bỏ qua kiểm BR-27 bản nộp cũ). FE ChapterReaderView duyệt trang nuốt lỗi và luôn báo thành công.

## Cần Kiên quyết định
1. Thuật toán thứ tự đọc (ART-01): 3 nơi (FrameTemplate, OpenCvPanelSplitter, PanelSplitter Python) đều lệch spec §1.3 (phân hàng theo tâm, Vertical). Chốt một hàm dùng chung?
2. Artist sửa khung trước Gate 1: CreatePanel chặn nhưng Update/Delete/gắn dòng thì không. Chặn hết trước Gate 1?
3. Writer/Producer gắn dòng vào khung trên trang đang chờ duyệt (WorkScopeGuard chỉ chặn trang đã duyệt với vai ngoài Artist/Letterer). Có chặn Writer sau Gate 1 không?
4. Artist bất kỳ đổi thứ tự / xoá trang không giữ (ReorderPage, DeletePage không có WorkScopeGuard; đổi số trang làm lệch kế hoạch chia việc theo số trang). Giới hạn cho Producer sau Gate 1?
5. Phạm vi cổng phủ thoại Pencil: D2 gom mọi dòng vào 1 Scene ẩn nên thực chất xét cả chương; Artist trang 1 bị chặn bởi dòng trang khác. Đổi sang xét theo trang (dòng có PanelId thuộc trang)?
6. FE ArtistDesk chặn nộp theo số khung khớp kịch bản và đòi ảnh từng khung, BE không có luật này. Giữ luật FE hay bỏ?
7. Rework Pencil chỉ sửa thứ tự đọc/gắn dòng vẫn bắt tải ảnh mới. Nới ra?
8. RollbackToPencil cho Artist tự mở lại Pencil đã được Editor duyệt. Đúng ý không?
9. Endpoint cũ scenes/* và script-lines/* vẫn còn ở BE và FE vẫn gọi (D13 nói đã gỡ). Gỡ hẳn?

## Chưa sửa do đụng file phiên khác đang sửa
ScriptEditorView.tsx đang có thay đổi chưa commit ở repo chính. Các lỗi FE ở đó để lại: 409 khi lưu/nộp luôn hiện chung 'xung đột phiên bản' (che lý do Frozen); lỗi tải phiên bản làm mọi lần lưu 409; autosave nuốt lỗi 403/400/500; chữ gõ trong lúc lưu bị đánh dấu đã lưu.

## Test có sẵn đang hỏng trên trungkien (không do task này)
BE: 4 test OTP/đăng nhập sau commit 761668c1, 2 test Integration cần Postgres. FE: ChapterReviewView 'reopens the approved lettering cell…' và 'mở trực tiếp tab Nhất quán…'.

## Đã gộp local (chưa push)
- BE trungkien 1ad293a4 (merge 0740acc3, 6d316aa4). FE trungkien 523c2d3c (merge c1a71fcc).
- Sau khi đồng bộ trungkien mới: dotnet build xanh; 204/204 test các lớp đã sửa + ScriptLines/Pages; FE typecheck sạch. Module script+artwork+review: 1330 pass, 6 lỗi có sẵn.
- FE còn PageReviewChangeRequests.test '6. Kiểm tra nhất quán…' hỏng sẵn; i18n:check thiếu key production.cast.syncedDrawerChanges (ScriptRightBiblePanel.tsx, không phải task này).
- Worktree scene-check đã gỡ, nhánh feature đã xoá.
- 9 câu hỏi nghiệp vụ ở trên chờ Kiên chốt; lỗi ScriptEditorView tách việc riêng sau khi phiên khác commit.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Sửa 7 lỗi logic phân cảnh (BE: khoá Scene sau Gate 1 cho cả Producer, khoá chương khi lưu kịch bản, nhả dòng khi xoá khung, kiểm quyền bố cục khi gắn dòng/Scene, chặn trùng thứ tự đọc khi nộp Pencil; FE: duyệt gửi submissionId và hiện lý do chặn). Có test cho từng lỗi. Gộp local BE 1ad293a4, FE 523c2d3c, chưa push. 9 điểm nghiệp vụ chờ Kiên quyết định.
<!-- SECTION:FINAL_SUMMARY:END -->
