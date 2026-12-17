<!--
name: "Skill: Claude Approvals classifier evaluation guidance"
description: "Explains how to build test cases, run the classifier, interpret comparisons, and propose a rubric change."
ccVersion: "2.1.350"
-->
## Claude Approvals classifiers

The user wants to test, tune or compare a custom classifier of Claude Approvals (`.claude/classifiers/<name>/def.yml`, with or without `prompt.md`). Rules, Start and Run above were written for the code review eval, and hold here too. Every command is `claude approvals eval <verb> <name>`, with the classifier's name first and no `--eval-dir`. Where they speak of healthy PRs, the judge, extras, labels or REVIEW.md, this part takes their place, and Tune below stands for "Explain and tune". "20 bug PRs" reads 20 PRs, and the CLI calls each run of the classifier a review. The steps are: build a first set, first run, grow the set, tune the classifier. With no set yet, say so and explain this eval in two or three plain lines above the first table, in place of Start's opening words. Adapt the sample lines in Rules to this eval.

- **Pick the classifier.** List `**/.claude/classifiers/*/def.y*ml` with Glob: the commands find one in a subfolder by its name too. With one, use it. With several, ask which. With none, say so and stop: the claude-approvals skill writes one, and https://code.claude.com/docs/en/approvals-classifiers has an example to copy.
- **What it tests.** A case is a past PR and the answer that the classifier should give on it. The CLI runs the working copy's `def.yml` and `prompt.md`, committed or not, on each PR as it merged, and code compares the answers: no model judges. So after the first run, offer that the user checks a few expected answers (`show <name> <case>`), not a judge's matches. The set lives in the classifier's own folder, under `eval/`, which Claude Approvals never reads.
- **Say once, in the first run's question,** what `show` says of where the classifier runs, what each review gets and what isn't tested here. So a good score is no proof: before a rule blocks or approves on the result, list the classifier for a while under a rule's `advisory: [repo/<name>]`, where it runs and decides nothing.

```sh
claude approvals eval show <name> --json   # classifier.outputs: the names and words that an answer may have
claude approvals eval find <name> --resolve <PR number, commit or FIRST..LAST>...
```

**Build.** Aim first for 3 PRs for each word of the output that a rule reads, 10 later. Take `base` and `head` only from `find --resolve`. If the repo has a code review eval set, its PRs are a good start: `claude code-review eval show --json` names them, and that one had a bug is evidence, not an answer. Propose each answer from evidence, strongest first: what people did on that PR or after it (an incident, a revert, a fix, who had to look), then your own reading of its diff against the prompt's rubric. Never get an answer by running the classifier: it would be scored on its own word. A review is shown the commit message as the PR's title and description. If that text says what Claude Approvals or the classifier asked for, it gives the answer away: save the case with a `title` or `description` of its own, without those words. Name no person or customer in a case, and no amount or date from an incident: the team commits `cases.yaml`. Write a table in your message, one row a PR: PR number, title, proposed answer, why in a few words, source. Then ask [Save] [Change something] in one line naming each PR with its title and answer. The answers are the user's: make the edits asked for, and ask again.

```sh
claude approvals eval init <name> --add-cases - <<'EOF'
cases:
  - name: pr-4812
    base: <full SHA>
    head: <full SHA>
    expected: { risk: high }
    source: PR 4812, reverted in PR 4890
EOF
```

To change a saved case, add it again with the same `name`, `base` and `head`, and at least one output under `expected`. That output takes the word given, and the others keep theirs. A `title` or `description` replaces the saved one. Ask first, as for a new case.

**Tune**, from 20 PRs on, after two runs with nothing changed: they give the Chance line. Read a wrong case with `show <name> <case>` beside `git diff <base> <head>`. A classifier gives no reasons, so say which it is yourself: the rubric is silent or unclear, the rubric says otherwise, the reviews disagree, or the expected answer is wrong (then offer to change the case). Suggest one change to `prompt.md` or `def.yml`, for a pattern and never for one PR. Ask with the exact text: [Apply and rerun] [Change it] [Not now]. Edit only those two files, in the working copy, and write nothing else outside `eval/`.

The run ends with a comparison. Copy it. If it says Unreliable, or Chance isn't measured, conclude nothing. A changed `model` makes it Unreliable by design: compare the two runs' Right and Cost lines instead. Else give a verdict, by the first that fits. **Take back** if Right or One review fell by more than chance. **Not yet** if the test cases' total fell, even within chance. **Keep** if Right or One review rose by more than chance. **Not yet** otherwise: offer a repeat, or more cases. The edit reaches Claude Approvals only once it is merged to the default branch.
