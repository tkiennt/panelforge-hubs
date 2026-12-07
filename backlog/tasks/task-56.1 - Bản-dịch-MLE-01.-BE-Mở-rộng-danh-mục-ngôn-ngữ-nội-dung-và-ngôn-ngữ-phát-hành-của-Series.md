---
id: TASK-56.1
title: >-
  [Bản dịch] MLE-01. [BE] Mở rộng danh mục ngôn ngữ nội dung và ngôn ngữ phát
  hành của Series
status: Done
assignee: []
created_date: '2026-12-07T06:21:57Z'
updated_date: '2026-12-07T07:37:04Z'
labels:
  - translation
  - backend
dependencies: []
parent_task_id: TASK-56
priority: high
type: feature
ordinal: 390000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Danh mục ngôn ngữ nội dung ở BE hiện chỉ có vi và en, nên Series không khai báo được tiếng Nhật và mọi API theo `lang` đều từ chối mã `ja`. Đây là nền cho các task MLE còn lại. Theo Master Spec Q48: ngôn ngữ nội dung là `vi`, `en`, `ja`; gốc luôn là `vi`; `en` và `ja` là ngôn ngữ dịch.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Danh mục ngôn ngữ nội dung là vi, en, ja; ngôn ngữ dịch là en, ja; mã ngoài danh mục bị từ chối với lỗi 400 rõ ràng
- [x] #2 Ngôn ngữ gốc của Series luôn là vi; không đặt được en hay ja làm ngôn ngữ gốc
- [x] #3 Producer lưu được Series có ngôn ngữ phát hành en, ja hoặc cả hai; bỏ một ngôn ngữ đã có ấn bản mở hoặc đã phát hành bị chặn (409)
- [x] #4 API ngôn ngữ hỗ trợ trả danh mục cho FE và Mobile, không để client tự ghi cứng
- [x] #5 Dịch máy nhận cặp vi→ja với các provider đang có; cặp provider không hỗ trợ trả lỗi nghiệp vụ, không trừ quota
- [x] #6 Dữ liệu Series và ấn bản vi/en hiện có không đổi; migration nếu có chỉ thêm
- [x] #7 Unit test cho kiểm tra mã ngôn ngữ, ngôn ngữ gốc cố định, lưu/bỏ ngôn ngữ phát hành và cặp vi→ja; Hợp đồng API ghi vào task trước khi FE/MO nối
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
## Hợp đồng API (2026-12-07, BE commit d5701897 trên feature/tsk-56-backend)

**GET /api/languages** (AllowAnonymous) — danh mục ngôn ngữ nội dung, FE/Mobile không ghi cứng.
```json
[
  {"code":"vi","nativeName":"Tiếng Việt","nameVi":"Tiếng Việt","nameEn":"Vietnamese","isOriginal":true},
  {"code":"en","nativeName":"English","nameVi":"Tiếng Anh","nameEn":"English","isOriginal":false},
  {"code":"ja","nativeName":"日本語","nameVi":"Tiếng Nhật","nameEn":"Japanese","isOriginal":false}
]
```

**PUT /api/series/{seriesId}/languages** (Producer) — body `{"originalLanguage":"vi"|null, "releaseLanguages":["en","ja"]}`. `originalLanguage` bỏ trống = `vi`; khác `vi` → 400. `vi` luôn được thêm đầu danh sách. Trả `SeriesDto` (`releaseLanguages: ["vi","en","ja"]`).
- 400 `{error, code:"VALIDATION_FAILED"}`: mã ngoài vi/en/ja, rỗng, gốc khác vi.
- 409 `{error, code:"CONFLICT"}`: bỏ ngôn ngữ đã có ấn bản được mở (`isOpened`) hoặc không còn Draft (đang làm/duyệt/phát hành). Ấn bản Draft chưa mở không chặn.
- 403: không phải Producer.

**Dịch máy:** cặp vi→ja chạy với Azure/Gemini/OpenAI như vi→en, quota tính như cũ (không đổi đơn vị, TASK-10.4 còn mở). Provider không dịch được cặp thì bị bỏ qua trước khi giữ quota; không provider nào được → 400 `code: TRANSLATION_LANGUAGE_PAIR_UNSUPPORTED`, không trừ quota.

**Khác:** `/api/translations/translate` (endpoint cũ) nhận vi/en/ja. Publisher chapter manage và series insights chỉ liệt kê ngôn ngữ Series phát hành (cộng ngôn ngữ đã có ấn bản làm dở).

Không có migration: cột ngôn ngữ là varchar, không có check constraint theo danh sách.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Content languages are now vi, en, ja (Q48). vi is the fixed original; en and ja are translation languages.

Changes (BE d5701897, 48f49dd0):
- `ContentLanguages` adds `ja`. `GET /api/languages` returns the catalog with names.
- `Series.SetLanguages` and `UpdateSeriesLanguagesCommand` reject any original other than vi (400). Unknown codes are rejected (400). Removing a language that has an opened or non-Draft edition is blocked (409, mapped in `SeriesController`).
- `TranslationOrchestrator` skips providers that cannot translate a pair before quota is reserved. If none can, it returns `TRANSLATION_LANGUAGE_PAIR_UNSUPPORTED` with no charge. The OpenAI unit is unchanged (TASK-10.4).
- Publisher chapter manage and series insights list only the series languages, so the ja editions hidden by `DropJapaneseReleaseLanguage` stay hidden until ja is chosen again.
- No migration: language columns are varchar/jsonb with no check constraint.

Tests: `SeriesContentLanguagesTests` + `TranslationOrchestratorTests` 38 passed; publisher/catalog suites 49 passed; `LanguageEditionsAndInsightsTests` and `PublisherRevenueByLanguageTests` updated for the extra ja row.

Risk: Postgres integration tests could not run here (DB login fails); covered by InMemory tests only.
<!-- SECTION:FINAL_SUMMARY:END -->
