# Claude workflow — MATH 13 Syllabus (Winter 2027)

PreTeXt article, published automatically on every push to `main`:

- Website: https://mahmadi-ops.github.io/MATH13-Syllabus-Winter2027/
- PDF: https://mahmadi-ops.github.io/MATH13-Syllabus-Winter2027/math13-syllabus-winter2027.pdf

Do **not** reorganize the sections, rename files, or restructure the article
unless the instructor asks.

This repo began (Dec 2026) as a copy of the Fall 2026 syllabus,
`mahmadi-ops/MATH13-Syllabus-Fall2026`, which stays live at its own address
and is not edited from here. What changed for Winter 2027:

- Dates come from the Registrar's 2026-2027 undergraduate calendar: classes
  Jan 4 to Mar 12, finals Mar 15 to 19, midterms on the Fridays of weeks 3,
  6 and 9 (Jan 22, Feb 12, Mar 5).
- Sections MATH 13-1 (MWF 1:00 PM) and 13-2 (MWF 10:30 AM), both in
  O'Connor Hall 105; their final exam slots are copied from the Registrar's
  Undergraduate Final Exams Schedule. Office hours are MWF 2:15 to
  3:15 PM in Heafey 103.
- Grading is bare-bones at the instructor's request: three midterms (20
  each), the final (30) and assignments (10), added up to 100, with no
  dropped midterm and no bonus points. The subsection is `grade-calculator`
  in `source/grading.ptx`, and `assets/grade-calculator.html` keeps its
  scores in the browser under the key `math13-grade-calculator-winter2027`,
  so they never mix with the Fall calculator on the same site.
  `assets/grade-calculator-preview.png` is a screenshot of the calculator
  showing its example (the PDF prints it with a QR code); retake it if the
  calculator's look changes.
- The last section, "Final Exam Review: Topic Vote" (`source/review-vote.ptx`,
  with `assets/topic-vote.html`), is hidden at the instructor's request: its
  include in `source/main.ptx` is commented out. The vote page already lists
  13-1 and 13-2, so showing it again is only a matter of uncommenting that
  line.

Course materials are posted from the two Winter 2027 companion repos:
completed lecture notes from `mahmadi-ops/M13-W27`
(https://mahmadi-ops.github.io/M13-W27/, whose `CLAUDE.md` is the desk
rulebook), and skeletal notes, assignments, review sets, and solutions
from `mahmadi-ops/M13-W27-Skeletal-Notes`
(https://mahmadi-ops.github.io/M13-W27-Skeletal-Notes/). Every link this
syllabus makes to course materials points at those two sites, not at the
Fall 2026 books (M13-Mehdi, M13-Skeletal-Notes). Pages that are not
posted yet (review sets, later sections) answer 404 until they are. This syllabus no longer carries a
posted-materials log — the former "Posted Notes and Assignments" section
and its row-maintenance scripts/workflows were removed at the
instructor's request (Sep 2026), so posting actions do not touch this
repo. The one section that points students at the posted materials is
"Textbook and Lecture Notes" in `source/materials.ptx`.

Validate any edit with `xmllint --noout source/<file>.ptx` before
committing; publishing happens when the change reaches `main`.
