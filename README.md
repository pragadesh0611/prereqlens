# PrereqLens

**Find the missing foundation, not just the wrong answer.**

A mobile learning diagnostic app for Smart Education. *(Round 1: idea submission)*

## The problem

Students often struggle with advanced topics because of a hidden gap in an earlier concept. Today's apps and worksheets only check the final answer, so the real cause stays invisible.

*Example (illustrative): a Class 10 student keeps getting quadratic equations wrong. Practising more quadratics doesn't help, because the real weakness is negative-number operations from Class 7.*

Over time the student concludes, "I'm just bad at maths." A teacher with 40 students cannot trace every child's root gap.

## Our solution

PrereqLens analyses **how** a student solves a problem, not just whether the answer is right.

1. **Snap or speak:** Photograph a handwritten solution, or explain your reasoning aloud (English or Tamil).
2. **Find the exact slip:** AI breaks the solution into steps and finds where the reasoning broke, for example a sign error while moving a term across the equals sign.
3. **Trace it back:** The error is traced backwards through a prerequisite concept map (Quadratics → Factorisation → Algebraic expressions → Negative numbers), then confirmed with 2-3 quick probe questions.
4. **See the map:** A visual Knowledge Dependency Map highlights the weak foundation and the advanced topics it affects.
5. **Fix just that piece:** A 5-minute micro-lesson plus short practice on that one concept. The map updates as the student improves.

## What the phone does

| Phone capability | How we use it |
|---|---|
| Camera | Captures real handwritten work, so no typing of maths symbols |
| Microphone | Voice explanation of reasoning (English/Tamil), which reveals misconceptions that written steps hide |
| On-device AI | First-pass handwriting reading and error detection run locally: private, and works offline in low-connectivity areas. Cloud is used only for complex cases, with student consent |

## How it works

- **Handwriting to steps:** OCR + a vision-language model convert the photo into structured solution steps.
- **Error classification:** Each wrong step is matched against a library of common misconceptions.
- **Prerequisite graph:** A curated concept graph, built from the NCERT syllabus and reviewed by a maths teacher.
- **Root-cause tracing:** A confidence-weighted walk back through the graph, confirmed with probe questions before concluding.
- **Micro-learning engine:** Short lessons and practice mapped to each concept node.

## How it is different

| Existing apps (Photomath, Socratic, etc.) | PrereqLens |
|---|---|
| Show the correct solution | Diagnoses *why* the student went wrong |
| Fix the current problem | Fixes the underlying concept |
| Treat each question separately | Builds a personal map of the student's understanding |
| Mostly need internet | Core diagnosis works on-device and offline |

## Scope and roadmap

- **Phase 1:** Class 9-10 Algebra. Going deep in one area gives more accurate diagnosis than shallow coverage of everything.
- **Phase 2:** Full Class 9-10 Maths, plus Science.
- **Phase 3:** Teacher dashboard showing class-wide gaps.
- **Planned pilot:** Test with a small group of students (target: 10) to validate whether the diagnosed root gaps match what teachers observe.

## Impact

PrereqLens moves education from answer-based evaluation to root-cause-based learning. Students fix one missing piece instead of re-studying whole chapters, and teachers see where each learner is actually stuck.

## Team

*Add your team name and members here.*
