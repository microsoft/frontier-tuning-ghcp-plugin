# Frontier Tuning domain model

## Environment and skills

An Agent Learning Environment (ALE) represents one business workflow through
tuning skills, rubrics, samples, knowledge and tools. CLI `environment` and
service `workspace` name this same target. A request referring to an RLE uses
the same environment context.

| Concept | Relationship |
| --- | --- |
| Product skill | Setup, Evaluate, Optimize or Deploy guidance delivered by this plugin to help the person work on an ALE. It is not a tuning skill saved in that ALE. |
| Tuning skill | A named capability inside an ALE, with a routing description, instructions and rubrics. The description says when the capability is relevant; the instructions describe its behavior. |
| Rubric and criteria | A rubric is a standard the grader uses to judge a tuning skill's output. Its criteria are the requirements being judged. A check or quality check is explanatory wording for the rubric, not another resource. |
| Sample | A saved prompt belonging to one tuning skill, optionally linked to knowledge. It is input to an evaluation or tuning operation, not the resulting answer. |
| Knowledge and tools | Knowledge supplies grounding; tools perform operations. A connector integrates a service's tools with the ALE. Copilot's access to a source and the ALE agent's access are separate capabilities. |

## Evidence and change

Provider sample roles such as Training and Evaluation describe their service
use. Development, calibration and final validation describe how evidence is
used in a workflow. An Evaluation role alone does not establish an independent
holdout: a case exposed to refinement or training is development evidence.

| Concept | Relationship |
| --- | --- |
| Evaluation | Runs samples to assess tuning-skill behavior against rubrics. Evaluation jobs and results are distinct from native executions, refinement jobs and model fine-tuning jobs. Their IDs identify different operations. |
| Native preview execution | Runs a prompt through the ALE to inspect an answer. It is not the Frontier Tuning Preview plugin, and it does not inherit evaluation virtualization. |
| Baseline | The reference evaluation under the current measurement conditions. The starting baseline predates tuning; a later retained configuration can become the next baseline. |
| Refinement proposal | Suggested changes to instructions or rubrics, separate from an applied change. Its internal validation scores are proposal evidence, not proof that the agent improved. |
| Candidate | A proposed or applied configuration being compared with a baseline. It is not a universal persistent provider resource or a proven improvement. |
| Skill version | An immutable historical state of a tuning skill and its rubrics, distinct from the current editable state. |
| Environment snapshot | The skills, tools, samples and knowledge recorded when a job was created. It is neither the current ALE nor a full backup, and its resource counts do not establish which samples actually ran. |

## Models and publication

| Concept | Relationship |
| --- | --- |
| Inference strategy | Configures execution, such as Simple, BestOfN or TreeSearch, without changing model weights. |
| Base model | The starting model for fine-tuning. A training job aims to produce a separate output model with changed weights. |
| Output model | A model returned by fine-tuning. Job success, model lineage, deployment availability and benchmark results are separate facts. |
| Enabled execution model | A stock or fine-tuned model enabled in the ALE's inference catalogue. Catalogue appearance or successful training alone does not establish enablement. |
| Model deployment | Makes a trained model available for serving. It is distinct from enabling that model for ALE inference. |
| Agent publication | Makes the chosen agent or skill available at a supported destination. It is distinct from training, model deployment and model enablement. |
