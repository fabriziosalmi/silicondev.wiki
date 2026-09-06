# What the agent can do to your machine

The Code Workspace runs the NanoCore supervisor agent with these tools: `read_file`, `edit_file`, `patch_file`, `run_bash`, `spawn_worker`. Those are real capabilities on your filesystem, executed with your user's permissions.

The design takes that seriously, and it is worth knowing which parts are guardrails and which are conveniences.

## The guardrails

**Diffs wait for approval.** The agent generates a diff and does not write until you approve it. This is the main protection and the one to actually use: read the diff rather than approving on reflex. An agent that is right nine times out of ten trains you to stop reading at exactly the wrong moment.

**Air-gapped mode blocks outbound network calls during agent runs.** Turn it on when the agent is working on anything sensitive, or when you want to be certain a run is reproducible. It removes a whole category of question about what a generated command might have contacted.

**The Python sandbox** runs scripts in an isolated subprocess rather than in the app's process.

**Self-healing has a bound.** Bash failures are retried up to three times, then it escalates to you instead of looping. A retry limit is what keeps a failing command from becoming a runaway.

## What is not gated the same way

**`run_bash` executes shell commands.** The terminal feature is explicit about this too: direct bash execution through a PTY with streamed output. Whatever your user can do, a command can do, and a shell command is not reviewed as a diff before it runs.

That is not a criticism of the design, it is the nature of an agent with a shell. It does mean the useful mental model is: **the diff gate protects your files, and nothing protects you from a command you let run.**

**Subagent workers** get their own context and a subset of tools, and delegate real work. More agents means more actions to review, and review attention is finite.

## Working with it sensibly

1. **Open a project directory, not your home folder.** The agent works where you point it. Point it narrowly
2. **Use git, and commit before an agent session.** The strongest undo available is not in the app
3. **Read the diffs.** Especially the small ones. A one-line change to a config file is the easiest thing to approve without looking and among the easiest to get wrong
4. **Turn on air-gapped mode** for anything you would not want contacting the network
5. **Watch what `run_bash` is asked to do**, in the same way you would read a command before pasting it from a forum
6. **Treat MoA review as a second opinion, not an audit.** The Security, Performance and Syntax sub-agents review the proposed change with the same class of model that proposed it. Useful, and not a substitute for you

## MCP servers are third-party code

The app connects to stdio-transport MCP servers you add. An MCP server is a program on your machine with whatever capabilities its author gave it, and adding one is closer to installing a plugin than to configuring a setting.

Add servers you have reason to trust, prefer ones whose source you can read, and remember that a tool the model can call is a tool the model will eventually call at the wrong moment.

## The thing that is genuinely protected

Your data and your conversations stay on the machine. Inference and training are local, there is no telemetry, and there are no API keys because there is no service behind it. That is the property most tools in this space cannot offer, and it holds regardless of everything above.
