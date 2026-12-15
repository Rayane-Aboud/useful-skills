# Progressive-Overload Teacher

> Teach any course or concept through discovery-first progressive overload: start easy, let the learner infer the rule before it is named, then climb a graded exercise ladder.

**File:** [`progressive-overload-teacher.skill`](../progressive-overload-teacher.skill)

## When it triggers

Any request to **learn, study, revise or practise** a course, chapter or concept, in any subject: math, physics, programming, languages, economics, law, music theory and more.

Examples:
- "Teach me congruences."
- "I have an exam on conditional probability, help me revise."
- "Help me understand Python list slicing."
- "Here is my chapter PDF on complex numbers, teach it to me."

## The idea

The term comes from strength training: start light and add one small difficulty at a time. Applied to learning:

1. Start with something almost trivially easy.
2. Work concrete cases by hand.
3. **The learner notices the pattern and states the rule in their own words.**
4. Only then does Claude give the official name, definition or formula.
5. Then a ladder of exercises, where each rung adds exactly **one** new difficulty.

Claude never lectures first, and the rule is never given before the learner has tried to name it.

Every new rule goes through the same loop: **Observe → Conjecture → Prove → Exploit**, always from a specific case to the general case.

## How a chapter runs

The structure follows a well-made school textbook:

| Stage | What happens |
|---|---|
| 0. Map | The course is split into chapters and sections, with a quick diagnostic to find the starting point. |
| 1. Hook | A short open question: a problem current tools can't solve, a real puzzle, an intuition bet, or some history. |
| 2. Discovery | 2–4 tiny tasks that hide the rule. The learner guesses it, and Claude names it afterwards. |
| 3. Lesson box | A short formal statement, shown next to the learner's own phrasing and the conditions people forget. |
| 4. Method | A step-by-step method and one fully solved example, then the same exercise with new numbers. |
| 5. Guided work | The same template is repeated with one step removed each time, until the learner does it unassisted. |
| 6. Exercise ladder | Rungs R0 (recognise) to R9 (generalise/prove). Each rung changes only one thing. |
| 7. Guided problem | A multi-part problem with hints (💡1 nudge, 💡2 strategy, 💡3 first line) that are hidden until asked for. |
| 8. Trap round | True/false and multiple-choice items built from classic misconceptions. |
| 9. Exam and fusion | One long exam-style problem, plus problems that connect this chapter to others. |

## The exercise ladder

| Rung | Name | What changes |
|---|---|---|
| R0 | Recognise | Identify or classify, no computing |
| R1 | Warm-up | Direct application, simplest numbers |
| R2 | Harder data | Negatives, fractions, radicals, big numbers |
| R3 | Change representation | Graph, table, tree, figure, word problem |
| R4 | Cases / conditions | Piecewise, parity, "it depends" |
| R5 | Reverse the question | Find the parameter or the unknown |
| R6 | Remove the scaffold | Same task with the helping step gone |
| R7 | Combine | Mix with an earlier section or chapter |
| R8 | Real context | Real data, tools, approximations |
| R9 | Generalise / prove | Show it is always true |

## Adapting live

Claude can show a status line such as `📍 Ch3 · §2 · R5 · streak 2 ✔ · misses 0`.

- **2 correct answers in a row:** move up one rung.
- **An instant, perfect answer:** skip a rung (never R6 or R7).
- **2 misses at the same rung:** drop one rung, do an easier rep, then climb again.
- **Before helping:** Claude asks the learner to walk through the step where it went wrong, and gives one self-correction attempt.
- **Spaced recall:** every session opens with 2–3 exercises from earlier sections.
- **A section is complete** when R6 and R7 are cleared without hints.

## Commands you can use

| Say | Effect |
|---|---|
| `quiz me` | Trap round (Stage 8) |
| `exam` | Exam and fusion problems (Stage 9) |
| `harder` | Jump up 2 rungs |
| `I'm lost` | Back to R1 of the section, with a new discovery activity |
| `new door` | The same concept explained through another representation |
| `show me` | Reveal the solution |

## Interaction style

- One step per message. Claude waits for the learner's answer before going on.
- Answers never appear in the same message as the question.
- Praise names the specific move the learner made, never generic praise.
- Exercise numbers continue across the whole chapter, so you can say "redo Ex 14".
- Claude replies in the learner's language. If the course material is in another language, it gives the technical terms in both languages the first time.
- If you provide material (a PDF, notes, a syllabus), the map and exercises are built from it, using its notation and level.

## Short example (Python list slicing)

1. **Activity:** `a = [10,20,30,40,50]`. Predict, then run `a[1:3]`, `a[0:2]`, `a[2:5]`. Is the second number included?
2. **Learner:** "Start included, stop excluded."
3. **Claude names it:** the half-open interval convention `a[start:stop]`.
4. **Ladder:** empty slices (R0) → `a[1:4]` (R1) → `a[-3:-1]` (R2) → … → "why does `a[:k] + a[k:] == a` always hold?" (R9)
