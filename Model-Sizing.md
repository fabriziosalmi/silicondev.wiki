# Which model fits your Mac

The bundled catalogue holds 60 models, and their listed sizes are the download size of the weights. What you need free at runtime is more than that.

## The arithmetic

**Weights** are what the catalogue lists. On top of them you need:

- **The KV cache**, which grows with context length and with how long a conversation gets. This is what turns a model that loaded fine into a model that stalls twenty messages later
- **Room for macOS and everything else you have open**

A workable rule: **keep at least a third of your RAM free beyond the weights**, and more if you use long contexts. Apple Silicon uses unified memory, so the model competes with your browser, your editor and the compositor for the same pool.

## Reading the catalogue against your Mac

Sizes below are the catalogue's own, grouped:

| Catalogue size | Models available | Comfortable on |
| --- | --- | --- |
| Under 2 GB | 13 | Any Apple Silicon Mac, 8 GB included |
| 2 to 6 GB | 18 | 16 GB |
| 6 to 12 GB | 10 | 16 GB is tight, 24 GB is comfortable |
| 12 to 25 GB | 13 | 32 GB |
| Over 25 GB | 5 | 64 GB and up |

Concretely: `Qwen 3.5 9B (4-bit)` is 5.5 GB and fine on 16 GB. `Qwen 3.6 27B (4-bit)` is 15.5 GB and wants 32 GB. The 70B-class models are over 25 GB and are a 64 GB machine's job.

The embedded `NanoCoder` at 0.4 GB ships with the app, so there is always something that runs.

## What "does not fit" looks like

Not an error message. macOS will swap, and the symptoms are:

- The first token takes tens of seconds
- Generation is slower than reading speed
- The whole machine becomes unresponsive, not just the app
- The fans, on a Mac that has them

If that happens, drop a size class or a quantisation level rather than waiting it out. Swapping model weights to an SSD is not a workload the machine recovers from gracefully.

## Quantisation

Most of the catalogue is 4-bit, which is the right default: roughly a quarter the memory of fp16, with quality loss that is real but modest for chat and code.

The app can also quantise to 4-bit or 8-bit itself. 8-bit costs about twice the memory of 4-bit for a modest quality gain. If you are choosing between a bigger model at 4-bit and a smaller one at 8-bit, the bigger model at 4-bit usually wins.

## Fine-tuning needs more than inference

Training holds the weights, the LoRA adapters, the optimiser state and the activations at once. **Budget noticeably more headroom than you need to chat with the same model**, and prefer a smaller base model for your first run: an adapter trained on a 4B model that finishes in an hour teaches you more than a 27B run that dies at epoch two.

QLoRA exists precisely for this: it trains against a quantised base and cuts the memory cost substantially.

## Practical starting points

| Your Mac | Chat with | Fine-tune |
| --- | --- | --- |
| 8 GB | Models under 2 GB | Very small models only, expect constraints |
| 16 GB | 2 to 6 GB comfortably | 4B class with QLoRA |
| 24 to 32 GB | Up to about 15 GB | 7B to 9B comfortably |
| 64 GB and up | Anything in the catalogue | Whatever you have patience for |

Start one class below what you think you can run. It is much easier to move up after seeing it work than to diagnose a machine that has started swapping.
