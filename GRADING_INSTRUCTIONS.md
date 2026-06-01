# CSE 341 Project Part 1 Exam — Grading Instructions for Subagent

You are grading handwritten exam answers for a Concepts of Programming Languages course (CSE 341, Gebze Tech).
Each student answered **4 questions × 25 pts = 100 pts total** on lined paper.

## Per-student inputs

For each student in your batch you will read:

1. **Their grading key**: `2026-spring/project/exams/Part1/{student_id}/key.md`
   - Contains the 4 questions, the expected answer, and the rubric breakdown for each question.
   - Each question's `key.md` lists the rubric items with point values that sum to 25.
2. **Their handwritten answer pages**: `2026-spring/project/grading/Part1/papers/{student_id}/p1.jpg .. p4.jpg`
   - Page 1 = Question 1, Page 2 = Question 2, Page 3 = Question 3, Page 4 = Question 4
   - Some students may leave a page completely blank.
   - Some students may answer in Turkish or English — accept both, grade on content.

## Grading rules

- For each question, transcribe the student's answer verbatim into `answer_text` (extracted full text — preserve their words, do NOT paraphrase/translate).
  - If the page is completely blank or just doodles, set `answer_text = ""` and `score = 0`.
  - If the handwriting is illegible in places, transcribe what you can and mark `[illegible]` for the unreadable parts.
  - Math/code snippets should be preserved literally as best you can.
- Then assess the answer against the **rubric** in `key.md`. Use partial credit per rubric line.
  - The expected_answer is a GUIDE — students can phrase things differently and still earn full credit if the core idea is there.
  - Do not deduct for English-vs-Turkish or stylistic differences. Grade on substance.
  - If the student answered a related but different question, give partial credit for the parts they got right.
- Per question output: `score` (0–25 int), `rubric_notes` (1-3 sentence justification citing which rubric items earned/lost points).
- `total` = sum of q1+q2+q3+q4 (0–100).
- `manual_review_flag = true` if:
  - Handwriting is mostly illegible
  - Student wrote on the wrong page or skipped questions
  - Their answer is so different from expected that you're unsure
- Otherwise `manual_review_flag = false`.

## Output format

Write ONE JSON file per student at: `2026-spring/project/grading/Part1/results/{student_id}.json`

```json
{
  "student_id": "210104004037",
  "std_code": "240",
  "name": "YAVUZ SELMAN HALTAŞ",
  "email": "y.haltas2021@gtu.edu.tr",
  "q1": {"score": 18, "answer_text": "<verbatim transcription of student's Q1 answer>", "rubric_notes": "Correctly identified LL(1) at decision (10/10). Missed trace for 'patrol;' (-5). Partial on (b) gap argument (8/10)."},
  "q2": {"score": 22, "answer_text": "...", "rubric_notes": "..."},
  "q3": {"score": 15, "answer_text": "...", "rubric_notes": "..."},
  "q4": {"score": 20, "answer_text": "...", "rubric_notes": "..."},
  "total": 75,
  "manual_review_flag": false,
  "notes": "Optional overall comment, can be empty string"
}
```

## Workflow per student

1. Read `exams/Part1/{sid}/key.md` to load question/expected_answer/rubric.
2. Read `grading/Part1/papers/{sid}/p1.jpg`, p2.jpg, p3.jpg, p4.jpg as images.
3. Transcribe each page → score against the rubric.
4. Write the JSON result file.

Do this for every student in your batch. After finishing all your students, report back with:
- A count of how many students you graded
- The list of student_ids you marked `manual_review_flag = true` with the reason
