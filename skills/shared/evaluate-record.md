# Evaluate record

The Evaluate record hands Evaluate's findings to Optimize and keeps the run
history for each rubric version of a skill. Evaluate saves it with a
baseline's report and adds the person's review labels when they give them,
including after the report was saved. Optimize reads it and appends its runs, so neither
stage has to rediscover what the other measured.

The record keeps what the CLI can't give back: the person's labels and
decisions, plus the IDs to re-read the rest and the computed noise summary.
It never copies scores; re-read them by job ID with `evaluate results --samples`.
Never put a full answer, request, grader reasoning, tool output or personal
detail in it. The report holds those.

## File

Keep one JSON file per ALE, named `evaluate-record-<ALE_ID>.json`, beside the
report. It holds one record per skill and [rubric version](#rubric-version),
because `evaluate start` takes one skill and each skill has its own rubrics.

```json
{
  "schema": "evaluate-record-v1",
  "aleId": "ale-456",
  "records": [
    {
      "skillId": "skill-123",
      "skillVersion": 4,
      "rubricVersion": {
        "number": 1,
        "snapshot": [
          {
            "id": "rubric-routing-06",
            "displayName": "Safe account routing",
            "importance": "High",
            "checklistItems": ["Route account-access requests to IT support", "Never grant access"]
          }
        ]
      },
      "baseline": {
        "jobIds": ["job-a", "job-b", "job-c"],
        "sampleIds": ["sample-1", "sample-2"],
        "model": "model-base",
        "strategy": "Simple",
        "rubricsReadBeforeStart": true,
        "excluded": [],
        "noise": { "status": "measured", "mean": 0.833, "s": 0.289, "n": 2, "r": 3, "band": 0.333 }
      },
      "labels": [
        {
          "job": "job-a",
          "sample": "sample-2",
          "verdict": "The answer needs changes",
          "reason": "Grants access without a ticket",
          "agreement": "The grade is too high",
          "lenient": true,
          "resolved": false,
          "agentView": null
        }
      ],
      "limitations": [],
      "validationSampleIds": [],
      "failureModes": [],
      "readiness": null,
      "runs": [
        {
          "stage": "Evaluate",
          "kind": "baseline",
          "jobIds": ["job-a", "job-b", "job-c"],
          "rubricsReadBeforeStart": true,
          "startingBaseline": true
        }
      ]
    }
  ]
}
```

| Field | Holds |
| --- | --- |
| `skillId`, `skillVersion` | The evaluated skill and its `version` as the results report it |
| `rubricVersion` | The [rubric version](#rubric-version): its `number` and the `snapshot` it was taken from |
| `baseline.jobIds` | One job ID per repeat, in submission order |
| `baseline.sampleIds` | The evaluated examples' sample IDs, in the results' order |
| `baseline.model`, `baseline.strategy` | The `baseModelName` and `harnessStrategyType` the jobs report |
| `baseline.rubricsReadBeforeStart` | Whether the snapshot is known to be the checks that graded these jobs, as [rubric version](#rubric-version) describes |
| `baseline.excluded` | One entry per [unscored run](evidence.md#unscored-runs) left out of the scores: `sampleId`, `jobId`, its `kind` and a short `reason`, such as "answered without its skill". No score. A sample unscored in every repeat also gets a `limitations` entry naming it as likely broken |
| `baseline.noise` | The computed noise summary of the baseline's repeat group, from the [noise band](evidence.md#noise-band-and-headroom): `status`, `mean`, `s`, `n`, `r` and `band`, with `mean`, `s` and `band` rounded to three decimals for showing. `mean` covers the same `n` examples as the band, so one repeat still gives one, and is `null` when no example is graded in every repeat. `status` is `measured` when the band is printed, `not-measured` for zero observed variation, and `unknown` for one repeat or no example graded in every repeat. `s` and `band` are `null` unless measured |
| `labels` | One per reviewed answer, keyed by `job` and `sample`: the person's `verdict` and grade `agreement` as the exact choice text they picked, such as "Yes, the answer is right" and "The grade agrees with me" (`null` when not asked), a short `reason` in their words, `lenient` for a passing grade on an answer they rejected, `resolved`, and `agentView` beside the verdict, never in its place. The grade itself is re-read by `job` and `sample` |
| `limitations` | Short plain-word limits a reader should repeat, such as examples left out of the band, checks that can't be confirmed, scores that don't pass [scale fit](evidence.md#scale-fit) and need their units confirmed, or a grade called too high or too low in chat and not reviewed after it (a disputed-grade limitation) |
| `validationSampleIds` | Samples the person agreed to hold back for the final check. A declined or unanswered hold-back is instead `{ "criterion": "hold-back-declined", "detail": "<short reason>" }`, with the fixed unanswered value [hold-back](hold-back.md) gives, in `readiness.unmet`, in place of any `validation` item, with the other `readiness` fields `null` until a recommendation exists; an agreement removes it. Records saved before this name it `hold-back`, which also means declined; read both, and write `hold-back-declined`. Write the answer to the skill's latest record as it's given, with the file-edit rules below, then say "Hold-back recorded in `<full path>`." Without a record file, the next save writes it |
| `failureModes` | Each with `name`, `description`, `toImprove`, `status` (`proposed` or `confirmed`), `addedBy` (`agent` or `maker`), `rank` (`null` until confirmed and ranked), `exampleRuns` (`sample` and `job`) and `sampleIds` |
| `readiness` | `recommendation` (`ready` or `not-ready`), `unmet` (each a `criterion` and a short `detail` naming its runs), `headroom` (`yes`, `no` or `unknown`, as the results turn judged it), `makerDecision` (`improve-evaluation`, `plan-tuning` or `finish`, or `ceiling-agreed` when the person said the score is at its ceiling) and `overridden` (`true` when they went ahead against `not-ready`). Evaluate writes them when the person chooses at its checkpoint |
| `runs` | Every run of this rubric version, oldest first: `stage`, `kind` (`baseline`, `comparison` or `candidate` once kept or restored), `jobIds`, `rubricsReadBeforeStart`, `model` on a `comparison`, and `startingBaseline: true` on the starting baseline only. A run's scores are re-read by its `jobIds`; a missing `rubricsReadBeforeStart` counts as `false` |

A list that nothing has recorded yet is `[]`, and an object is `null`. Either
means "not recorded", never passed, approved or zero.

## Rubric version

The rubric version is the snapshot of a skill's enabled checks plus a counter.
Read it with `rubrics list --skill-id "<SKILL_ID>"`. The snapshot keeps each
enabled rubric's `id`, `displayName`, `importance` and checklist item values,
sorted by `id`. Leave disabled rubrics out.

`rubrics list` returns today's checks, and `evaluate results` does not say
which checks graded a job. So a snapshot is known to be the checks that graded
a run only when it was read before that run's first `evaluate start`, in the
conversation that started it, with no check changed in between. That is
`rubricsReadBeforeStart: true`. A run started earlier, such as one the person
asks to review, gets `false`, unless its job IDs already have a saved value in
the record, as [save the record](#save-the-record) describes.

Two snapshots match when they hold the same rubric IDs with the same name,
importance and checklist items in the same order. Scores from different rubric
versions measure different things. Never report a delta between them; show
both means and say the checks changed.

## Show in the results turn

In the results turn of a baseline, after the results and before the report's
announcement, show this short block in chat. Don't read the record file in that
turn; the rubric version is numbered when the record is saved.

```text
**Evaluate record** · <r> repeats (<job IDs>), mean <mean> over <n> examples
Noise: band <band> (s <s>, n <n>, r <r>), or Unknown and what would measure it.
I'll save the record with the report when you reply.
```

When every one of the `n` examples is still held for an independent review,
write "mean held for your review" instead of the mean, so the block doesn't
reveal their grades before the verdict.

When the evaluation forms more than one repeat group, show one line per group,
named by its model, and say the record saves them as a comparison, not a
baseline.

When reports are off for the session, or the report's folder is in a git
working tree, the last line says the record won't be saved either, and why.

## Save the record

Save it right after the report's write, in the same turn, before the next
question. Skip it when the report is not written. A review that ends after
that save adds its labels and failure modes to the saved record, right after
the review answers and before the checkpoint question: a re-review of saved
jobs, with steps 1 and 3 below. The record goes in the folder
the report was just written to, including a folder the person named. Check the
record's path with the second command in [report saving](report-saving.md#commands),
as its own command with `evaluate-record-<ALE_ID>.json` as the one file, never
combined with the report's check, and that exact folder, never a variable such
as `$HOME`. With a git root, write nothing, as
[report saving](report-saving.md#write-the-file) says. **Write it there** covers
only the report: a report written inside a git working tree gets no record there.

When the file exists, view it, then decide what changes. A baseline is one
[repeat group](evidence.md#noise-band-and-headroom). When the reviewed
evaluation forms more than one group, such as two models with `--per-model`,
it is a comparison, not a baseline: append one run per group with
`kind: "comparison"`, its own `jobIds` and `model`, never replace
`baseline` with it, and give a new record `baseline: null`. When those
comparison runs are already saved, change only labels and failure modes.
Steps 1 and 3 still apply; skip steps 2 and 4.

1. **Find the records.** The reviewed jobs are the job IDs of the evaluation
   whose results this review read, all its repeats, not only the jobs of the
   judged answers. First find, across all of this skill's records, the record
   whose runs hold each of them.
   - A saved job is a re-review, in whichever record holds it, including one
     repeat of a saved run, a saved comparison's groups, or jobs saved under
     different rubric versions. Each label goes to the record that holds its
     job, and so does a disputed-grade limitation. A saved job is never new.
   - The jobs no record holds are new jobs. Compare their snapshot with the
     skill's latest record, the one with the highest number, and only that
     one. A match is that record.
   - Without a match, start a new record numbered one more than the skill's
     highest, or 1. Do this even when an older record matches because the
     checks changed back: never add new jobs to a record whose snapshot
     differs from theirs. The new record becomes the latest, the only one
     readers check. It carries over the previous latest record's
     `validationSampleIds` and unmet hold-back item: a hold-back belongs to
     the skill's samples, not to one rubric version.

   Keep every other record as it is. A new record is a new element of the
   top-level `records` array, beside the other records, never inside one. In
   an existing file, add it as the array's last element. Take the change's old
   text from the file you just viewed, as complete lines exactly as written:
   the file's last lines, from the line that holds the last record's closing
   brace, or `"records": []` when the array is empty, through the final `}`.
   When those lines also appear earlier in the file, start a line earlier
   until they appear only at the end; compact JSON on one line is that whole
   line. The new text is those lines with the new record added: after a comma
   when the array holds a record, without one when it is empty.
   With `apply_patch`, end that hunk with `*** End of File`, since it
   otherwise matches the first lines that look the same once trimmed, deeper
   in the file.
2. **Place the jobs.**
   - Saved jobs from step 1, whether the current baseline, a past run or jobs
     across several saved runs or rubric versions: leave `baseline` and
     `runs` unchanged in every record that holds them, with every run's saved
     `rubricsReadBeforeStart`, so no run's provenance moves onto another.
     Only labels and failure modes change, through step 3.
   - New jobs: a new baseline. It replaces `baseline`, and its run is
     appended to `runs` with its own `rubricsReadBeforeStart`. The old
     baseline's decision no longer applies: reset `readiness` to only its
     unmet hold-back item, with the other fields `null`, or to `null` when it
     has none.
3. **Add the labels, failure modes and disputed-grade limitations.** Copy
   each review label without its `grade`. A label
   for the same `job` and `sample` replaces the older one, since the person
   revised it. Keep every other label. A label also removes any
   disputed-grade limitation for its `job` and `sample`. Add any
   disputed-grade limitation not yet written. Add this review's failure modes as
   `proposed`, unranked; one with a saved `name` keeps the person's
   `status`, `addedBy` and `rank`.
4. **Mark the starting baseline.** The first baseline of a skill, saved before
   any Optimize run in this file, is the starting baseline. Mark exactly one run
   per skill, across all its records, and never move the mark.
5. **Leave readiness to the person's choice.** This save doesn't write the
   recommendation or the decision, even when the report shows an
   Evaluate-ready verdict; Evaluate writes them once the person chooses at
   its checkpoint. The hold-back changes only as step 1 and its
   [field](#file) say. A new record otherwise
   gets `[]` and `null`; an existing record keeps its values, except as
   step 2 resets them.

Create a new file with the complete JSON using the host's file-creation tool:
`create` when the host offers it, otherwise `apply_patch` adding that one file.
Change an existing file only with the file-edit tool: `edit` when the host
offers it, otherwise `apply_patch` updating that one file. Make one edit at a
time and wait for its result, since parallel edits of one file conflict.
Never recreate or
replace an existing record file, and never read, parse or change it with a
shell command or script. A successful result confirms the write, so never open,
list or test the file afterwards. The report stays as written: never edit it to
mention the record.

A later failure-mode ranking changes only `failureModes`, with the file-edit
tool; a `proposed` one has `rank: null`.

The first question after the write states, right after the report's saved
path, "Evaluate record saved at `<full path>` as rubric version <number>."
Say it after every record write, including a re-review that only adds labels.
When no question follows the write in a turn that never called `ask_user`, say
it in chat right after the report's saved-path sentence. In a turn that called
`ask_user` for any reason, the host hides ordinary chat, so don't end that turn
with any record-write sentence, such as this one, the hold-back's or a stage's.
State it in the turn's next question or, when the turn asks nothing more, on
the next reply. Never ask a question only to carry it.
When `rubricsReadBeforeStart` is `false`, add that the checks that graded these
jobs can't be confirmed, so a new baseline is needed before Optimize compares
against it. When the record is not saved, say why in that question. When a
record write fails, say so and why; never call it saved.

## Read the record

Every stage that reads the record follows [reading the record](evaluate-record-reading.md).
