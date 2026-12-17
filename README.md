# MP Hindi crop-advisory model

A small fine-tuned model that answers farming questions in Hindi for smallholder field-crop farmers in Madhya Pradesh, built for the **Adaption Adaptive Intelligence Challenge** (track: *Build, Customize & Release Your Model*).

- Model weights: [Hugging Face](https://huggingface.co/amitdinkar/adaption_mp_hindi_crop_advisory) · [Kaggle](https://www.kaggle.com/models/amitdinkar/adaption_mp_h-69d532fe-db9c-4cfd-8c89-c6d4813344e7)
- Base model: `google/gemma-3-4b-pt`, LoRA adapter
- Result: **91.9% preference win** over the base model on Adaption's own comparison

This repository holds the **dataset specification, the evaluation notes and sample rows**. It does not contain training code, because there is none: training ran on Adaption's hosted AutoScientist platform, not on a local or cloud GPU job of mine. Nothing here is a reconstruction of a script that never existed.

## The problem

General models do not handle Hindi agronomy well. They miss local variety names, the vocabulary farmers actually use, and the sowing and irrigation windows that apply in Malwa, Nimar, Bundelkhand or Chambal. A farmer asking about yellowing soybean leaves gets either English-flavoured advice or an answer written for a different climate.

The goal was a narrow, useful model: input a farmer's question in colloquial Hindi, output a short advisory that names the crop and the growth stage, gives one concrete action for the week, and refuses the things that get farmers hurt.

## The dataset

1,000 synthetic Hindi instruction/response pairs, generated with Adaption's *Invent a Dataset* from a specification I wrote ([DATASET_SPEC.md](DATASET_SPEC.md)).

The specification is the interesting part. The first version of the dataset produced one template: almost every prompt began "[crop] की फसल में [symptom]…" and almost every answer was the same five sentences ending in the same three clauses. Adaption graded it C, with a diversity score of 0.21.

The rewrite stopped describing topics and started defining a space to cover: 24 question archetypes, 20 crops, seven fixed opening constructions, nine answer shapes, sentence counts from 2 to 10, four registers including Hinglish, and scenario axes so that no two rows share a situation. Diversity went from 0.21 to 0.38 and the quality score from 6.2 to 6.9.

Safety rules were written into the generation spec rather than checked afterwards: no chemical dose, concentration, product name or mixing instruction; no yield, price or mandi promise; no definite treatment for an unconfirmed diagnosis; a Krishi Vigyan Kendra or block agriculture officer referral wherever a chemical decision is involved; and a question about earlier spraying before further advice.

Sample rows, exactly as the platform displays them: [data/sample_rows.md](data/sample_rows.md).

## The training route

Everything ran on [Adaption](https://adaptionlabs.ai):

1. *Invent a Dataset* generated the 1,000 rows from the specification (100 credits).
2. *AutoScientist* chose the base model and the recipe and ran SFT with LoRA (free on a promotional voucher).
3. Adaption evaluated the result and reported a preference win rate against the base model.
4. Weights were exported to Hugging Face and Kaggle from the platform.

Recipe for the released run: LoRA r=32, alpha=64, dropout 0, 6 epochs, learning rate 5e-5 with a cosine schedule, warmup 0.05, all seven projection modules trainable.

## Results

| Run | Training data | Base model | Win rate over base |
| --- | --- | --- | --- |
| 1 (released Dec 11) | 1,000 rows, dataset v1 | `google/gemma-3-4b-pt` | 88.4% |
| 2 | 19,650 rows, v1 plus domain and diversity expansion | `google/gemma-3-4b-pt` | 70.2% |
| 3 | 19,650 rows, same data | `google/gemma-4-31b-it` | 65.1% |
| 4 (released Dec 16) | 1,000 rows, dataset v2 | `google/gemma-3-4b-pt` | 91.9% |

On Adaption's wider Agriculture category the adapted model wins 70% against the base model's 40%.

**What 91.9% is:** on Adaption's own comparison, a model judge preferred the fine-tuned model's answers over the base model's 91.9% of the time.

**What it is not:** an accuracy rate, a field trial, or evidence the advice is correct for a real farm. The comparison set is small, drawn from the same synthetic distribution as the training data, and judged by a model. A base Gemma has no Hindi crop-advisory behaviour at all, so a large gain over it is expected. Each run's win rate is measured against its own base on its own held-out set, so the four numbers are not directly comparable.

## What did not work

Recorded because it is the useful part.

**More data made it worse.** Expanding to 19,650 rows dropped the win rate from 88.4% to 70.2%. The expansion had pulled in rows from unrelated domains entirely — immunology study summaries and a scheduling DSL were both in the adapted set. A narrow behaviour diluted in a noisier pile. More rows were not the fix; a better specification was.

**A bigger base made it worse too.** `gemma-4-31b-it` on the same 19,650 rows scored 65.1%. A 31B base is a much harder baseline to beat, so this is not proof the smaller model is better in absolute terms, but there was no evidence the change helped.

**Real government advisory material scored worse than the synthetic data.** I built a second corpus from real Hindi advisory documents — Madhya Pradesh Department of Farmer Welfare and Agriculture Development crop capsules and IPM packages, plus ICAR-CRRI and ICAR-ISRI bulletins — 79k characters chunked into 119 rows, and ran it through Adaption's Adaptive Data recipes. Its own quality score improved from 4.0 to 6.1 (+52.5% relative), but the model trained on it scored a **58.2% win rate** against the released model's 91.9%, on a dataset that still graded below the synthetic v2 set (6.1 against 6.9). Adaption also refuses to fine-tune under 1,000 rows, so 1,000 synthetic expansion rows had to be added to clear the floor — it was never a pure real-data model. That route was dropped. Details in [EVAL_NOTES.md](EVAL_NOTES.md).

## Limits

- The dataset grade is still C. It is a better synthetic dataset, not a good one.
- A repeated closing question about whether the field is measured in bigha or acre appears in many answers. The specification forbids converting between them, and that became the new template.
- The hesitant voice-note style reads as manufactured in some rows.
- A review of a sample of rows found at least one piece of questionable advice: hoeing waterlogged soil and uprooting yellowed tomato plants.
- Several answers are generic enough to fit any crop.
- One language, no agronomist or farmer validation, and safety rules that were specified and spot-checked rather than independently evaluated.
- The headline number is a preference win rate against a weak base model, not accuracy.

## Layout

```
README.md                 this file
MODEL_CARD.md             model card for the released adapter
DATASET_SPEC.md           the specification used to generate dataset v2
EVAL_NOTES.md             every run, every number, and how each was read
data/sample_rows.md       sample prompt/completion pairs from the released dataset
data/real-corpus-sources.md  the real advisory documents used in the experiment that failed
```

## Licence

The adapter follows the terms that apply to `google/gemma-3-4b-pt`. Check the base model's licence before use.
