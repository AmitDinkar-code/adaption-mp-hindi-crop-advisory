# Model card: adaption_mp_hindi_crop_advisory

| | |
| --- | --- |
| Model | `amitdinkar/adaption_mp_hindi_crop_advisory` |
| Type | LoRA adapter |
| Base model | `google/gemma-3-4b-pt` |
| Language | Hindi (Devanagari) |
| Domain | Field-crop advisory, Madhya Pradesh, India |
| Trained on | Adaption AutoScientist (SFT, LoRA) |
| Hugging Face | https://huggingface.co/amitdinkar/adaption_mp_hindi_crop_advisory |
| Kaggle | https://www.kaggle.com/models/amitdinkar/adaption_mp_h-69d532fe-db9c-4cfd-8c89-c6d4813344e7 |

## What it does

Input is a farmer's question in Hindi about a field crop: a symptom, a sowing decision, irrigation timing, weeds, pests, a soil report, storage, or a plan for the season. Output is a short advisory in Hindi: sometimes two sentences, sometimes numbered steps, sometimes a week-by-week plan, sometimes a question back to the farmer when the description is genuinely ambiguous.

Twenty crops are covered, including soybean, wheat, gram, mustard, maize, paddy, arhar, urad, moong, groundnut, sesame, sugarcane, potato, onion, garlic, chilli, coriander, pea, lentil and linseed.

## Training

| | |
| --- | --- |
| Method | SFT with LoRA |
| LoRA | r=32, alpha=64, dropout=0 |
| Epochs | 6 |
| Learning rate | 5e-5, cosine, warmup 0.05 |
| Trainable modules | k_proj, up_proj, o_proj, q_proj, down_proj, v_proj, gate_proj |
| Training rows | 1,000 (775 used for training after splits) |
| Trained model id | `adaption_gemma_3_4b_pt_mp_hindi_crop_advisory_50e5adbf` |

The base model and the recipe were chosen by Adaption's AutoScientist. No domain or diversity expansion was applied to the released run.

## Evaluation

Adaption's comparison reports a **91.9% preference win** for this adapter over `google/gemma-3-4b-pt`, and 70% against the base model's 40% on the wider Agriculture category.

This is a model-judged preference rate on a small, in-distribution comparison set. It is not accuracy, not a field trial, and not evidence that the advice is correct for a real farm. See [EVAL_NOTES.md](EVAL_NOTES.md) for the full run history and what each number does and does not measure.

## Intended use

Demonstration and research: showing that dataset shape, not dataset size, drove the improvement on this task. It is not a substitute for extension services, and it should not be used to make chemical application decisions.

## Limitations

- Synthetic training data, graded C (quality 6.9, diversity 0.38) by Adaption's own evaluator.
- No agronomist or farmer has reviewed the outputs.
- A repeated bigha/acre clarifying question became a template across many answers.
- Some answers are generic enough to fit any crop.
- At least one reviewed row gives questionable advice (hoeing waterlogged soil, uprooting yellowed tomato plants).
- Safety rules were written into the data specification and spot-checked, not independently verified.
- Single language, single state.

## Usage

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base = "google/gemma-3-4b-pt"
adapter = "amitdinkar/adaption_mp_hindi_crop_advisory"

tokenizer = AutoTokenizer.from_pretrained(base)
model = AutoModelForCausalLM.from_pretrained(base, device_map="auto", torch_dtype="auto")
model = PeftModel.from_pretrained(model, adapter)

prompt = "सोयाबीन में पत्तियां पीली पड़ रही हैं, क्या करें?"
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
print(tokenizer.decode(model.generate(**inputs, max_new_tokens=300)[0], skip_special_tokens=True))
```
