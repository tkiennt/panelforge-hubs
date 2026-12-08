---
id: TASK-8.1
title: '[Producer] prod-01. Điều hướng Producer: route, sidebar 2 cấp, breadcrumb'
status: Done
assignee: []
created_date: '2026-11-29T10:25:22Z'
updated_date: '2026-12-05T08:53:03Z'
labels:
  - producer
dependencies: []
references:
  - .agy-briefs/prod-01-nav.md
parent_task_id: TASK-8
ordinal: 277000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
806c2818: routes/sidebar/breadcrumb OK về chức năng. Nghiệm thu FAIL: 86 lỗi eslint (prettier + rules-of-hooks trong test), sidebar dùng useEffect + nuốt lỗi, hex màu series, isProducer tự tính ở sidebar bằng activeRoles. Đã merge Phase 0a (a52aa81d) vào nhánh. Chạy prod-01b để sửa.

76608bba (prod-01b): useQuery cho danh sách series, seriesTokens (class Tailwind, không hex), isProducer truyền từ AppShell, eslint 0 lỗi. Còn AppShellNavbarActions.test.tsx thiếu QueryClientProvider → sửa trong bước 0 của prod-02. App.test.tsx, TaskGridBoard.test.tsx lỗi sẵn trên trungkien.
<!-- SECTION:NOTES:END -->
