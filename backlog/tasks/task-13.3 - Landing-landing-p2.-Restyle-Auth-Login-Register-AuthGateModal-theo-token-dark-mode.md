---
id: TASK-13.3
title: >-
  [Landing] landing-p2. Restyle Auth (Login/Register/AuthGateModal) theo token,
  dark mode
status: Done
assignee: []
created_date: '2026-11-30T17:57:02Z'
updated_date: '2026-12-05T08:56:16Z'
labels:
  - fe
  - auth
  - hallmark
dependencies:
  - TASK-13.1
parent_task_id: TASK-13
priority: medium
type: enhancement
ordinal: 239000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan §4 P2. 14 transition-all, ~60 màu literal, nhãn chữ hoa (RegisterPage:496,638; LoginPage:823), svg thiếu aria (RegisterPage:650), text-[13px]. Giữ luồng Email/Google/2FA/OTP.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 sloplint gate 10a/33/48/67 = 0 trên LoginPage, RegisterPage, AuthLayout, AuthGateModal
- [ ] #2 Không vỡ màu khi data-theme="dark"
- [ ] #3 AuthPages.test.tsx và AuthLayout.test.tsx xanh
<!-- AC:END -->
