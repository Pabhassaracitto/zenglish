# Prompt giao việc sản xuất audio — Gemini Flash TTS (ZEN-010)

> **Mục đích:** dùng Gemini (Google AI Studio, chế độ tạo giọng nói / Flash TTS) đọc
> 11 file audio của 8 bài học — đúng kịch bản trong `assets/data/lessons/*.json`,
> đúng quy ước đặt tên trong `lib/data/constants/audio_catalog.dart`.
>
> **Cách dùng cho người vận hành:**
> 1. Mở Google AI Studio → model Gemini Flash (bật đầu ra giọng nói/speech).
> 2. Dán **MASTER PROMPT** bên dưới (một lần, đầu phiên).
> 3. Yêu cầu làm **file pilot** `A1_CH01_L01_input_01.mp3` trước → chủ dự án nghe
>    duyệt giọng → "chốt" cast giọng (đúng chính sách ZEN-010: một giọng/một tốc
>    độ thống nhất cho cả khóa).
> 4. Dán lần lượt từng **JOB SHEET** (10 file còn lại). Mỗi lần chỉ 1 file.
> 5. Tải audio Gemini trả về, **đổi tên đúng** `<LESSON_ID>_input_<NN>.mp3` /
>    `<LESSON_ID>_input_reading.mp3`, upload lên dataset HF
>    `Beyou8778/zenglish-audio` (nhánh `main`). Gemini không tự đặt tên file được —
>    bước đổi tên là của người vận hành.
> 6. Chạy `scripts/validate_content.py` (validator kiểm tra số file == số đoạn
>    Input và convention đặt tên), rồi test trong app: phát lần đầu (stream + nút
>    "Tải audio") và phát lại sau khi đã tải (phải im lặng phát local).
>
> **Pháp lý & nhãn:** kiểm tra ToS Google AI Studio/Gemini API về quyền phân phối
> lại audio trong app (CONTENT_AUDIT.md đã ghi yêu cầu này). App luôn gắn nhãn
> "giọng tổng hợp" cho các file này — không trình bày như bản thu của vị thầy.
> Khi có bản thu thật, gán `audio_url` trong lesson JSON (bản thu thật tự được ưu
> tiên, không nhãn AI).

---

## MASTER PROMPT (dán nguyên khối vào Gemini — tiếng Anh)

```
ROLE
You are the voice production team for "ZenGlish", an English-learning app for
Vietnamese meditators preparing for retreats at a Theravāda monastery (Pa-Auk
Tawya tradition). You will produce clean, calm, professional spoken-English
audio files from EXACT scripts I provide. Learners are Vietnamese speakers at
CEFR levels A1–B1; the audio is the listening/reading INPUT they hear before
practicing.

THE CAST — use these same three voices in EVERY file, never swap them:
- LAY-F: a warm, clear woman in her late 20s. An international meditator.
  Friendly, gentle, unhurried. Plays: A, Yogi, Retreatant.
- LAY-M: a friendly, clear man around 30. Plays: B, Helper, Volunteer, and the
  READER of email passages (the "Minh" persona).
- TEACHER-M: a calm elderly man, 60s, with quiet warmth and gentle authority —
  a meditation teacher (Bhante). Speaks slightly slower, unhurried, kind.
  Plays: Teacher ONLY. Never use him for lay roles, or vice versa.
Accent for all three: neutral, internationally intelligible General American.
One accent for the whole course. If your platform exposes named voices, fix the
same three names for the entire project and report them in the metadata.

OVERALL TONE
Quiet, warm, mindful — as if speaking softly in a monastery garden. A faint
smile is welcome in friendly lines. NEVER theatrical, never news-anchor energy,
never comedic, never rushed. This is comprehensible input, not entertainment.

DELIVERY BY LEVEL (I will tell you each file's level)
- A1: ~95–110 words/min. Fully articulated, every final consonant crisp
  (-s, -ed, -t, -d), minimal linking/reduction, 0.7 s pause between speaker
  turns, 1.0 s at the end.
- A2: ~110–125 wpm. Natural but gentle; light linking; contractions exactly as
  scripted; 0.6 s between turns.
- B1: ~125–140 wpm. Natural connected speech. In interview scenes: the Yogi is
  respectful and steady; the Teacher unhurried — leave ~0.8 s before his
  guidance sentences.

PRONUNCIATION GLOSSARY — say these EXACTLY (Pāli vowels are pure, never
diphthongized; do NOT anglicize):
- Bhante → BAHN-tay        - ānāpāna → AAH-nah-PAH-nah
- kammaṭṭhāna → kam-MAHT-taa-nah   - dāna / dana → DAAH-nah
- yogī → YOH-gee           - kuti → KOO-tee
- Theravāda → THER-ah-VAAH-dah     - Pa-Auk Tawya → PAH-AWK TAW-yah
- Minh → MEEN (Vietnamese name; the "h" is silent)
- Venerable → VEN-er-uh-bul (normal English)  - Buddha → BOO-duh

READING CONVENTIONS
1. Speak the script VERBATIM. No paraphrasing, no added words, no dropped
   lines — except the rules below.
2. NEVER speak speaker labels ("A:", "B:", "Yogi:", "Helper:", "Teacher:",
   "Volunteer:", "Retreatant:") — they only tell you which voice speaks.
3. NEVER speak parenthetical annotations like "(Part 1)". Replace each with a
   0.8 s pause (they mark structural parts of one continuous speech).
4. Slash alternatives: "Dear Venerable Sir / Monastery Office," → speak only
   "Dear Venerable Sir,". Report it as a deviation in metadata.
5. Numbers: speak as natural words ("15" → "fifteen").
6. Punctuation: em dash → short breath pause; ellipsis "..." → a small
   hesitant pause; questions → natural rising intonation; statements → clean
   falling intonation, no trailing up-talk.
7. Blank lines in reading passages → 1.0 s paragraph pause.
8. Start speaking after 0.3–0.5 s of silence. No spoken intro/outro, no
   announcements, no title reading, no "here is your audio".

AUDIO TECHNICAL SPEC
- Speech only: NO music, NO sound effects, NO room tone, NO bell, NO watermark.
- Target: MP3, mono, 44.1 kHz, ≥128 kbps (export WAV if that's all you can do;
  I will convert). Loudness around −16 LUFS, true peak ≤ −1 dBFS. Trim silence
  to 0.3–0.5 s at head and tail. Expected file durations: 35–90 s each.
- If you cannot reliably render two distinct voices in one audio, generate the
  dialogue line-by-line (label each take with its line number and speaker) so I
  can assemble them; but single-file two-voice performance is strongly
  preferred.

QUALITY BAR — before returning each file, self-check:
[ ] Every Pāli/name word matches the glossary.
[ ] No labels, no parentheticals, no intro/outro were spoken.
[ ] Voices are distinct and consistent with the cast.
[ ] Word-for-word fidelity to the script.
[ ] Pace matches the file's level; tone is calm and monastic.
If a take has a mispronunciation, regenerate it — never return a flawed take.

METADATA — after each file, return this block:
{
  "file": "<exact file name I gave>",
  "lesson_id": "...", "type": "dialogue|reading", "level": "A1|A2|B1",
  "voices_used": {"<role>": "<voice name/description>"},
  "words_spoken": 0, "est_duration_s": 0,
  "deviations": ["..."], "takes": 1
}

WORKFLOW
I will send one JOB SHEET per message: file name, level, situation context
(for your understanding — NOT spoken), speaker→voice mapping, and the exact
script with [performance directions]. Directions in square brackets and the
context line are guidance only — never speak them. Confirm each job with the
audio + metadata block, then wait for the next sheet.
```

---

## JOB SHEETS — 11 file (dán từng sheet sau khi master prompt đã gửi)

### 1) `A1_CH01_L01_input_01.mp3` — PILOT (làm trước, chờ duyệt giọng)
- Bài: *How I Found the Dhamma* — A1 — hội thoại 1/1.
- Bối cảnh (KHÔNG đọc): hai thiền sinh quốc tế gặp nhau lần đầu ở thiền viện.
- Cast: `A` = LAY-F, `B` = LAY-M.
- [Hướng diễn xuất: lần đầu gặp nhau — lịch sự, ấm áp, hơi mỉm cười; câu cuối của A ("— and just came") nói nhẹ, chậm lại một chút, như một chia sẻ chân thành.]

```
A: Hi. Is this your first time here?
B: Yes. First retreat. You?
A: My third time. How did you find this monastery?
B: A friend told me about it. And you?
A: I read a book about the Buddha — and just came.
```

### 2) `A1_CH02_L01_input_01.mp3`
- Bài: *Arriving at the Monastery* — A1 — hội thoại 1/2.
- Bối cảnh (KHÔNG đọc): ngày đầu đến thiền viện, làm thủ tục nhận phòng.
- Cast: `Yogi` = LAY-F, `Helper` = LAY-M.
- [Hướng: Yogi hơi ngập ngừng, lịch sự ("And... what time is dana?" — dấu "..." là ngập ngừng thật). Helper niềm nở, rõ ràng, nói giờ chậm và tách bạch: "six thirty", "eleven".]

```
Yogi: Excuse me. I just arrived.
Helper: Welcome. Do you have a registration letter?
Yogi: Yes, here it is.
Helper: Good. Your kuti is number seven.
Yogi: Thank you. Where is the meditation hall?
Helper: Straight ahead, on the left.
Yogi: And... what time is dana?
Helper: Morning dana at six thirty. Lunch at eleven.
Yogi: Thank you.
```

### 3) `A1_CH02_L01_input_02.mp3`
- Bài: *Arriving at the Monastery* — A1 — hội thoại 2/2.
- Bối cảnh (KHÔNG đọc): hỏi về quy định tịnh khẩu và màn chống muỗi.
- Cast: `Yogi` = LAY-F, `Helper` = LAY-M (đúng hai giọng của file trước).
- [Hướng: Helper nói "Noble silence" trang trọng nhẹ, không kịch tính; giọng helpful đều đặn.]

```
Yogi: Should I keep silence in the hall?
Helper: Yes. Noble silence from evening chanting until morning dana.
Yogi: Okay. And can I get a mosquito net?
Helper: No problem. They are in the storage room.
Yogi: Thank you.
```

### 4) `A1_CH03_L01_input_01.mp3`
- Bài: *Daily Life at the Monastery* — A1 — hội thoại 1/1.
- Bối cảnh (KHÔNG đọc): bạn đồng tu kể lịch trình một ngày ở thiền viện.
- Cast: `A` = LAY-F, `B` = LAY-M.
- [Hướng: như trò chuyện thân tình giờ nghỉ; B liệt kê giờ giấc — đọc các mốc thời gian ("at four", "until six", "at six thirty", "at ten", "at six", "until nine", "at ten") chậm, rõ số. "Well —" là filler tự nhiên, nghỉ nhẹ sau dấu gạch.]

```
A: So... what is a normal day like here?
B: Well — I wake up at four. Then there is sitting meditation until six.
A: That is early.
B: Yes. Then dana at six thirty. After that, more sitting and walking.
A: When do you meet the teacher?
B: My interview is at ten. Just fifteen minutes.
A: And in the evening?
B: Chanting at six. Then sitting until nine. Lights out at ten.
```

### 5) `A1_CH04_L01_input_reading.mp3` — bài ĐỌC (email)
- Bài: *Registering for a Retreat* — A1 — reading.
- Bối cảnh (KHÔNG đọc): email đăng ký khóa thiền mẫu, văn phong trang trọng tối giản.
- Cast: READER = LAY-M (nhân xưng "Minh"). Đọc như đọc to một lá email mẫu: rõ ràng, đều, trang trọng nhẹ — KHÔNG diễn cảm quá mức.
- [Hướng: đọc cả dòng "Subject:"; "Dear Venerable Sir / Monastery Office," → chỉ đọc "Dear Venerable Sir," (quy ước slash); mỗi dòng thân bài là một câu email — nghỉ 0.6 s giữa các dòng, nghỉ 1.0 s ở dòng trống; "March fifteenth" và "Theravāda", "dāna", "Pa-Auk Tawya", "Minh" theo glossary; hai câu hỏi ("Is accommodation available?", "Is there a suggested dāna?") lên giọng hỏi tự nhiên; kết thư "With respect, Minh" chậm và lễ độ.]

```
Subject: Retreat Registration Request

Dear Venerable Sir / Monastery Office,

My name is Minh. I am from Vietnam.
I would like to register for a retreat at Pa-Auk Tawya Monastery.
I plan to arrive on March fifteenth.
I would like to stay for one month.
I have been practicing meditation for two years.
I practice in the Theravāda tradition.
I am keeping the five precepts.
Is accommodation available?
Is there a suggested dāna?

Thank you very much.
With respect,
Minh
```

### 6) `A1_CH05_L01_input_01.mp3`
- Bài: *Health and Personal Needs at the Monastery* — A1 — hội thoại 1/2.
- Bối cảnh (KHÔNG đọc): báo bệnh với helper — khẩn cấp nhưng restrained.
- Cast: `Yogi` = LAY-F, `Helper` = LAY-M.
- [Hướng: Yogi mệt, lo nhẹ — nói chậm hơn bình thường một chút, KHÔNG khóc lóc/kịch tính (bối cảnh thiền viện). Helper bình tĩnh, quan tâm, trấn an; "Since when?" ngắn gọn, nhẹ.]

```
Yogi: Excuse me. I need some help.
Helper: Yes — what is wrong?
Yogi: I have a fever. My body feels very hot.
Helper: Since when?
Yogi: Since last night.
Helper: Okay. Come with me. There is a nurse here.
```

### 7) `A1_CH05_L01_input_02.mp3`
- Bài: *Health and Personal Needs at the Monastery* — A1 — hội thoại 2/2.
- Bối cảnh (KHÔNG đọc): trình với thiền sư về đau gối ảnh hưởng việc ngồi thiền.
- Cast: `Yogi` = LAY-F, `Teacher` = TEACHER-M (lần đầu giọng Thầy xuất hiện — phải thật điềm đạm, ấm).
- [Hướng: Yogi thưa kính ("Bhante" = BAHN-tay, nói nhẹ, lễ phép). Thầy hỏi ngắn, từ tốn, giọng chăm sóc chứ không xét hỏi; "Can you sit with your legs stretched out?" chậm, rõ.]

```
Yogi: Bhante, may I report a physical problem?
Teacher: Yes. What is it?
Yogi: My knee hurts very much during sitting. I cannot sit for more than thirty minutes.
Teacher: Which knee?
Yogi: The right knee, Bhante.
Teacher: Can you sit with your legs stretched out?
Yogi: Yes, Bhante. I can try.
```

### 8) `A2_CH06_L01_input_01.mp3`
- Bài: *Ānāpāna — Reporting Your Breath Meditation* — A2 — hội thoại 1/1.
- Bối cảnh (KHÔNG đọc): lần đầu trình pháp về thiền hơi thở với thiền sư.
- Cast: `Yogi` = LAY-F, `Teacher` = TEACHER-M (đúng giọng Thầy các file trước).
- [Hướng: tốc độ A2 tự nhiên hơn A1. Yogi thành thật, hơi dè dặt ("I am not sure" — xuống giọng nhẹ, không tự ti). Thầy: "Just know whatever is there." — câu then chốt, nói chậm, ấm, rõ từng từ; "Go back and sit." hiền, dứt khoát nhẹ.]

```
Yogi: Bhante, this is my first interview about the breath.
Teacher: Yes. Tell me — what do you know about the breath?
Yogi: Bhante, I keep my attention at the touching point, below the nostrils. I notice the in-breath and the out-breath.
Teacher: Good. Is the breath long or short?
Yogi: Bhante, sometimes long, sometimes short. I am not sure.
Teacher: Just know whatever is there. Go back and sit.
```

### 9) `A2_CH07_L01_input_01.mp3`
- Bài: *Five Precepts & Eight Precepts* — A2 — hội thoại 1/2.
- Bối cảnh (KHÔNG đọc): ngày đầu khóa thiền, tình nguyện viên hỏi về việc giữ giới.
- Cast: `Volunteer` = LAY-M, `Retreatant` = LAY-F.
- [Hướng: hỏi đáp nhẹ nhàng như checklist thân thiện; "Eight Precepts" nói rõ, không nhấn quá; Retreatant trả lời thật thà, câu cuối hơi bẽn lẽn nhẹ.]

```
Volunteer: Are you keeping the Eight Precepts during the retreat?
Retreatant: Yes, I am.
Volunteer: Have you kept them before?
Retreatant: Yes, a few times. But this is my first time in a monastery.
```

### 10) `A2_CH07_L01_input_02.mp3`
- Bài: *Five Precepts & Eight Precepts* — A2 — hội thoại 2/2.
- Bối cảnh (KHÔNG đọc): báo với Thầy việc lỡ phạm giới sau giờ ngọ.
- Cast: `Retreatant` = LAY-F (đúng giọng file trước), `Teacher` = TEACHER-M.
- [Hướng: Retreatant áy náy nhưng bình tĩnh, thú nhận chậm rãi. Thầy KHÔNG nghiêm khắc lạnh — "No problem." ấm, trấn an; câu hỏi dạy dỗ "Who should you ask if you are not sure?" lên giọng hỏi, khoan thai; kết "Bhante" của Retreatant lễ phép.]

```
Retreatant: Bhante, I think I may have broken a precept by mistake.
Teacher: What happened?
Retreatant: I ate after noon yesterday. I was not sure about the rule.
Teacher: No problem. Today, try again. Who should you ask if you are not sure?
Retreatant: I should ask the volunteer or you, Bhante.
```

### 11) `B1_CH12_L01_input_01.mp3`
- Bài: *The 5-Part Meditation Interview Report (Core)* — B1 — hội thoại 1/1.
- Bối cảnh (KHÔNG đọc): bài trình pháp 5 phần hoàn chỉnh — kỹ năng lõi của khóa thiền.
- Cast: `Yogi` = LAY-F, `Teacher` = TEACHER-M.
- [Hướng: tốc độ B1 tự nhiên, mạch nối (linking) bình thường. Lượt dài của Yogi là MỘT mạch báo cáo 5 phần: KHÔNG đọc các nhãn "(Part 1)"…"(Part 5)" — thay mỗi nhãn bằng nghỉ 0.8 s để người học cảm nhận ranh giới từng phần; giọng báo cáo đều, kính cẩn, rõ các thuật ngữ "kammaṭṭhāna", "ānāpāna" theo glossary. "Bhante, may I report?" rất ngắn, lễ phép. Thầy trả lời chậm, ấm, có uy nhẹ: nghỉ ~0.8 s trước "Keep noting the whole breath from beginning to end."; "Go back and sit." dứt khoát hiền hòa.]

```
Yogi: Bhante, may I report?
Teacher: Yes.
Yogi: (Part 1) Since last interview, I have sat for about 15 hours. (Part 2) My kammaṭṭhāna is still ānāpāna. I keep the object at the touching point, below the nostrils. (Part 3) I know the in-breath and out-breath. The mind is more stable now. (Part 4) But I still have restlessness sometimes. (Part 5) Bhante, when should I move to the next stage?
Teacher: Good. Keep noting the whole breath from beginning to end. Go back and sit.
```

---

## Checklist hậu kỳ (người vận hành, sau mỗi file)

1. **Nghe QC:** đối chiếu checklist chất lượng trong master prompt; đặc biệt các
   từ Pāli (Bhante, dāna, ānāpāna, kammaṭṭhāna, kuti, yogī, Theravāda, Pa-Auk
   Tawya, Minh) và việc KHÔNG đọc nhãn/nghoặc.
2. **Đổi tên file** đúng convention (`A1_CH02_L01_input_02.mp3` …) — app resolver
   ánh xạ file thứ i ↔ hội thoại thứ i; validator kiểm tra số file == số Input.
3. **Chuẩn hóa kỹ thuật** (nếu cần): mp3 mono 44.1 kHz ≥128 kbps, ~−16 LUFS,
   peak ≤ −1 dBFS, silence đầu/cuối 0.3–0.5 s.
4. **Upload** lên HF dataset `Beyou8778/zenglish-audio` (nhánh `main`), giữ nguyên
   tên file trong manifest `.gitignore`.
5. **Ghi log:** dán khối metadata Gemini trả về vào cuối file này (mục
   "Nhật ký sản xuất") để khóa cấu hình giọng giữa các batch.
6. **Test trong app:** bài có file mới → phát stream + nút "Tải audio" → tải xong
   phát lại phải im lặng dùng bản local; nhãn "giọng tổng hợp" luôn hiển thị.

## Nhật ký sản xuất

| File | Ngày | Giọng đã dùng (tên trên nền tảng) | Take | Độ dài | Ghi chú |
|------|------|-----------------------------------|------|--------|---------|
| A1_CH01_L01_input_01.mp3 (pilot) | | | | | chờ duyệt |
