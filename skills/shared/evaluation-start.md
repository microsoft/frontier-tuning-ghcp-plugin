# Start an evaluation

Evaluate and Optimize both start evaluations and their repeats this way.

Start each agreed run with this exact form. Repeat `--sample-id` for each
agreed case. For several models, repeat `--base-model`. Add `--per-model` only
when one job per model was agreed; without it they form one blended job:

```
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<model-id>" --sample-id "<sample-id>" --strategy "Simple"
```

Replace `Simple` only with the strategy the plan agreed, adding
`--best-of-n <agreed-candidates>` when that strategy is `BestOfN`.

The CLI has no repeat option. Run that same command once per agreed repeat;
each repeat is a separate submission with its own job IDs. One accepted plan
covers all of them, so ask no new cost question between them. With repeats or
`--per-model`, report every returned job; never report only the first while
presenting the whole run.

`--per-model` submits one job for each selected model, including a single-model
request. Agree the total job count. Multiple models without `--per-model` form
one candidate-set job with a blended score, not one score per model.
