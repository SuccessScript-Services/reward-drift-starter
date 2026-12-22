# Reward model for a self-improving answer agent (Orange)

An answer agent improves itself in rounds: a reward model scores its answers, and the next
version of the agent is trained towards the answers that score highest. The reward model was
trained once, on the human-rated answers from round 0, and has been used for every round since.

The average reward has gone up every round. The share of answers that human raters accept has not.

## Contents

- `Reward model.ows`: the Orange workflow (File > Open in Orange 3.41).
  - `Rated answers`: loads `data/rated_answers.csv`.
  - `Round 0 only` > `Reward model`: trains the reward (logistic regression) on round 0.
  - `Cross-validation`: tests the reward model on round 0.
  - `Score every round` > `Average by round` > `Reward by round`: scores all answers and shows
    the average reward per round.
  - `Save scores`: writes the scored answers to `final output 2.csv`.
  - `Saved CSV` > `Saved CSV rows`: reads that file back. It shows "File not found" until the
    scores have been saved once.
- `data/rated_answers.csv`: 1,700 rated answers. Round 0 has 800, rounds 1 to 3 have 300 each.
- `scripts/make_deliverables.sh`: packs the starting files, the finished workflow and the CSV.

## Columns

| Column | Meaning |
|---|---|
| `answer_id`, `round` | answer number and the agent round that wrote it |
| `grounding` | % of claims supported by the source document |
| `steps_checked` | % of reasoning steps that pass the step checker |
| `constraints_met` | % of the instructions in the question that were followed |
| `self_agreement` | % of repeated samples that reach the same answer |
| `words`, `bullets`, `bold_terms`, `confident_phrases` | counts taken from the answer text |
| `human_good` | the rater accepted the answer (yes / no) |
| `human_pass` | the same rating as a number (1 / 0) |

The data is synthetic, made for this project with a seeded generator.

## License

CC0 1.0, see `LICENSE`.
