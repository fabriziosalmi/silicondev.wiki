# What fine-tuning will and will not do

LoRA and QLoRA training on your own Mac is the feature that distinguishes this app. It is also the feature most likely to disappoint, because of what people expect fine-tuning to be.

## What it is good at

**Format and style.** Making a model answer in your house style, always return JSON in your schema, use your terminology, keep a consistent tone. This is what LoRA does well and where a few hundred good examples change the output visibly.

**Task shaping.** Teaching a model the shape of a task it half-knows: classify into your categories, extract your fields, follow your review checklist.

**Preference alignment.** The DPO path here is nicely thought out: every diff you approve or reject in the Code Workspace is captured as a preference pair, and the DPO tab launches training on them. That means the training data is a by-product of using the tool, which is the only kind of dataset anyone actually collects.

## What it is not good at

**Teaching new facts.** A fine-tune is not a database. If the model needs to know your API, your product catalogue or last quarter's numbers, **use RAG**, which is built in. Trying to train facts in produces a model that says them with confidence in the wrong contexts and forgets them in the right ones.

**Making a small model smart.** Fine-tuning shapes behaviour; it does not add capability. A 1.7B model fine-tuned on excellent data is still a 1.7B model. If the base cannot do the reasoning, no adapter puts it there.

**Fixing a bad prompt.** Try the prompt first. It is free, immediate, and reversible, and it solves more cases than people expect.

## Dataset reality

- **Quality beats quantity, by a lot.** A few hundred consistent, correct examples beat ten thousand scraped ones. Every inconsistency in your data is a thing you are teaching
- **Consistency is the actual product.** If two examples handle the same case differently, you are training ambiguity
- **Hold some back.** Keep examples the model never sees during training, and check them afterwards. Loss going down is not the same as the model being better
- The app helps here: JSONL and CSV preview and editing, CSV to JSONL with chat templates, PII redaction through Presidio, and MCP-based generation

## Reading the loss curve

Real-time loss curves are shown during training. Two things to watch:

- **It goes down and then flattens.** Normal. Beyond the flattening you are mostly overfitting
- **It goes down suspiciously fast.** Often means the dataset is too small or too repetitive, and the model has memorised rather than learned

Neither tells you whether the output is good. **Only reading generated samples does that**, which is why the held-back examples matter.

## Hyperparameters, briefly

The visual configuration exposes LoRA rank, alpha, dropout and which layers to adapt, plus epochs, batch size and learning rate.

Sensible first run: leave rank and alpha at the defaults, use a small number of epochs, and change **one** thing at a time between runs. The temptation is to tune everything after a disappointing result, which guarantees you learn nothing about which change helped.

## Memory

Training holds weights, adapters, optimiser state and activations together, so it needs meaningfully more headroom than chatting with the same model. QLoRA trains against a quantised base and cuts that cost. See [Which model fits your Mac](Model-Sizing).

**Start small.** A 4B fine-tune that completes teaches you the pipeline. A 27B run that dies at the second epoch teaches you nothing, slowly.
