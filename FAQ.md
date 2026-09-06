# FAQ

### Does it work on my Intel Mac, or on Linux?

No. Apple Silicon, M1 or later, macOS 13 or newer. The engine is Apple's MLX, which does not exist on other platforms. There is no CUDA path either, so an NVIDIA GPU does not help.

### Does anything leave my machine?

Inference, training, your conversations and your datasets are local, with no telemetry and no API keys. Three things do reach the network, all of them by your choice:

- **Downloading a model** contacts Hugging Face
- **Web search** in chat contacts a search engine
- **An MCP server you add** does whatever its author wrote it to do

Air-gapped mode blocks outbound calls during agent runs when you want certainty.

### Which model should I start with?

Something small enough to be comfortable, so you learn the app rather than fighting swap. The embedded NanoCoder at 0.4 GB always works. On 16 GB, a 4-bit model in the 2 to 6 GB range is the sweet spot. See [Which model fits your Mac](Model-Sizing).

### It loaded the model and generation is glacial

Almost certainly memory pressure. Unified memory means the model shares RAM with everything else you have open. Close things, or drop a size class. If the whole machine is sluggish rather than just the app, it is swapping and will not recover on its own.

### Can I use my LM Studio or Ollama models?

Yes. Model management can scan local directories, including LM Studio, Ollama and the Hugging Face cache, so you are not re-downloading what you already have.

### Will fine-tuning teach the model about my documents?

No, and this is the most common wrong expectation. Fine-tuning shapes behaviour and format; it does not reliably install facts. For documents, use the RAG feature: create a collection and toggle context injection per conversation. See [What fine-tuning will and will not do](Fine-Tuning-Expectations).

### What is DPO doing with my approvals?

Every diff you approve or reject in the Code Workspace is captured as a preference pair, and the DPO tab launches training on those pairs. Your ordinary use of the tool builds the dataset, which is the only kind that gets collected in practice.

### Is the agent going to run commands on my machine?

Yes, that is what `run_bash` is. File writes go through a diff you approve first; shell commands do not have that gate. Work in a git repository you have committed, keep the working directory narrow, and read what it proposes. See [What the agent can do to your machine](Agent-Safety).

### What does air-gapped mode actually block?

Outbound network calls during agent runs. Use it when the agent is touching sensitive code, or when you want a run that cannot depend on anything external.

### Is it stable enough to rely on?

It is pre-v1.0 and the project says which parts are least settled: Terminal, Code Workspace and Notes are in active development and may change between releases. The stated bar for v1.0 is that all current features are solid, which is a more honest release criterion than a date.

### Where do I report a problem?

[Issues](https://github.com/fabriziosalmi/silicondev/issues). The project explicitly asks for them at this stage, and a bug report with the model, the Mac's RAM and what you were doing is worth more than a general description.

### Is it related to Silicon-Studio?

Yes, it is based on [Silicon-Studio](https://github.com/rileycleavenger/Silicon-Studio) by Riley Cleavenger, credited in the README.
