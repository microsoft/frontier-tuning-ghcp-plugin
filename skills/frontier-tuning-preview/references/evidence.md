# Report the evidence that was observed

| Evidence | Report |
| --- | --- |
| Actual answer and trajectory | What the agent returned and what its tools reported |
| Grading | Each returned score, scale, reasoning and grading status |
| Coverage | Requested cases, returned cases, graded cases, exclusions and read failures |
| Comparison | Matched samples, rubric definitions, model, strategy and relevant source versions |
| Usage | Measured units and their coverage; price only from an authoritative source |
| Completion | Resource saved, job accepted/running/finished, or verified business outcome |

Use `evaluate results "<RUN_ID>" --samples --schema samples-v1`.
Retain missing grades as unknown. A reported numeric zero is a measurement.
Pending/excluded cases need their actual status and follow-up evidence.
Evaluation virtualization and live runtime actions have different effects;
an evaluated write establishes simulated behavior.

Before a delta, check actual sample membership/content, quality-check
definitions and grading coverage. `evaluate compare` supplies summaries and
warnings; the product guidance establishes whether the runs are comparable.
Same IDs alone leave version/content questions to verify.

For repeated baselines, retain every run and matched per-sample scores.
Use an explicit, reproducible local calculation when reporting means,
paired deltas, variation or confidence intervals, with counts and method.
Quantitative uncertainty remains unknown until the available repeats and
coverage support that calculation. A single run supports a case-level
observation.

Ask the person to review actual high- and low-scoring answers and grading.
Disagreement can reveal a faulty check or a misleading aggregate.
Treat provider-suggested validation scores as proposal evidence and follow
with an agreed independent evaluation.

Derive elapsed time from current UTC and the exact provider creation time or
submission receipt. Preserve requested versus service-reported settings,
including strategy and model. Keep identifiers and evidence references in the
handoff; protect credentials and sensitive source content.
