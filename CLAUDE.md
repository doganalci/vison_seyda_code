# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

CSE 341 (Concepts of Programming Languages, Gebze Technical University) **TA workspace**. Not a software project — a pipeline for processing scanned exam papers (quizzes, midterms, projects) and feeding them to Claude for grading.

The workspace is organized year-by-year (`2026-spring/`, future: `2026-fall/`, `2027-spring/`, …). Tools live in a year-agnostic `tools/` folder; per-semester data lives in `<year>-<season>/`.

## Directory layout

```
CSE341/
├── tools/                       # year-agnostic Python scripts (run from anywhere via CLI)
│   ├── quiz_splitter.py         # split scanned quiz PDF → per-student PDFs (2 pages each)
│   ├── midterm_splitter.py      # split scanned midterm PDF → per-student PDFs (9 answer pages)
│   ├── quiz_pipeline.py         # split PDFs → Claude-ready JPEGs + manifest + grading prompt
│   └── make_ta_pdf.py           # generate Turkish TA guide PDFs via PyMuPDF DocumentWriter
├── templates/                   # blank folder structures used by /new-* commands
│   ├── quiz/                    # README.md + rubric.md skeleton
│   ├── midterm/
│   └── project/
├── .claude/
│   ├── settings.local.json      # broad allow-list (PowerShell/Bash/etc.)
│   └── commands/                # slash commands (workflow shortcuts)
├── 2026-spring/                 # one folder per semester
│   ├── quizzes/QuizN/           # source.pdf, source.docx, rubric.md, split/, ready/, results.xlsx
│   ├── midterms/MidtermN/       # source-1.pdf [source-2.pdf …], handout.pdf, ta-guide.pdf, split/, ready/
│   ├── project/                 # handout.pdf, ta-guide.pdf, submissions/, rubric.md, results.xlsx
│   ├── attendance/              # master öğrenci listesi + dağıtım scriptleri (sınıf, vize)
│   ├── _review/                 # OCR/grouping anomalies — PNGs of header crops
│   ├── _archive/                # zips, retired notes, OneDrive yedekleri
│   └── logs/                    # CSV logs from splitter runs (per quiz/midterm)
└── .venv/                       # Python 3.11 + PyMuPDF + EasyOCR (do not commit)
```

## Slash commands (workflow shortcuts)

These live in `.claude/commands/`. Use them instead of remembering CLI flags:

| Command | What it does |
|---------|--------------|
| `/new-quiz QuizN` | Create `<year>/quizzes/QuizN/` from `templates/quiz/` |
| `/new-midterm MidtermN` | Create `<year>/midterms/MidtermN/` from `templates/midterm/` |
| `/new-project` | Create `<year>/project/` from `templates/project/` |
| `/split-quiz QuizN` | Run quiz_splitter on `<year>/quizzes/QuizN/source.pdf` (dry-run first, then full run) |
| `/split-midterm MidtermN` | Run midterm_splitter on all `<year>/midterms/MidtermN/source-*.pdf` (background — 60-70 min for 1500 pages) |
| `/export-ready QuizN\|MidtermN` | Run quiz_pipeline on split PDFs → Claude-ready JPEGs |

Commands auto-detect the current semester (newest `*-spring` or `*-fall` folder) unless an explicit `[donem]` argument is passed.

## Environment

- Python 3.11 in `.venv\`. **Always invoke through `.venv` python**, not system python:
  ```powershell
  & "c:\Users\ataha\Desktop\Asistanlık\CSE341\.venv\Scripts\python.exe" tools\quiz_splitter.py --help
  ```
- Windows PowerShell shell. Workspace path contains non-ASCII characters (`Asistanlık`) — use **PowerShell** (not Bash via WSL) and prefer the call operator `& "path"` form. Avoid `cd`-based scripts; use absolute paths.
- PowerShell-specific quirks: use `${var}` not `$var:` before a colon (parser eats `$var:` as scope). Use here-strings `@'..'@` for multiline; closing `'@` must be at column 0.
- EasyOCR is CPU-only (`OCR_GPU = False`). Roughly **2–3 seconds per page** at 200 DPI. M1 (462 pages) ≈ 20 min, M2 (1130 pages) ≈ 50 min. **Always run full-corpus jobs with `run_in_background: true` and pipe output to a log file in `<year>/logs/`.**
- PowerShell consoles can't print emoji/Turkish chars cleanly even when files are correctly UTF-8. Don't trust console output for character correctness — read the saved file or render a PNG.

## Direct CLI usage (when slash commands don't fit)

All three core scripts are fully arg-based. No hardcoded paths.

```powershell
# Quiz: 2 pages/student (Part A + Part B header)
python tools\quiz_splitter.py `
    --source 2026-spring\quizzes\Quiz3\source.pdf `
    --output 2026-spring\quizzes\Quiz3\split `
    --prefix Quiz_3 `
    --log 2026-spring\logs\quiz_3_split_log.csv `
    --review-dir 2026-spring\_review

# Midterm: 10 logical pages/student (cover skip + 9 answers), supports multiple source PDFs
python tools\midterm_splitter.py `
    --source 2026-spring\midterms\Midterm1\source-1.pdf `
    --source 2026-spring\midterms\Midterm1\source-2.pdf `
    --output 2026-spring\midterms\Midterm1\split `
    --prefix Midterm `
    --log-dir 2026-spring\logs `
    --review-dir 2026-spring\_review

# JPEG export for Claude grading (no OCR — works on already-split folders)
python tools\quiz_pipeline.py `
    --input-dir 2026-spring\quizzes\Quiz1\split `
    --output 2026-spring\quizzes\Quiz1\ready `
    --quiz-num 1
```

## Architecture details that aren't obvious from the file list

### How student-code detection actually works

Both splitters read **only the top ~10–20% of each page** (`OCR_CROP_TOP_RATIO`), not the whole page. This is fast and the printed code header is always there.

- `quiz_splitter.py` regex: `Student\s*Code[:\s]*(\d+)` and `Part\s*([AB])` — both case-insensitive. Quiz pages always have Part A or Part B in the header.
- `midterm_splitter.py` uses three cascading regexes (exact → fuzzy `STUDENT CODE` → just `CODE` + digits) because OCR consistently misreads `STUDENT` as `CTUDFNT`/`CTNDCNT`. The crop ratio is **0.20 for midterm** (vs 0.10 for quiz) because the midterm header sits lower on the page. An `OCR_ALLOWLIST` is also passed to EasyOCR for midterm to bias recognition toward digits + Latin letters.

### Quiz vs midterm grouping logic differs

- **Quiz** (`group_pages` in `quiz_splitter.py`): keyed dict `{code: {"A": idx, "B": idx}}`. Assumes every student has exactly 2 pages, identified by Part letter. Fallback rules: missing code inherits from previous page; missing Part is inferred from sequence.
- **Midterm** (`group_pages_sequential` in `midterm_splitter.py`): scans pages in order; a new student begins when the OCR'd code changes. **No upper limit on pages per group** — student 250 in the 2026 corpus actually wrote 11 answer pages, and the sequential rule must allow that. A previous version had a 10-page hard cap and produced a duplicate-output bug. **Don't reintroduce it.**

### A3 scanner artifact handling (quiz too — Faz 0)

`quiz_splitter.py` now has a **Faz 0** pass (`apply_a3_preprocess` / `detect_filled_half`) using the **same thresholds as midterm** (`A3_WIDTH_THRESHOLD=800`, `INK_THRESHOLD=200`, `INK_RATIO_DOMINANCE=3.0`, `HALF_DETECT_DPI=80`). Any source page wider than 800 px is an A3 double-page scan; the filled half gets a CropBox so `insert_pdf` emits a true A4 split page. `"full"` (both halves inked) pages are left uncropped and logged for manual review. **Keep `source.pdf` raw** (do not pre-crop on disk) — the splitter handles A3 in-memory, mirroring the midterm architecture. 2026-spring Quiz10 had 96 left-filled A3 pages (211–306); Quiz11 had none. Without Faz 0 these students' PDFs are half-blank (e.g. the `Quiz_10_Student_Code_360` symptom).

### A3 scanner artifact handling (midterm only)

Some scanned pages are **1191×842** (A3 landscape) instead of standard A4 (595×842). These are double-page scans where one side is blank. `detect_filled_half()` measures ink density on left vs right halves; `apply_a3_crop()` then sets the page's CropBox to the filled half — this propagates through `insert_pdf()` so the output PDF page is true A4.

If `detect_filled_half()` returns `"full"` (both halves have content — a student wrote on the full A3 spread), `insert_split_page()` emits **two separate A4 pages** via `show_pdf_page()` with left/right clip rects. In 2026-spring Midterm1, Code 216 is the only example.

### Page CropBox is mutated in-place

`apply_a3_crop()` mutates the source page's CropBox, and `insert_pdf()` later honors that CropBox. Don't try to "reset" the cropbox between phases — the analysis pass and the split pass both expect the cropped state. The original A3 dimensions are recoverable via `page.mediabox` (used by `insert_split_page`).

### Multi-source midterm merging

`midterm_splitter.py` accepts `--source` multiple times. All source PDFs are concatenated in order via `pymupdf.Document.insert_pdf()` before processing. Page indices are then global across the merged document. This matters if you need to spot-rebuild a specific student: their page range is relative to the concatenated stream, not any individual source PDF.

### Output naming convention (load-bearing)

- Quizzes: `{Prefix}_Student_Code_{code}.pdf` where Prefix is e.g. `Quiz_1`, `Quiz_2`
- Midterm: `Midterm_Student_Code_{code}.pdf`
- Pipeline JPEGs: `s{code}_p{1..N}.jpg`

`quiz_pipeline.py` Mode B uses regex `[Cc]ode[_\s]*(\d+)` on the filename to recover the code, so anything that breaks this pattern breaks downstream Claude-grading uploads.

### Conventions worth preserving

- Logging is `INFO`-level Turkish with phase markers (`📖 Faz 1`, `🔄 Faz 2`, `✂️ Faz 4`). When adding logic, keep the phase numbering visible — long-running runs are monitored by tailing the log for these markers.
- All splitters write a CSV log of per-page OCR results before exiting, **even on dry-run**. Preserve this — it's the primary debugging artifact.
- "Anomalies" (page count ≠ expected, OCR fallback used, A3 ambiguity) are logged as warnings **and** recorded in the per-student CSV's `anomalies` column. Both consumers exist; keep both.
- When changing OCR thresholds or regex patterns, **run dry-run with `--max-pages 30` first**. The full corpus takes ~70 minutes total to OCR.

### Project exam workflow (per-student kişiselleştirilmiş sınav)

CSE 341 projesi AI-resistant: her öğrenci kendi D1 (design spec) + D2 (implementation) submission'ına özel sınav alır. Sistem mantığı:

1. **Sınav kağıdı** (`exam.pdf`) — öğrencinin kişisel soruları, **siyah-beyaz**, **maksimum 2 sayfa** (arkalı önlü tek kağıt). Sol üstte **Name + Student ID** (basılı), sağ üstte **STD_CODE: ___** boş satır (öğrenci dolduracak). **4 soru sabit, 100 puan toplam, 90 dakika** (her soru 25pt).
2. **Cevap kağıdı paketi** (`answer_sheets_{code}.pdf`) — **4 sayfa** çizgili boş kağıt, her sayfada **Student Code önceden basılı** + `Question N` başlığı. Sınava girişte öğrenciye **geliş sırasıyla rastgele** dağıtılır (anonymization).
3. **Eşleme** — öğrenci aldığı std_code'u sınav kağıdının STD_CODE alanına yazar; sonra form ile "kim hangi std_code aldı" toplanır → Excel'de eşleştirilir (quiz/midterm aynı mantık).
4. **Grading key** (`key.md`) — markdown formatında, **sadece TA/AI için**. AI Project'e direkt yapıştırılır (PDF token israfı yok). Expected answer + rubric'in tamamı.

**Önemli kurallar (memory'de detaylı):**
- Soru sayısı **TAM 4** (2 project-specific × 25pt + 2 general PL × 25pt = 100pt). Schema enforces it. AI grading kolaylığı için eşit ağırlık. Hocadan feedback'e göre 5 soru 90 dakikaya sığmıyordu → 4 soru / 22 dk her biri.
- CSS mavi/renkli ton yok — siyah-beyaz baskı için gri tonları.
- Sınav kağıdında cevap kutusu **YOK** (cevaplar çizgili kağıtlara yazılır).
- `key.md` üretilir, `key.pdf` ÜRETİLMEZ (AI grading için markdown token-friendly).

Workflow:
- `python tools/process_submissions.py --part 1 --zip ... --output ...` (öğrenci klasörlerini hazırla)
- `python tools/prepare_exam_inputs.py --part 1 --submissions ...` (D1+D2+D6 bundle)
- `/generate-exam <id>` veya `/generate-all-exams` (Opus 4.7 ile soru üretimi)
- `python tools/render_exam_pdf.py --exam .../exam.json` (exam.pdf + key.pdf)
- `python tools/render_answer_sheets.py --codes 100,102,104,... --output .../answer-sheets/` (çizgili kağıtlar)

### Quiz grading workflow (split → ready → grade → mail merge)

Each quiz is **20 pts = Part A (10) + Part B (10)**. `source.pdf` = scanned student answers (merge multiple scans with pymupdf `insert_pdf` in timestamp order), `source.docx` = the quiz question.

1. `rubric.md` — write in the Quiz9 format (category table + Expected + Deductions, Part A/B, total 20).
2. `/split-quiz QuizN` → `split/Quiz_N_Student_Code_XXX.pdf`. Check CSV log + `_review/`.
3. `/export-ready QuizN` → `ready/` (JPEGs + manifest + GRADING_PROMPT) for workflow consistency, **but grading subagents read the split PDF directly** (handwriting fidelity beats JPEG — midterm lesson).
4. Grade with **parallel Opus subagents** (~15 students/batch). Canonical `QuizN/students_data.json`, one entry per student: `{student_code, part_a:{text,criteria,score/10}, part_b:{...}, total/20, manual_review_flag, notes}`. Student verbatim is **never translated/summarized** (summary only for blank/garbage).
5. `tools/quiz_grades_tools.py collect|validate|excel|mailmerge` → `grading_results.xlsx` (Quiz1 column schema) + mail-merge xlsx.

**Attendance lookup rule (load-bearing):** students are anonymized by `std_code`; name/email come from attendance. **First** look up the code in `attendance/GTU CSE 341 All Quizzes SPRING 2026(...).xlsx` (MS Forms export, filtered to the quiz, `My exam student code is` column). **If not found**, the scanned `QuizN/Quiz N Attendance.pdf` is the authoritative original — it has no text layer, so read it visually (Read tool) to resolve the code. The Form is voluntary and some students don't fill it; the signed PDF is complete but token-expensive, so Excel-first then PDF. `quiz_grades_tools.py mailmerge` tags unresolved codes `UNMATCHED — check attendance PDF`.

### Attendance tooling (`<year>/attendance/`)

`attendance/` is a separate mini-tool for managing master student lists, classroom distribution, and per-quiz attendance:
- `master_ogrenci_listesi.xlsx` — canonical student roster
- `sinif_dagitim.py`, `vize_dagitim.py` — assign students to classrooms for quizzes and the midterm
- `analyze_students.py`, `check_quiz_attendance.py`, `update_lists.py`, `verify.py` — helpers
- `TumQuizler.xlsx` — aggregated per-student quiz scores

These scripts are NOT part of the splitter/pipeline flow — they manage the human side (who sits where, who attended which quiz). They live under the semester folder because the rosters change every term.
