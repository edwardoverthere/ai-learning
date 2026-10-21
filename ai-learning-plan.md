# AI Engineering Learning Plan

A 17-week plan for an experienced fullstack engineer to go from "calling an AI API" to "orchestrating agents that build software, and picking, fine-tuning, and serving my own models for specific tasks."

Last revised October 2026. The June 2026 version treated agents as one phase near the end. Since then the tooling has shifted: coding agents run in parallel, in the background, and in the cloud, and the developer's job has moved from writing code to specifying, delegating, verifying, and iterating. This revision makes that the lens for the whole plan.

**Three principles for the whole plan:**

1. **Orchestration is the core skill.** Not just prompting: the full workflow of specification, delegation, verification, and iteration. Every project below is done by directing agents with explicit verification gates, so the workflow itself is what you practice.
2. **Build evals early (Week 6).** Every later phase reuses them to compare models, prompts, agents, and costs objectively.
3. **Anchor on real tasks from your job.** Automate your own pain points instead of doing tutorials.

---

## Week 1: Mental Model

No code this week. Build an accurate intuition of what an LLM actually does, and what an agent adds on top.

**Learn:**

- Tokens, context windows, and why they drive cost and latency
- Temperature/sampling and why outputs are non-deterministic
- Embeddings: text to vectors, cosine similarity
- Base model vs. instruct-tuned model vs. reasoning model
- An agent is a model in a loop with tools and a goal; a harness is everything around the loop (context, tools, permissions, checks) that makes it reliable

**Resources:**

- [ ] [Intro to Large Language Models, Andrej Karpathy](https://www.youtube.com/watch?v=zjkBMFhNj_g) (1 hr)
- [ ] [Deep Dive into LLMs like ChatGPT, Andrej Karpathy](https://www.youtube.com/watch?v=7xTGNNLPyMI) (3.5 hrs)
- [ ] [OpenAI Tokenizer playground](https://platform.openai.com/tokenizer): paste text, see tokens
- [ ] [Building Effective Agents, Anthropic](https://www.anthropic.com/research/building-effective-agents) (essential read; workflows vs. agents, the five composable patterns)
- [ ] [Sequoia Ascent 2026 summary, Andrej Karpathy](https://karpathy.bearblog.dev/sequoia-ascent-2026/): vibe coding raises the floor, agentic engineering raises the ceiling
- [ ] [What Is ChatGPT Doing… and Why Does It Work?, Stephen Wolfram](https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/) (optional, deeper)

Current progress:
https://youtu.be/zjkBMFhNj_g?si=zuDNiJvWIftKbb3U&t=1441

**Deliverable:** None. Watch, read, take notes.

---

## Weeks 2–3: Orchestrating Coding Agents

The highest-leverage skill, so it comes first. You use it for every project after this. The unit of work is no longer a function you write, it is a brief you hand to an agent plus the checks that tell you whether to trust the result.

**Week 2, Learn the loop: specification and delegation**

- **Specification:** what a good brief contains (goal, constraints, definition of done, what is out of scope, how to verify). Spec-driven development formalises this: constitution, spec, plan, tasks, implement.
- **Project memory:** `CLAUDE.md` and `AGENTS.md`. Keep them to things an agent cannot infer from the code: commands, conventions, gotchas. Bloated instruction files cost tokens and do not improve outcomes (see the ETH Zurich paper below).
- **Delegation:** subagents with their own context, tools, and model; background agents; worktree isolation so parallel agents cannot clobber each other; cloud sessions you can walk away from.
- **Model choice per role:** a cheap fast model (Haiku 5.5) for scouts and reviewers, a stronger one (Opus 5.5 or Fable 5.1) for the planner and for hard changes.

**Week 3, Learn the loop: verification and iteration**

- **Verification:** give the agent a way to check its own work (tests, typecheck, lint, a browser), then add checks it cannot skip: hooks that run lint after every edit and block the stop until tests pass, a fresh-context reviewer subagent, and your own review of the diff. Review is the bottleneck; treat it as the thing you design around.
- **Iteration:** when the agent gets something wrong, fix the harness (brief, memory file, hook, skill) rather than just the output, so the mistake cannot recur.
- **When not to delegate:** tasks you cannot verify, tasks where the spec would be longer than the code, and anything touching secrets or production without a human gate.
- **Orchestration primitives:** skills (`SKILL.md`, reusable instructions the agent loads on demand), plugins, plan mode, and multi-agent workflows where a script, not the chat, holds the plan.

**Resources:**

- [ ] [Claude Code best practices](https://code.claude.com/docs/en/best-practices) (start here; "give Claude a way to verify its work" and "add an adversarial review step")
- [ ] [Agentic Engineering Patterns, Simon Willison](https://simonwillison.net/guides/agentic-engineering-patterns/) (the practitioner handbook; the testing and QA chapters are the verification backbone)
- [ ] [Embracing the parallel coding agent lifestyle, Simon Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/): which tasks are safe to parallelise
- [ ] [My AI Adoption Journey, Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey): delegate small clear tasks, give agents a way to verify, fix `AGENTS.md` whenever the agent errs
- [ ] [The future of agentic coding: conductors to orchestrators, Addy Osmani](https://addyosmani.com/blog/future-agentic-coding/)
- [ ] [Agentic Code Review, Addy Osmani](https://addyosmani.com/blog/agentic-code-review/): tier review by risk, require evidence, one accountable human per merge
- [ ] [The Final Bottleneck, Armin Ronacher](https://lucumr.pocoo.org/2026/2/13/the-final-bottleneck/): once generation is cheap, review and accountability are the constraint
- [ ] [Exploring Generative AI, Birgitta Böckeler and colleagues](https://martinfowler.com/articles/exploring-gen-ai.html): read the context engineering, [harness engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html), and [TDD in the agent loop](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html) memos
- [ ] [Humans and Agents in Software Engineering Loops, Kief Morris](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html): humans on the loop improving the harness, not reviewing every output
- [ ] [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar): [context engineering](https://www.thoughtworks.com/radar/techniques/context-engineering) (Adopt), [feedback sensors for coding agents](https://www.thoughtworks.com/radar/techniques/feedback-sensors-for-coding-agents) (Trial), [spec-driven development](https://www.thoughtworks.com/radar/techniques/spec-driven-development) (Assess)
- [ ] [GitHub Spec Kit](https://github.com/github/spec-kit) (1.0 shipped August 2026) and [Kiro specs](https://kiro.dev/docs/specs/): two concrete spec-driven workflows; borrow the structure even if you do not adopt the tool
- [ ] [AGENTS.md](https://agents.md/) and the [ETH Zurich study of context files](https://arxiv.org/abs/2602.11988): the convention, and the evidence that long instruction files do not help

**Claude Code docs to have open:** [memory and CLAUDE.md](https://code.claude.com/docs/en/memory), [subagents](https://code.claude.com/docs/en/sub-agents), [hooks](https://code.claude.com/docs/en/hooks-guide), [skills](https://code.claude.com/docs/en/skills), [plugins](https://code.claude.com/docs/en/plugins/overview), [worktrees](https://code.claude.com/docs/en/worktrees), [workflows](https://code.claude.com/docs/en/workflows), [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [scheduled tasks](https://code.claude.com/docs/en/routines), [headless mode](https://code.claude.com/docs/en/headless). Other agents have the same shape: [Codex](https://learn.chatgpt.com/docs), [Cursor](https://cursor.com/docs/cloud-agent), [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent), [Gemini CLI subagents](https://developers.googleblog.com/en/subagents-have-arrived-in-gemini-cli/), [OpenCode](https://opencode.ai/docs/agents/). Learn the pattern, not the vendor.

### Sample Project 1: "Harnessed Repo"

Take a real repo you work in and turn it into one an agent can be trusted with. Keep a log of every time the agent got something wrong and what you changed in the harness.

- **Specify:** write a `CLAUDE.md` (or `AGENTS.md`) under 60 lines: commands, conventions, gotchas, and what "done" means for a change. Write a one-page spec for a real feature using the Spec Kit structure.
- **Delegate:** define two custom subagents in `.claude/agents/`: a read-only scout on a cheap model that maps the code, and a reviewer with a fresh context. Run the feature as a plan-then-implement session, with the implementation split into two parallel worktree-isolated agents.
- **Verify:** add a hook that runs lint and typecheck after every edit, and a stop hook that blocks completion until the test suite passes. Have the reviewer subagent read the diff before you do. Run a code review on the PR and compare its findings to yours.
- **Iterate:** every mistake in the log becomes a change to the memory file, a hook, or a skill. Package the recurring workflow (for example "add a migration") as a `SKILL.md`.
- **Measure:** time to a mergeable PR, number of review rounds, and how many mistakes the hooks caught before you saw them.

**Stretch:** write a multi-agent workflow that fans the feature's tasks out to parallel agents and runs a verifier on each result before merging, then compare it with the manual run.

---

## Weeks 4–5: Calling Models via APIs

The [Vercel AI SDK](https://ai-sdk.dev/) is the right entry point: it abstracts over providers (OpenAI, Anthropic, Google) so you learn concepts, not vendor quirks. Note the move since June 2026: docs now live at ai-sdk.dev, the current major is AI SDK 7 (ESM-only, Node 22+), `generateObject` is deprecated in favour of `output` on `generateText`, and `system` became `instructions`. Build on 7 and read the [7.0 migration guide](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0) if a tutorial looks older.

**Week 4, Learn:**

- `generateText` / `streamText` ([AI SDK Core overview](https://ai-sdk.dev/docs/ai-sdk-core/overview))
- Streaming to the browser with `useChat` from `@ai-sdk/react` ([AI SDK UI docs](https://ai-sdk.dev/docs/ai-sdk-ui/overview))
- Instructions vs. user messages, multi-turn conversation state
- Provider setup: [Anthropic](https://platform.claude.com/docs/en/home), [OpenAI](https://developers.openai.com/api/docs), [Google AI](https://ai.google.dev/gemini-api/docs)
- Current models ([Claude models overview](https://platform.claude.com/docs/en/models/overview)): `claude-fable-5-1` (strongest), `claude-opus-5-5` (default), `claude-sonnet-5-5`, `claude-haiku-5-5` (cheap, built for subagents). All have a 1M context window. Learn to pick by role and cost, not by picking the biggest.

**Week 5, Learn:**

- **Structured outputs** with `output: Output.object({ schema })` and [Zod](https://zod.dev/) schemas ([docs](https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data)): the single most useful primitive for a fullstack engineer, fuzzy input in, typed JSON out
- **Tool calling** ([docs](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling)): let the model invoke your functions; loops stop with `stopWhen: isStepCount(n)`
- **Prompt caching** ([Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)): why a stable prefix is the cheapest optimisation you will ever make

### Sample Project 2: "DB Chat"

A Next.js chat app where the model can answer questions about your data. Build it by orchestrating, not typing: spec it, delegate it to an agent in a worktree with the Project 1 hooks in place, review the diff.

- Scaffold with `npx create-next-app` + [`ai`](https://www.npmjs.com/package/ai) + [`@ai-sdk/anthropic`](https://www.npmjs.com/package/@ai-sdk/anthropic) + [`@ai-sdk/react`](https://www.npmjs.com/package/@ai-sdk/react) (or any provider)
- Chat UI with `useChat`, streaming responses
- One tool: `queryDatabase(sql)` against a local Postgres/SQLite with seed data (guard it: read-only user, statement allowlist)
- Second endpoint: `POST /api/extract`, takes free text (e.g. a pasted job posting or invoice) and returns a validated, typed object via `Output.object`

**Stretch:** add a second tool (e.g. `fetchWeather`) and watch the model chain tool calls.

---

## Week 6: Prompting + Evals

The skill gap between people who "use AI" and people who ship AI features is almost entirely here. Evals are also how you verify agents at scale, which is why this week comes before the agents phase.

**Learn:**

- Prompt structure: role, instructions, few-shot examples, output format, edge-case handling
- Prompts are code: version them, test them, review them
- **Evals**: a test suite for non-deterministic outputs: golden datasets, assertion-based checks, LLM-as-judge
- Error analysis: read the failures by hand before automating a judge

**Resources:**

- [ ] [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (the living reference for the 5-series models)
- [ ] [OpenAI Prompting guide](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [ ] [promptfoo](https://www.promptfoo.dev/docs/intro/): open-source eval runner, start here
- [ ] [Braintrust](https://www.braintrust.dev/docs): hosted alternative with tracing
- [ ] [AI Evals: Everything You Need to Know, Hamel Husain and Shreya Shankar](https://hamel.dev/blog/posts/evals-faq/) (essential read, September 2026, covers agentic workflows). The older [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) is still the best short argument for why.
- [ ] [Product Evals in Three Simple Steps, Eugene Yan](https://eugeneyan.com/writing/product-evals/)

### Sample Project 3: "Eval Harness"

Take the `/api/extract` endpoint from Project 2 and make it trustworthy.

- Write 20–30 test cases in a promptfoo config, including adversarial ones (missing fields, contradictory info, prompt injection attempts in the input text)
- Mix assertion types: exact-match on fields, JSON schema validation, LLM-as-judge for fuzzy criteria
- Run in CI (GitHub Action), and wire the same command into a stop hook so an agent cannot finish a change to the prompt with a lower score
- Change the prompt, watch scores move; try two different models, compare

---

## Weeks 7–8: RAG, Embeddings, and Agentic Search

Retrieval-Augmented Generation: giving the model your data at query time instead of hoping it knows it. One shift since June 2026: for code and docs, agents with `grep` and file-read tools often beat vector retrieval, because the loop plus verification compensates for weaker ranking. Learn both, and measure which wins for your corpus.

**Week 7, Learn:**

- Embedding APIs ([AI SDK `embed` / `embedMany`](https://ai-sdk.dev/docs/ai-sdk-core/embeddings), [OpenAI embeddings](https://developers.openai.com/api/docs/guides/embeddings))
- Chunking strategies and why naive fixed-size chunking fails
- [pgvector](https://github.com/pgvector/pgvector): start here since you know Postgres; skip dedicated vector DBs until you need them

**Week 8, Learn:**

- Hybrid search (vector + keyword/BM25) and reranking ([Cohere Rerank](https://docs.cohere.com/docs/rerank-overview))
- Agentic search: give the model search tools and let it iterate, instead of one-shot top-k retrieval
- When RAG is the wrong answer: small corpus, just put it in the (now 1M-token) context window

**Resources:**

- [ ] [pgvector tutorial (Supabase)](https://supabase.com/docs/guides/ai/vector-columns)
- [ ] [Chunking strategies (Pinecone guide)](https://www.pinecone.io/learn/chunking-strategies/): concepts apply regardless of vector store
- [ ] [Is grep all you need for RAG?, Doug Turnbull](https://softwaredoug.com/blog/2026/04/06/agentic-search-is-having-a-grep-moment) and the paper [Is Grep All You Need? How Agent Harnesses Reshape Agentic Search](https://arxiv.org/abs/2605.15184)
- [ ] [Stop Saying RAG Is Dead, Hamel Husain and Ben Clavié](https://hamel.dev/notes/llm/rag/not_dead.html): the counterweight

### Sample Project 4: "Chat With My Docs"

Doc Q&A over a real corpus you care about (company wiki export, a codebase's docs, your own notes).

- Ingest pipeline: load, chunk, embed, store in Postgres + pgvector
- Query: embed question, vector search top-k, (optional) rerank, put into the prompt with citations
- Answers must cite source chunks; render citations in the UI
- **Reuse Week 6 skills:** build a 15-question eval set, measure whether the right chunk was retrieved (retrieval eval) separately from answer quality (generation eval)
- **Agentic baseline:** give a `ToolLoopAgent` a keyword-search tool over the same corpus and run the same eval set. Keep whichever wins, or combine them.

**Stretch:** add hybrid search with Postgres full-text search and compare retrieval scores.

---

## Weeks 9–12: Agents, MCP, and Building Orchestration into Products

Weeks 2–3 taught you to orchestrate agents as a user. This phase teaches you to build the orchestration into your own products: the loop, the protocol, the multi-agent patterns, the harness, and the evals that tell you whether any of it works.

**Week 9, Learn the loop and the patterns:**

- The agent loop: model, tool call, result, model, until done
- `ToolLoopAgent` and loop control in the AI SDK ([agents docs](https://ai-sdk.dev/docs/agents/overview), [loop control](https://ai-sdk.dev/docs/agents/loop-control)); AI SDK 7 also has a `HarnessAgent` for driving Claude Code and Codex style harnesses from your own code ([harnesses docs](https://ai-sdk.dev/docs/ai-sdk-harnesses))
- Multi-agent patterns: orchestrator-worker, pipelines, parallel fan-out with a verifier on each result, generator and evaluator pairs
- When _not_ to use an agent: if the steps are known, a deterministic pipeline is better
- [ ] [How we built our multi-agent research system, Anthropic](https://www.anthropic.com/research/multi-agent-research-system)
- [ ] [Harness design for long-running application development, Anthropic](https://www.anthropic.com/research/harness-design-long-running-apps): planner, generator, and evaluator agents

**Week 10, Learn MCP:**

- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)**: the standard for exposing tools and data to models, now governed by the Agentic AI Foundation under the Linux Foundation
- The [2026-07-28 spec revision](https://modelcontextprotocol.io/specification/2026-07-28) made the protocol stateless and added multi round-trip requests and a formal extensions framework; read the [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) so older tutorials do not mislead you
- Build a server with the [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) (v2, now split into `@modelcontextprotocol/server` and `@modelcontextprotocol/client`) or [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- Consume MCP from your own app with [`@ai-sdk/mcp`](https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools)
- [ ] [Writing effective tools for agents, Anthropic](https://www.anthropic.com/research/writing-tools-for-agents)

**Week 11, Learn harnesses and context engineering:**

- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) (`@anthropic-ai/claude-agent-sdk`): Claude Code's loop, tools, hooks, subagents, and permissions as a library you host
- [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) (beta): the same thing hosted by Anthropic, with agents, environments, and sessions as API objects. Learn when hosting the sandbox yourself is worth it and when it is not.
- Context engineering: what goes in the window, when to compact, when to hand off to a fresh context, and how long-running agents survive restarts
- [ ] [Effective context engineering for AI agents, Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [ ] [Effective harnesses for long-running agents, Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [ ] [Agent Harness Engineering, Addy Osmani](https://addyosmani.com/blog/agent-harness-engineering/)

**Week 12, Learn agent evals and operations:**

- Trajectory evals (did it take sensible steps, call the right tools) vs. outcome evals (did the end state pass); pass@k vs. pass^k; code graders, model graders, human graders
- Human-in-the-loop approval, error recovery, agent observability (trace every step, not just every model call)
- [ ] [Demystifying evals for AI agents, Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (essential read)
- [ ] [promptfoo trajectory and trace assertions](https://www.promptfoo.dev/docs/configuration/expected-outputs/)
- [ ] [AI agent evaluation, Langfuse](https://langfuse.com/resources/engineering/ai-agent-evaluation)
- [ ] [Evaluating AI Agents at the Run, Trace, and Thread Level, LangChain](https://www.langchain.com/resources/agent-evals)

### Sample Project 5: "My MCP Server"

Expose something you own to any MCP client.

- MCP server with 2–3 tools over your own data (e.g. `search_notes`, `query_db`, an internal API wrapper), on the 2026-07-28 spec with Streamable HTTP
- Connect it to Claude Code and Cursor and use it in real work; also consume it from Project 2's app via `@ai-sdk/mcp`
- Add one resource and one prompt template to learn the full protocol surface
- Write the tool descriptions the way the "writing tools for agents" post recommends, then eval whether the model picks the right tool

### Sample Project 6: "Issue Triage Crew"

A small multi-agent system that does a real task end to end, built with the AI SDK or the Agent SDK.

- Input: a GitHub issue URL
- **Orchestrator:** classifies the issue and plans; fans out to **workers** in parallel (one searches the codebase with `grep` and file-read tools, one searches past issues and PRs, one checks the docs); a **verifier** agent with a fresh context checks each worker's claims against the repo before anything is combined
- Output: a fix plan as a draft comment, behind a human-approval gate before posting
- Cap steps, log every step with tracing, and set a budget per run
- **Eval:** 10 historical issues where you know the right answer; score the trajectory (did it look in the right files) and the outcome (was the plan right) separately. Compare the crew against a single agent with the same tools, on quality, cost, and latency.

**Stretch:** run it as a scheduled cloud task on new issues, or rebuild it on Managed Agents and compare the operational trade-offs.

---

## Weeks 13–14: Open Models, Run Locally

Now go below the API line.

**Week 13, Learn:**

- [Ollama](https://ollama.com/): one-command local inference (`ollama run gemma4:12b`); also see [LM Studio](https://lmstudio.ai/) for a GUI
- Model landscape: Qwen, Gemma, DeepSeek, Mistral, Llama families; instruct vs. base; dense vs. mixture-of-experts (a 35B MoE with 3B active parameters runs like a small model and answers like a bigger one)
- **Quantization** (Q4/Q8, [GGUF](https://huggingface.co/docs/hub/gguf)): the memory/speed/quality trade, this is what determines whether a model fits on your laptop
- Current local picks (October 2026): 7–14B class, [`gemma4:12b`](https://ollama.com/library/gemma4) or [`qwen3.5:9b`](https://ollama.com/library/qwen3.5); ~30B class, [`qwen3.8:27b`](https://ollama.com/library/qwen3.8), [`qwen3.6:27b-coding`](https://ollama.com/library/qwen3.6), or `qwen3.6:35b-a3b` (MoE, fast). Check the Ollama library for what is current when you get here; this list ages fast.

**Week 14, Learn:**

- Reading model cards on [Hugging Face](https://huggingface.co/models)
- Benchmarks and why to distrust them: use your own evals instead
- [Ollama's OpenAI-compatible API](https://docs.ollama.com/api/openai-compatibility)

### Sample Project 7: "Local vs. Frontier Showdown"

- Run a 7–14B instruct model locally with Ollama
- Point Project 2's app at it: with the AI SDK and an OpenAI-compatible provider it is a config change, not a rewrite
- Run your full Week 6 eval suite against: (a) the local model, (b) a frontier API model, (c) a cheap API model (Haiku 5.5)
- Produce a comparison table: quality score, p50 latency, cost per 1k requests
- Then try the local model as a worker or scout in Project 6 and see whether the crew's outcome eval holds up
- This one comparison teaches you more than any blog post

---

## Weeks 15–17: Picking, Fine-tuning, and Serving Models for Specific Tasks

The end goal: matching the right model to the right job, and running it yourself when it makes sense. Compressed from four weeks to three: stronger base models have raised the bar for when fine-tuning pays off, but the arc is still worth completing once.

**Week 15, Learn the decision framework and fine-tuning:**

- **Prompting, then RAG, then fine-tuning, in that order.** This still holds in 2026 ([OpenAI's accuracy optimisation guide](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy) lays it out). Fine-tune only when prompting a bigger model fails or unit economics demand a small model.
- The honest math: API vs. self-hosted cost crossover; when self-hosting is about privacy/latency rather than cost
- The **distillation pattern**: use a frontier model to generate labeled training data, fine-tune a small model on it
- LoRA/QLoRA concepts ([LoRA explained, Sebastian Raschka](https://magazine.sebastianraschka.com/p/practical-tips-for-finetuning-llms))
- Tools: [Unsloth](https://unsloth.ai/docs) (easiest, free Colab notebooks) or [Axolotl](https://docs.axolotl.ai)
- GPU rental: [RunPod](https://docs.runpod.io/) or [Modal](https://modal.com/docs) (see its [Unsloth fine-tune example](https://modal.com/docs/examples/unsloth_finetune)), or Google Colab. Do not buy hardware.

**Week 16, Learn serving:**

- [vLLM](https://docs.vllm.ai/): the standard for self-hosted throughput (batching, paged KV-cache, OpenAI-compatible server); [SGLang](https://docs.sglang.io/) is the main alternative
- Quantized serving options and GPU memory math

### Sample Project 8 (Weeks 15–17): "Distill a Task Model"

Pick one narrow, high-volume task from your actual work: ticket classification, log summarization, PII extraction, or the scout role from Project 6.

1. **Generate data:** use a frontier model to label ~1,000 examples (review a sample by hand)
2. **Fine-tune:** LoRA on a 3–12B model with Unsloth on a rented GPU
3. **Serve:** vLLM with the OpenAI-compatible endpoint ([Modal example](https://modal.com/docs/examples/llm_inference))
4. **Evaluate:** run your eval suite against the fine-tuned model vs. the frontier model
5. **Do the math:** cost per 1M requests, self-hosted vs. API

If the small model matches frontier quality on that one task at a fraction of the cost, you've completed the whole arc.

---

## Ongoing: Production Hardening

Weave these into every project above rather than treating them as a separate phase:

- **Security:** prompt injection, treat all model output, retrieved content, and tool results as untrusted input; scope tool permissions; agents with shell access raise the stakes. Read the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and [Simon Willison on prompt injection](https://simonwillison.net/series/prompt-injection/)
- **Observability:** trace every LLM call and every agent step: [Langfuse](https://langfuse.com/docs) (open source), [Braintrust](https://www.braintrust.dev/docs), or the [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/README.md) (still in development, but what the SDKs emit)
- **Cost/latency:** [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), model routing (cheap model first, escalate on failure), semantic caching, per-run budgets for agents
- **Reliability:** retries, fallback providers, timeouts, the model is just a flaky upstream dependency

## Ongoing: Orchestration Habits

The habits that make Weeks 2–3 stick. Revisit after every project.

- **Write the brief before the prompt.** Goal, constraints, definition of done, out of scope, and how the result will be verified. If you cannot say how you will verify it, you are not ready to delegate it.
- **Verify before you trust.** Read the diff, run the tests yourself once, and check the agent's claims against the evidence (did the test it says it ran actually run). Agents report in the same confident tone whether they are right or wrong.
- **Make the checks unskippable.** Hooks, CI, and eval gates catch what review misses, and they do not get tired.
- **Parallelise only what you can review.** Fan out independent, well-specified tasks (research, scouting, isolated features in worktrees). Review is the bottleneck, so more agents only help if the output is cheap to verify.
- **Do not delegate** work you cannot verify, work where the spec is longer than the code, exploratory design where you need the understanding yourself, or anything touching secrets or production without a human gate.
- **Fix the harness, not the output.** Every agent mistake is a missing line in the memory file, a missing hook, or a missing skill. Patch the cause so it cannot recur.
- **Spend models by role.** Cheap models for scouts, reviewers, and classification; strong models for planning and hard changes. Measure with your evals instead of guessing.
- **Keep memory files short.** Commands, conventions, gotchas. Nothing the agent can infer from the code.

---

## Schedule at a Glance

| Week    | Focus                                       | Project                                   |
| ------- | ------------------------------------------- | ----------------------------------------- |
| 1       | Mental model                                | none                                      |
| 2–3     | Orchestrating coding agents                 | 1: Harnessed Repo                         |
| 4–5     | APIs, structured outputs, tool calling      | 2: DB Chat                                |
| 6       | Prompting + evals                           | 3: Eval Harness                           |
| 7–8     | RAG, embeddings, agentic search             | 4: Chat With My Docs                      |
| 9–12    | Agents, MCP, orchestration in products      | 5: MCP Server, 6: Issue Triage Crew       |
| 13–14   | Local/open models                           | 7: Local vs. Frontier Showdown            |
| 15–17   | Fine-tuning + serving                       | 8: Distill a Task Model                   |
| Ongoing | Security, observability, cost, habits       | woven into all projects                   |

## Staying Current

- [Simon Willison's blog](https://simonwillison.net/): the best practitioner signal/noise ratio, and the agentic engineering guide gets updated in place
- [Anthropic engineering and research posts](https://www.anthropic.com/engineering): the harness, context engineering, and evals posts are the primary sources for the agents phase
- [Claude Code docs](https://code.claude.com/docs/en/overview) and the [AI SDK docs](https://ai-sdk.dev/docs): both changed major shape between June and October 2026; expect them to again
- [Exploring Generative AI on martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai.html): Birgitta Böckeler's memos are the most careful, evidence-first writing on agent workflows
- [Addy Osmani's blog](https://addyosmani.com/blog/): orchestration, harness engineering, and review practice
- [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar): twice a year, tells you what has moved from Assess to Adopt
- [Hamel Husain's blog](https://hamel.dev/): evals
- [Hugging Face model releases](https://huggingface.co/models?sort=trending): what's trending in open models
- [Latent Space podcast/newsletter](https://www.latent.space/): AI engineering focus
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/): how real engineering orgs are adopting agents, including the review bottleneck
