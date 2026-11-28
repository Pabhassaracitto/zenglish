# Lộ trình: hoàn thiện beta & mở rộng đa ngôn ngữ (si · ja · zh · my · th)

> Viết trên trạng thái `main` = `f85fda8` (README cập nhật 11/2026: PR #1–12 đã
> merge, release v1.1.2, web GitHub Pages, audio 11 file theo hội thoại, CI 4
> workflow). Đối chiếu: `docs/KANBAN.md` (cập nhật 22/10/2026), `docs/README`,
> `docs/IMPLEMENTATION_PLAN.md`, và Linear workspace `in4up` (team PSRC).

## 1. Việc còn mở TRƯỚC khi nghĩ đến mở rộng (theo Kanban)

| Thẻ | Ưu tiên | Nội dung | Ghi chú |
|-----|---------|----------|---------|
| **ZEN-020** | **P0** | Khôi phục phần nguồn tiến độ ZEN-008 bị PR #7 hoàn tác nhầm (`resolveNextEntry`, `ProgressStore`, providers + tests) | Nợ kỹ thuật thật trên main; phần cờ duyệt ZEN-009 đã khôi phục, phần tiến độ **chưa** |
| ZEN-002 | P0 | Commit `pubspec.lock` khớp Flutter 3.44.0 (lệch do thêm `flutter_tts`, `path_provider`) | Cần máy có SDK thật |
| ZEN-019 | P1 | Đối chiếu **tên/dung lượng thật** 11 file trên dataset HF với `AudioCatalog`; nghiệm thu thiết bị luồng stream → tải → phát local | Sandbox không với tới HF — việc của chủ dự án/agent có mạng |
| ZEN-021 | P1 | Nghiệm thu thiết bị 3 điểm audit: audio CH04 nghe được; hội thoại 2/2 phát đúng đoạn; thư viện không hiện mã bài trong gợi ý tiên quyết | Gate PR #12 đã xanh |
| ZEN-011 | P1 | Nghiệm thu APK trên thiết bị: máy bay, Việt–Anh, lưu tiến độ, CH04, màn hình nhỏ, cỡ chữ lớn | |
| ZEN-010 | P1 | **QC phát âm Pāḷi của 11 file TTS** (audit ghi "chưa nghiệm thu") + kiểm tra ToS phân phối lại audio | Dùng glossary trong `docs/TTS_PRODUCTION_PROMPT.md`; file nào hỏng → regenerate theo JOB SHEET tương ứng |
| ZEN-012 | P2 | Ẩn/thay AI placeholder; **kiểm định locale ngoài Việt–Anh**; accessibility | Kanban ghi rõ guardrail: *"Không mở rộng phạm vi ngôn ngữ trước khi luồng chính ổn định"* |

Song song: **nội dung mới** — hiện chỉ có 8 bài (A1 CH01–05, A2 CH06–07, B1
CH12); trống CH08–11. Bài mới nên viết theo chuẩn "English-first" (mục 3.4) để
không phải hồi tố khi mở rộng.

## 2. Câu hỏi mở rộng ngôn ngữ: hiện trạng nền móng

**Tin tốt — nền móng đã có ~70%:**

1. **UI đã đa ngôn ngữ:** 26 file `lib/l10n/app_*.arb` — trong đó có đúng các
   ngôn ngữ được hỏi: `si` (Sinhala), `ja`, `zh` + `zh_TW`, `my` (Miến), `th`,
   cùng `ko, km, lo, hi, bn, ta, te, mr, id, ar, de, es, fr, it, pt, ru, bo, mn`.
   Đã có màn chọn ngôn ngữ, `supportedLocales`, fallback `vi`, pipeline
   `flutter gen-l10n` + `scripts/generate_l10n.py`.
2. **Audio không phụ thuộc locale:** toàn bộ 11 file là tiếng Anh → người học
   Sri Lanka/Nhật/Trung/Miến/Thái dùng **chung một bộ audio**, chi phí sản xuất
   audio tăng thêm = 0. Đây là lợi thế cấu trúc rất lớn.
3. **Hệ sinh thái Linear của chủ dự án đã chạy pipeline tương tự:**
   - In4Up (PSRC-277 — HIG Design Contract): chuỗi UI mới bắt buộc khai đủ
     **8 locale ưu tiên `en, hi, zh, zh_TW, si, my, th, ja`**
     (`tool/priority_native_pack.json` + generate/check script).
   - VDP (PSRC-44…): dịch nội dung theo agent từng locale, `l10n_work/glossary.csv`,
     đo phủ bằng `check_content_locale.py` (ví dụ zh_TW 1120/4312 ô = 26%),
     fallback runtime `zh_TW → zh → en`.
   - PaliNeti: dự án dịch nội dung học tập **Sinhala → Hindi → Chinese**.
   → Có thể kế thừa ngay: glossary thuật ngữ Phật giáo, mô hình agent dịch theo
   locale, cổng đo phủ, thứ tự fallback.

**Khoảng trống thật (chặn trải nghiệm của người học không nói tiếng Việt):**

1. **Nội dung bài học cứng tiếng Việt ở tầng scaffolding.** Validator
   (`scripts/validate_content.py`) *bắt buộc* `title_vi`, `authenticity_reminder`;
   vocabulary bắt buộc nghĩa `vi`; `lesson_flow.*.title/description`,
   `example_context`, `monastery_note` đều là tiếng Việt. Người dùng si/ja/zh/my/th
   sẽ thấy vỏ app bằng tiếng mình nhưng **mô tả bài, nghĩa từ vựng, ghi chú thiền
   viện bằng tiếng Việt** → gãy trải nghiệm. Đây là hạng mục lớn nhất.
2. **Chất lượng 26 bản dịch ARB chưa kiểm định** (chính là ZEN-012): nhiều khả
   năng là dịch máy, chưa có native review, chưa test render/font trên thiết bị.
3. **Font & shaping:** `my` (chữ Miến) khó nhất — phải bundle Noto Sans Myanmar,
   coi chừng font Zawgyi legacy; `si` cần Noto Sans Sinhala; CJK font nặng
   (vài MB) → cần subset; chuỗi si/my/th/CJK thường **dài hơn** vi/en → test
   truncation màn hình nhỏ (hiện app dùng `google_fonts` — tải runtime, trái
   offline-first, cần bundle).
4. **flutter_tts fallback:** engine thiết bị đọc tiếng Anh cho người dùng locale
   khác — chấp nhận được; không cần TTS theo locale cho nội dung học (audio HF
   đã là giọng chuẩn).

**Phù hợp thị trường:** `th/my/si` là các nước Theravāda — thiền sinh của họ đi
retreat ở chính bối cảnh app mô phỏng (Pa-Auk, Myanmar), và họ **đã biết thuật
ngữ Pāli** (dāna, kuti, Bhante…) → scaffolding cho các locale này thậm chí nhẹ
hơn bản vi. `zh/ja` là nhóm khách retreat quốc tế lớn. Thứ tự ưu tiên đề xuất:
**th → my → si → zh/zh_TW → ja** (khớp bộ 8 locale của In4Up, thêm `hi` nếu muốn
đồng bộ tuyệt đối).

## 3. Lộ trình đề xuất (4 giai đoạn)

### Giai đoạn 0 — Ổn định lõi (điều kiện tiên quyết, ~1–2 tuần)
Xong mục 1: ZEN-020 (P0), lockfile, đối chiếu dataset HF + nghiệm thu thiết bị
(ZEN-019/021/011), QC Pāli 11 file audio (ZEN-010, dùng `TTS_PRODUCTION_PROMPT.md`).
Đúng guardrail ZEN-012: không mở rộng trước khi luồng chính ổn định.

### Giai đoạn 1 — Tiếng Anh làm locale cầu (~1 tuần agent)
- Kiểm định UI 100% usable ở `en` (rà `app_en.arb` + mọi màn hình ở locale en).
- **Schema nội dung đa ngôn ngữ, tương thích ngược:** thêm khối
  `localizations` (hoặc các file `<lesson_id>.<locale>.json` overlay) cho
  `title/description/phase title/vocab gloss/example_context/notes`; chuỗi
  fallback `locale → en → vi`. Validator đổi từ "bắt buộc `*_vi`" thành
  "bắt buộc có `en` HOẶC `vi`"; thêm test fallback.
- Điền scaffolding `en` cho 8 bài (dịch từ bản vi + rà lại bằng mắt người duyệt).
→ Kết quả: **cả 5 nhóm người dùng dùng được app ngay bằng tiếng Anh** (họ đang
học tiếng Anh — UI en là tự nhiên), chi phí tối thiểu, không chờ dịch đủ 5 locale.

### Giai đoạn 2 — Kiểm định 5 locale theo thứ tự (mỗi locale 1–3 ngày + native review)
Theo `th → my → si → zh/zh_TW → ja`:
- Native-review ARB (tái dùng mô hình agent-dịch + glossary của VDP/In4Up; đo phủ
  kiểu `check_content_locale.py`, **ngưỡng ≥95% mới bật locale** trong màn chọn
  ngôn ngữ — locale chưa đạt thì ẩn, tránh trải nghiệm nửa vời).
- Bundle font: Noto Sans Thai/Myanmar/Sinhala + CJK subset; test shaping
  (đặc biệt Myanmar Unicode, không Zawgyi), test màn hình nhỏ + cỡ chữ lớn.
- Accessibility (ZEN-012) chạy song song từng locale.

### Giai đoạn 3 — Dịch scaffolding bài học theo locale (cuốn chiếu)
- Dịch `localizations.<locale>` cho 8 bài: title/description/nghĩa từ vựng/
  example_context/notes — máy + native review theo batch (mỗi batch = 1 chương),
  glossary Phật giáo dùng chung với VDP/PaliNeti.
- **Không dịch:** văn bản bài học tiếng Anh (chính là đối tượng học), audio
  (locale-independent), thuật ngữ Pāli (giữ nguyên; với `si/my/th` có thể bỏ
  gloss Pāli vì người học đã biết — thay bằng ghi chú riêng locale).
- Bài MỚI (CH08–11…): viết **English-first** — nguồn `en` là gốc, `vi` là bản
  dịch đầu tiên, các locale khác dịch từ `en`; validator ép có `en`.

### Song song / về sau
- ZEN-014 (backend AI, cloud sync, store signing) vẫn Backlog — không chặn beta.
- Phát hành: sau Giai đoạn 1 có thể publish bản "international beta" (UI en) cho
  thiền sinh nước ngoài tại chính thiền viện; Giai đoạn 2–3 nâng dần.

## 4. Thẻ Kanban đề xuất (đánh số tiếp ZEN-021)

| Thẻ mới | Ưu tiên | Tiêu đề | Thuộc giai đoạn |
|---------|---------|---------|-----------------|
| ZEN-022 | P1 | Schema `localizations` cho lesson JSON + fallback `locale→en→vi`; validator bỏ bắt buộc `title_vi`, ép `en` | GĐ 1 |
| ZEN-023 | P1 | Scaffolding `en` cho 8 bài + kiểm định UI ở locale `en` end-to-end | GĐ 1 |
| ZEN-024 | P2 | Bundle font th/my/si/CJK (subset) + test shaping/truncation; bỏ phụ thuộc `google_fonts` runtime cho các locale này | GĐ 2 |
| ZEN-025 | P2 | Native-review ARB theo locale (th→my→si→zh/zh_TW→ja), cổng phủ ≥95% mới bật trong language picker | GĐ 2 |
| ZEN-026 | P3 | Dịch scaffolding 8 bài cho từng locale (batch theo chương, glossary chung hệ sinh thái) | GĐ 3 |
| ZEN-027 | P3 | Bài mới CH08–11 viết English-first (kèm audio theo `TTS_PRODUCTION_PROMPT.md`) | song song |

**Linear:** workspace `in4up` chưa có project ZenGlish (plan đang sống trong
`docs/KANBAN.md`). Nếu muốn đồng bộ như VDP/I4U: tạo project "ZenGlish" trên
Linear và mirror các thẻ ZEN-xxx (chủ dự án quyết — Kanban trong repo vẫn là
nguồn sự thật theo ZEN-013).

## 5. Rủi ro chính

1. **Scope creep** — 26 locale × nội dung là rất lớn; kỷ luật: chỉ bật locale đã
   qua cổng phủ, chỉ dịch 5 locale ưu tiên trước.
2. **Dịch máy không review** cho thuật ngữ thiền viện → sai ngữ nghĩa tôn giáo
   (rủi ro uy tín cao hơn app thường); mọi batch phải qua người duyệt như quy
   trình ZEN-009.
3. **Myanmar script/Zawgyi** trên Android đời thấp — test thiết bị thật sớm ở GĐ 2.
4. **Kích thước app** khi bundle CJK font — subset theo bảng ký tự dùng thật.
5. Quên guardrail ZEN-012: GĐ 0 chưa xong thì chưa sang GĐ 1.
