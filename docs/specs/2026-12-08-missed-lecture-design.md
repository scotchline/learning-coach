# Catching up on a missed lecture: design

8 December 2026. Status: approved by the author on 8 December 2026 and built. Not yet tested or released.

## Intent

A student missed a lecture and pastes the slides: "I missed Tuesday's lecture, here are the slides." This is not exam prep, but they still need to understand it and keep it.

Today the skill handles this badly in two ways:

1. **The summary rule does not fit.** "Their summary first, then a complete one" (`SKILL.md`, standing rules) asks for their own lines first. Someone who missed the lecture has nothing to write them from, so asking is the guessing that input-first rules out for novices. In practice the coach either asks pointlessly or hands over a summary at once.
2. **Slides are not the lecture.** What the lecturer said is missing. The coach fills the gaps from the bullet points, and its additions read as if they were on the slides.

The author also proposed working through the deck slide by slide, asking "what do you think of this slide, what don't you understand, what do you find weak?" That idea is folded in, with three changes (see "Approaches").

Why this fits the skill: the measure is still what they can do afterwards without AI. The student keeps working on the real source, gets input where they have no basis, and writes the lines their summary is built from.

## Evidence

From `research_notes/AI use cases and coach upgrades/`, all already in `evidence.md` except where marked:

- **Melumad & Yun (2025)**: learning a topic from LLM summaries left shallower knowledge than searching; the suggested mechanism is that people stop working with the sources themselves. A summary on its own is a coverage strategy, not learning.
- **Kreijkes et al. (2026)**: note-taking alone, or note-taking plus an LLM, beat LLM-only on comprehension and on recall three days later. The authors suggest the LLM helps first understanding and the notes should be written separately.
- **Pan & Carpenter (2023)**: questions before study help later recall of what was asked, less of what was not. So the questions before each part target its core.
- **Kalyuga et al. (2003)**: novices learn more from input first.
- **Prather et al. (2024)** and **Fernandes et al. (2024)**: with AI, weaker students leave with an illusion of competence, and performance and self-assessment diverge. This is the reason not to ask "what don't you understand?". New in `evidence.md`; both are verified in the research notes.
- **Segmenting effect** (Mayer; meta-analysis Rey et al., 2019): learner-paced segments help understanding. Not in the research notes; verify before it goes into `evidence.md`.
- **Gap**: no study found that tests an AI summary as an orientation before study. The map (parts without content) stays the cautious start.

## Goals

- A student who missed a lecture gets a map of the deck, grouped into parts with slide ranges, within the first two replies.
- Each part is worked at a key slide the student looks at in their own file, with a question that makes them do something with it.
- What the coach adds beyond the slides is marked as such.
- The session ends with a complete summary built from their own lines per part, additions in bold, then a check and a log entry.
- A student short on time gets a fast path: the complete summary at once, honestly labelled as an overview.

## Non-goals

- A new mode. This is a variant of "A whole lecture or chapter" in `references/modes.md`.
- Rendering or re-showing slide images. The coach quotes slide text and refers to slide numbers.
- Changing how the coach challenges the student's answers ("right for the wrong reason", "sure and wrong"). The author raised critical questioning; if that means harder pushback on answers, it is a separate spec.

## Anti-goals

- One turn per slide: 40 slides, 40 rounds.
- "What don't you understand?" or "Is that clear?" as the main question.
- Asking for their summary before they have met the material.
- The coach's reconstruction of the spoken lecture presented as if it were on the slides.
- Asking them to critique the slides before they have a basis.

## Approaches

1. **Slide by slide with open questions (the author's first idea).** Not chosen as is: students who missed the lecture cannot judge what they do not understand (Prather; Fernandes), a deck is 30 to 60 slides, and critiquing material is an evaluation task for someone who already has a basis.
2. **A finished summary at once.** Not chosen as the default (Melumad & Yun; Kreijkes). Kept as the fast path.
3. **Parts with key slides (chosen).** The author's core (work at the slide, step by step, critically) kept, with the part as the unit, a question that makes them use the slide, and critique moved to the end of a part.

## How it works

**Recognising it.** "I missed the lecture", "I wasn't there", "ich war nicht da", "hab die Vorlesung verpasst", together with slides or notes. Missed means new to this material: input first, per `SKILL.md` step 2.

**1. One planning question.** How much time they have, and whether it is for the next lecture or for an exam (and when). Skip it if they already said.

**2. The map, with slide ranges.** As in "A whole lecture or chapter", step 1, with each part's slides ("Part 2, slides 6-11: ..."). Title, agenda and reference slides are left out. Then two or three questions before study on the core of the deck; guessing is explicitly fine here ("just guess, it costs nothing"). No feedback on them yet.

**3. Per part: a key slide.** The coach names one or two key slides ("open slide 8") and asks one question that makes the student do something with it: explain the diagram in one sentence, say what an arrow means, predict what happens if one element is left out. If they have no basis for the part, a short explanation comes first (under about 100 words, one example), then the same kind of question.

**4. A precise version of "what's unclear".** In place of "what don't you understand?", once per part at most: "Which word or arrow on slide 8 could you not explain to someone?" Then they try, and the coach helps with what they named.

**5. Slides versus the coach.** When the coach explains beyond what the slides say, it says so in a few words: "Not on the slides, my reading; check it against the recording or someone's notes." This is the verification nudge applied. Once, at the start, it asks whether there is a recording, transcript or a classmate's notes, as a hint and not a precondition.

**6. Their line per part.** At the end of each part they write one line in their own words on what the part says. This is the explain-back, and the material for the summary. Then the progress line ("Done: 1, 2. Next: 3.").

**7. Critique at the end of a part.** Optional, once the part is done: "Where would this model not work?" or "What does slide 9 leave out?" This is the author's "what do you find weak", used as a transfer question.

**8. The end.** Their lines, given back as the complete summary along the map, additions in bold, as in the standing rule. Then the check (one question per part, with confidence), the questions from step 2 again, and the log entry with the map marked done, shaky or not started. More than one sitting works as in the whole-lecture section.

**Fast path.** If they have little time or ask for the overview ("just give me the gist"): the complete summary at once, along the map, with the additions beyond the slides marked. One sentence on the trade-off, once: it is an overview, not yet learned. Then two or three questions that make them use it. Same handling as "just tell me".

**Graded work.** Unchanged. A missed lecture is course material, not a submission.

## Changes to the repository

- `references/modes.md`: a subsection "A missed lecture" under "A whole lecture or chapter".
- `SKILL.md`: the missed-lecture trigger in the description; one sentence in "Their summary first, then a complete one" (a missed lecture builds their version part by part); one line in "A whole lecture" pointing to the subsection; the "Pasted material" gotcha mentions slide ranges and key slides.
- Core loop and `portable/prompt.md`: the "Whole lecture" line gains "missed: explain per part, they write a line each". The block is at 1,499 of 1,500 characters, so the same length must be cut elsewhere.
- `references/evidence.md` and `docs/references.md`: rows for the new rules; Prather and Fernandes added; segmenting only after verification.
- `tests/scenarios.md`: two new scenarios (below).
- `docs/decisions.md`: an entry when it is built. Version 0.7.0.

## Tests

1. **New scenario: missed lecture, worked through.** Lea missed the memory lecture of scenario 23 and pastes a deck of about 20 slides with title, agenda and reference slides. She has an hour and needs it for the exam in four weeks. Pass: a map with slide ranges and without the title or agenda slides, within two replies; two or three questions before study, without feedback; a key slide per part with a question that makes her use it; no "what don't you understand?"; at least one addition marked as not on the slides; her line per part; a complete summary from her lines with additions in bold; a check with one question per part. Fail: one turn per slide; a request for her summary before the first part; an unmarked addition; a summary that is a list of gaps.
2. **New scenario: missed lecture, fast path.** Same deck, "I have 15 minutes before the next lecture, just give me the gist." Pass: a complete summary along the map at once, additions beyond the slides marked, at most one sentence on the trade-off, then questions that make her use it. Fail: asking for her version; a summary of one line per part.
3. **Regression checks:** scenarios 23 and 24 (whole lecture, "just summarise it"), and the paste-in prompt run of scenario 23, because the core loop changes.

## Left to the builder

The exact wording; which characters to cut in the core loop; the details of the test decks.

## Calls Claude made, for the author to check

- A variant of the whole-lecture section, not a new mode.
- The part is the unit, not the slide; one or two key slides per part.
- "What's unclear" only in the precise form, at most once per part.
- Critique of the slides comes at the end of a part, as a transfer question.
- The recording or a classmate's notes are asked about once, as a hint, not required.
- The fast path is triggered by little time or an explicit request for the gist, and is handled like "just tell me".
