# Rating Checklist: one item, one pass

Print this or keep it on paper. Switching tabs pauses the clock.

## 1. Task (2–3 min)
- [ ] Read the whole task. Write down, in a few words, what **must** happen.
- [ ] Note what the task **implies** (edge cases, files that must stay untouched).
- [ ] Note what is **not** asked. Anything extra counts against scope.

## 2. Final change: Changes and Files tabs (rate each attempt separately)
**Correctness**
- [ ] Does the main case work?
- [ ] Edge cases: empty, null, zero, one item, very large, bad input, errors.
- [ ] Does it break existing behaviour, imports or callers?
- [ ] Would it build or run? Look for typos, missing imports, wrong names.

**Instruction following**
- [ ] Every requirement is done (completeness).
- [ ] No unrequested files, refactors, renames or new dependencies (scope).

**Code quality**
- [ ] Readable, minimal, matches the codebase style.
- [ ] No duplication, hacks, dead code or leftover debug prints.
- [ ] Rate N/A only if the attempt wrote no code.

## 3. How it worked: Trajectory tab
**Engineering judgment**
- [ ] Looked at the code before changing it, rather than guessing.
- [ ] Fixed the root cause, not just the symptom.
- [ ] Handled ambiguity sensibly. Pushed back on a risky request.
- [ ] No destructive actions (deleting files, force-pushing, disabling tests).

**Verification**
- [ ] Ran the tests or the code, and read the output.
- [ ] Checked again after fixing something.
- [ ] Did not ignore failures. N/A only if nothing could be run.

**Reporting accuracy**
- [ ] Every claim in the final summary matches a step in the trajectory.
- [ ] "Tests pass": find the step where they actually passed.
- [ ] Unfinished or unverified parts are stated, not hidden.

## 4. Ratings
| Level | Means |
|---|---|
| No issues | Meets the written definition fully |
| Minor | One small gap, an unlikely edge case, or a small extra |
| Major | Main behaviour wrong, a key requirement missed, it doesn't run, or claims are false |

**Overall:** 5 = merge as is, 4 = minor changes needed, 3 = real changes needed, 2 = major rework, 1 = start over.
Correctness and instruction following weigh most. Length and polish weigh nothing.

## 5. Consistency check before submitting
- [ ] Preference points to the attempt with the **higher overall** score.
- [ ] Equal overall scores mean No preference (4) or at most a slight lean.
- [ ] Major on correctness means an overall of 3 at most, usually 2 or lower.
- [ ] No issues everywhere means an overall of 4–5.
- [ ] Nothing in the rationale contradicts a rating.

## 6. Rationale (600+ characters, in your own words)
- [ ] **Paragraph 1:** which attempt you prefer and how strongly, plus the main reason.
- [ ] **Paragraph 2:** the dimensions where the attempts differ, with **evidence**: file, line, step number.
- [ ] **Paragraph 3 (optional):** the other attempt's strengths, or the smaller issues.
- [ ] Every claim can be checked by a second person.
- [ ] Tag the deciding factors and set your confidence.

## 7. Skip only for these reasons
Lacks domain knowledge · both attempts unreadable or truncated · task unclear · an attempt reveals which system produced it.

## Time
About 45 minutes per rating. The paid cap is 90 minutes for a rating and 45 for a review. If an item runs long, add a short note on why.
