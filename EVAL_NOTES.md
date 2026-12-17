# Evaluation notes

Every number below was read off Adaption's own pages (dataset quality panel, AutoScientist metrics, plans page). None are estimated, and where a number is rounded on a chart I say so.

## The released model

| | |
| --- | --- |
| Win rate over base | **91.9%** |
| Base model | `google/gemma-3-4b-pt` |
| Dataset | 1,000 rows, dataset v2 |
| Dataset quality score | 6.9 (v1: 6.2) |
| Dataset grade | C (v1: C) |
| Dataset percentile in domain | 9.3 (v1: 8.2) |
| Diversity | 0.38 (v1: 0.21) |
| Agriculture category | adapted 70% vs base 40% |

Note on 91.9 versus 92: the AutoScientist bar chart shows the split as 8 / 92 because it rounds. The dashboard reads 91.9%. The model cards and this repository use 91.9.

## All runs

| # | Date | Data | Base | Win rate | Outcome |
| --- | --- | --- | --- | --- | --- |
| 1 | Dec 11 | 1,000 rows, dataset v1 | `gemma-3-4b-pt` | 88.4% | released that day |
| 2 | Dec 11 | 19,650 rows (v1 + domain and diversity expansion) | `gemma-3-4b-pt` | 70.2% | not released |
| 3 | Dec 11 | 19,650 rows | `gemma-4-31b-it` | 65.1% | not released |
| 4 | Dec 16 | 1,000 rows, dataset v2 | `gemma-3-4b-pt` | 91.9% | **released** |
| 5 | Dec 16 | 119 real advisory rows + 1,000 expansion rows | `gemma-3-4b-pt` | 58.2% | not released |

Each win rate is measured against its own base model on its own held-out comparison set. The five numbers are therefore not directly comparable with each other, and run 3 in particular is beating a much stronger baseline.

## What the win rate is

Adaption's evaluator shows a base answer and an adapted answer to a model judge and records which one it prefers, over a comparison set drawn from the same distribution as the training data. The percentage is the share of comparisons the fine-tuned answer won.

It is not an accuracy measure. It does not check whether the advice is agronomically right. A base Gemma produces no coherent Hindi crop advisory at all, so a high preference rate is expected and says little about quality against a real advisory service.

## Run 2 and 3: why more data and a bigger model both lost

Run 2 expanded the 1,000-row dataset to 19,650 rows using the platform's domain and diversity expansion, at a cost of 190 credits. The augmented dataset contained rows from unrelated domains: immunology study summaries and a scheduling DSL among them. The win rate fell 18 points.

Run 3 repeated that data on `gemma-4-31b-it` and fell further. That is partly a baseline effect (a 31B base is harder to beat), so it is not evidence that a 4B model is better in absolute terms. It is evidence that neither change produced a gain worth releasing.

## Run 5: the real-corpus experiment, which failed

**What was built.** A corpus of real Hindi advisory documents: Madhya Pradesh Department of Farmer Welfare and Agriculture Development crop capsules (wheat, gram, soybean), IPM packages (wheat, soybean, mustard, gram, paddy), the rainfed paddy nutrient page, seed treatment page and the monthly rabi advisory; plus ICAR-CRRI's March advisory and ICAR-ISRI's insect pests bulletin. 14 documents, 79k characters, chunked into 119 source rows. Sources listed in [data/real-corpus-sources.md](data/real-corpus-sources.md).

**What was run.** Adaption Adaptive Data, instruction-dataset path, prompt auto-generated and completion taken from the source text, with the platform's House Special recipe set plus prompt deduplication and hallucination mitigation. A blueprint generated from written constraints enforced the safety rules (no doses or product names, no yield or price promises, KVK referral for chemical decisions, ask about earlier spraying).

**What it scored.** Source quality 4.0 (grade D, percentile 2.0) improved to 6.1 after adaptation, reported as +52.5% relative improvement. Grade and percentile for the adapted version are behind a paid plan, so they could not be read.

**What it trained to.** 58.2% win rate, against 91.9% for the released v2 model.

**Why it was dropped.** It lost on both judged metrics at once: 6.1 against 6.9 on dataset quality, 58.2% against 91.9% on win rate. Adaption also refuses to fine-tune below 1,000 rows, so 1,000 synthetic expansion rows were added to clear the floor, which means the result was never a pure real-data model. 119 real advisory chunks were too thin a signal, and the rows the adaptation produced read closer to document summaries than to farmer questions.

**Cost of the experiment.** 2 credits for the adaptation, 10 credits for the expansion rows. 12 credits total. The released model's own dataset cost 100 credits; the failed expansion cost 190.

## Why the dataset grade stayed at C

The quality score moved 6.2 to 6.9 and diversity 0.21 to 0.38, but the letter grade did not change. Adaption's documentation shows the grade improving through an adaptation run with its recipes (their worked example goes C to A), not through inventing a fresh dataset. Real advisory documents score lower still on the same metric: 4.0 before adaptation, 6.1 after. The letter grade is not a lever that another invent run would move.
