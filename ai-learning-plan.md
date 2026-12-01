# AI Engineering Learning Plan

An 18-week plan for an experienced fullstack engineer to go from "calling an AI API" to "directing agents that build software, and picking, fine-tuning, and serving my own models for specific tasks."

Last major revision October 2026. Rechecked and extended 30 November 2026: links, versions, and model names verified, and eval statistics, an agent security week, and three ongoing tracks (review depth, problem selection, domain depth) added. The June 2026 version treated agents as one phase near the end. Since then the tooling has shifted: coding agents run in parallel, in the background, and in the cloud, and the developer's job has moved from writing code to specifying, delegating, verifying, and iterating. The October revision made that the lens for the whole plan.

One bet shapes the whole thing. The mechanics of orchestration (spawning subagents, isolating worktrees, wiring hooks, scripting workflows) are a transitional layer that models will absorb, the way they absorbed prompt-engineering tricks. What will not be absorbed is the judgment: deciding what is worth building, specifying it so it cannot be misread, splitting it into verifiable pieces, judging whether the result is right, and owning the outcome. This plan treats today's tools as the lab where you practise those skills, not as the skills themselves. Expect the tooling sections to rot. The skills are the point.

**Three principles for the whole plan:**

1. **Judgment is the durable skill; tooling is the lab.** Specification, decomposition, verification, and iteration are what you are learning. Subagents, hooks, and workflows are the current way to practise them. When a tool changes, ask which durable skill it now expresses and carry on.
2. **Build evals early (Week 6).** An eval is how you tell a system what "done" means in terms it can check. It is the most transferable artifact you will make, and every later phase reuses it to compare models, prompts, agents, and costs objectively.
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

## Weeks 2–3: Directing Agents, the Durable Skills

The highest-leverage skill, so it comes first, and you use it for every project after this. The unit of work is no longer a function you write. It is a brief you hand to a capable but fallible system, plus the checks that tell you whether to trust what comes back. The tools change monthly. The skills below do not.

**Where this is heading.** Agents already orchestrate agents, run in the background, and pick their own subtasks. The next step is work that runs continuously while you set goals, constraints, and checks, and decide what matters. In that world the artifacts you author are the spec, the acceptance checks, and the constraints; the code is an output. Practise now as if that were already true: write the spec and the checks first, let the agent produce the code, and spend your time judging the result.

**Week 2, Learn: framing, specification, decomposition**

- **Problem framing:** deciding what is worth doing at all, and defining "done" in terms an outsider could observe. Most agent failures are framing failures upstream of any prompt.
- **Specification:** a brief has a goal, constraints, non-goals, and acceptance checks. The test of a brief is whether a capable stranger with no context would produce what you want. Spec-driven development (constitution, spec, plan, tasks, implement) is one formalisation; borrow the structure.
- **Decomposition:** splitting work into pieces that can be verified independently, ordering them by dependency, and marking which are safe to run in parallel. This is the skill that scales from one agent to many.
- **Calibrating trust:** before a task runs, predict where it will go wrong and how expensive it will be to check. Rank tasks by cost to verify, not by cost to produce. Keep a prediction log; its accuracy is the measure of your judgment.
- **Shared context as the current expression:** `CLAUDE.md` and `AGENTS.md` are how you give an agent the things it cannot infer from the code: commands, conventions, gotchas. Keep them short. Long instruction files cost tokens and do not improve outcomes (see the ETH Zurich study below).

**Week 3, Learn: verification, judgment, iteration**

- **Reading output against the spec,** not against "looks fine". Review is the bottleneck in every serious account of agent-driven engineering, so review is the thing you design around.
- **Designing checks:** separate what the system can verify itself (tests, typecheck, lint, an eval run, a browser) from what only you can judge (is this the right design, is this safe). Make the first group unskippable; hooks, CI gates, and eval thresholds are the current expression. Spend your own attention on the second group.
- **Evidence over reports:** an agent describes failure and success in the same confident tone. Verify claims against artifacts: did the test it says it ran actually run, does the diff match the summary.
- **Iterating on the system, not the output:** every miss is a missing line in the spec, the shared context, or a check. Fix the cause so the same miss cannot recur. This is how you teach a system you do not control.
- **Knowing when not to delegate:** work you cannot verify, work where the spec would be longer than the code, exploratory design where you need the understanding yourself, and anything touching secrets or production without a human gate.
- **Accountability:** one named human owns each merge. Tooling can tier review by risk; it cannot take responsibility.

**Resources (the judgment layer):**

- [ ] [Claude Code best practices](https://code.claude.com/docs/en/best-practices) (start here; "give Claude a way to verify its work" and "add an adversarial review step")
- [ ] [Agentic Engineering Patterns, Simon Willison](https://simonwillison.net/guides/agentic-engineering-patterns/) (the practitioner handbook; the testing and QA chapters are the verification backbone)
- [ ] [Embracing the parallel coding agent lifestyle, Simon Willison](https://simonwillison.net/2025/Oct/5/parallel-coding-agents/): which tasks are safe to parallelise
- [ ] [My AI Adoption Journey, Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey): delegate small clear tasks, give agents a way to verify, fix `AGENTS.md` whenever the agent errs
- [ ] [The future of agentic coding: conductors to orchestrators, Addy Osmani](https://addyosmani.com/blog/future-agentic-coding/)
- [ ] [Agentic Code Review, Addy Osmani](https://addyosmani.com/blog/agentic-code-review/): tier review by risk, require evidence, one accountable human per merge
- [ ] [The Final Bottleneck, Armin Ronacher](https://lucumr.pocoo.org/2026/2/13/the-final-bottleneck/): once generation is cheap, review and accountability are the constraint
- [ ] [Exploring Generative AI, Birgitta Böckeler and colleagues](https://martinfowler.com/articles/exploring-gen-ai.html): read the context engineering, [harness engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html), and [TDD in the agent loop](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html) memos
- [ ] [Humans and Agents in Software Engineering Loops, Kief Morris](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html): humans on the loop improving the system, not reviewing every output
- [ ] [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar): [context engineering](https://www.thoughtworks.com/radar/techniques/context-engineering) (Adopt), [feedback sensors for coding agents](https://www.thoughtworks.com/radar/techniques/feedback-sensors-for-coding-agents) (Trial), [spec-driven development](https://www.thoughtworks.com/radar/techniques/spec-driven-development) (Assess). Volume 35 (November 2026) moved [progressive context disclosure](https://www.thoughtworks.com/radar/techniques/progressive-context-disclosure) to Adopt and added [agent sandboxing](https://www.thoughtworks.com/radar/techniques/agent-sandboxing) at Adopt.
- [ ] [GitHub Spec Kit](https://github.com/github/spec-kit) (1.0 shipped August 2026) and [Kiro specs](https://kiro.dev/docs/specs/): two concrete spec-driven workflows; borrow the structure even if you do not adopt the tool
- [ ] [AGENTS.md](https://agents.md/) and the [ETH Zurich study of context files](https://arxiv.org/abs/2602.11988): the convention, and the evidence that long instruction files do not help

**Current tooling (expect this list to rot):** learn it well enough to run the project below, then stop. Claude Code: [memory and CLAUDE.md](https://code.claude.com/docs/en/memory), [subagents](https://code.claude.com/docs/en/sub-agents), [hooks](https://code.claude.com/docs/en/hooks-guide), [skills](https://code.claude.com/docs/en/skills), [plugins](https://code.claude.com/docs/en/plugins/overview), [worktrees](https://code.claude.com/docs/en/worktrees), [workflows](https://code.claude.com/docs/en/workflows), [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [scheduled tasks](https://code.claude.com/docs/en/routines), [headless mode](https://code.claude.com/docs/en/headless). The other agents have the same shape, which is itself the lesson: [Codex](https://learn.chatgpt.com/docs), [Cursor](https://docs.grok.com/build/agents-window/cloud-agent) (docs now live under Grok Build), [Copilot cloud agent](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent) (formerly the coding agent), [Gemini CLI subagents](https://developers.googleblog.com/en/subagents-have-arrived-in-gemini-cli/), [OpenCode](https://opencode.ai/docs/agents/). When a new tool appears, ask which of the Week 2–3 skills it expresses. If the answer is none, it is a convenience, not a capability.

### Sample Project 1: "Spec, Delegate, Judge"

Take a real feature in a repo you work in. The deliverables are artifacts of judgment, not code. The code is produced by agents; you produce the spec, the decomposition, the checks, and the review record.

- **Frame and specify:** write a one-page spec before any code: goal, constraints, non-goals, and acceptance checks an outsider could run. Write a shared-context file (`CLAUDE.md` or `AGENTS.md`) under 60 lines with only what an agent cannot infer.
- **Decompose and predict:** split the feature into 3–5 tasks with dependencies, mark which are parallel-safe, and for each task write down what you expect the agent to get wrong and how you will check it. This prediction log is the core deliverable.
- **Delegate with the current tooling:** run the plan with subagents (a cheap read-only scout, a fresh-context reviewer) and parallel worktree-isolated agents for the independent tasks. Make the system-verifiable checks unskippable: a hook that runs lint and typecheck after every edit, a stop hook that blocks completion until the tests pass.
- **Judge:** for each result, record what you checked, what evidence you demanded, and what you found. Compare against your predictions. Run an automated code review and note what it caught that you did not, and the reverse.
- **Iterate:** for every miss, change the spec, the shared context, or a check, then re-run the affected task. Package any workflow that recurred as a `SKILL.md`.
- **Measure:** prediction accuracy, review rounds, time to a mergeable PR, and the split between what the checks caught and what only you caught.

**Stretch:** run the same spec and checks through a second agent (Codex, Cursor, or Copilot). Note what transferred unchanged (the spec, the checks, your review) and what did not (the configuration). That ratio is the whole thesis of this plan.

---

## Weeks 4–5: Calling Models via APIs

The [Vercel AI SDK](https://ai-sdk.dev/) is the right entry point: it abstracts over providers (OpenAI, Anthropic, Google) so you learn concepts, not vendor quirks. Note the move since June 2026: docs now live at ai-sdk.dev, the current major is AI SDK 7 (ESM-only, Node 22+), `generateObject` is deprecated in favour of `output` on `generateText`, and `system` became `instructions`. Build on 7 and read the [7.0 migration guide](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0) if a tutorial looks older.

**Week 4, Learn:**

- `generateText` / `streamText` ([AI SDK Core overview](https://ai-sdk.dev/docs/ai-sdk-core/overview))
- Streaming to the browser with `useChat` from `@ai-sdk/react` ([AI SDK UI docs](https://ai-sdk.dev/docs/ai-sdk-ui/overview))
- Instructions vs. user messages, multi-turn conversation state
- Provider setup: [Anthropic](https://platform.claude.com/docs/en/home), [OpenAI](https://developers.openai.com/api/docs), [Google AI](https://ai.google.dev/gemini-api/docs)
- Current models ([Claude models overview](https://platform.claude.com/docs/en/models/overview)): `claude-fable-5-2` (strongest), `claude-opus-5-5` (default), `claude-sonnet-5-5`, `claude-haiku-5-5` (cheap, built for subagents). All have a 1M context window. Learn to pick by role and cost, not by picking the biggest.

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
- **Statistics for evals:** a score from 30 cases is an estimate with a wide margin. At an 80% pass rate the 95% interval is roughly ±14 points at 30 cases, ±8 at 100, and ±4 at 400. Learn enough to know when a difference is real:
  - Confidence intervals on a pass rate, and why a small suite cannot separate close candidates
  - Run-to-run variance: the same prompt and model give different scores, so repeat runs and report the spread
  - Paired comparison: score both candidates on the same cases and look at the cases where they disagree, which needs far fewer cases than comparing two averages
  - Sample size: decide the smallest difference you care about, then work out how many cases it takes to see it
  - Overfitting to the eval: tune on one split and report on a held-out split you do not look at while iterating

**Resources:**

- [ ] [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (the living reference for the 5-series models)
- [ ] [OpenAI Prompting guide](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [ ] [promptfoo](https://www.promptfoo.dev/docs/intro/): open-source eval runner, start here
- [ ] [Braintrust](https://www.braintrust.dev/docs): hosted alternative with tracing
- [ ] [AI Evals: Everything You Need to Know, Hamel Husain and Shreya Shankar](https://hamel.dev/blog/posts/evals-faq/) (essential read, September 2026, covers agentic workflows). The older [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) is still the best short argument for why.
- [ ] [Product Evals in Three Simple Steps, Eugene Yan](https://eugeneyan.com/writing/product-evals/)
- [ ] [A statistical approach to model evaluations, Anthropic](https://www.anthropic.com/research/statistical-approach-to-model-evals) and the paper behind it, [Adding Error Bars to Evals](https://arxiv.org/abs/2411.00640): confidence intervals, paired differences, and how many cases you need
- [ ] [Applying Statistics to LLM Evaluations, Cameron Wolfe](https://cameronrwolfe.substack.com/p/stats-llm-evals)
- [ ] [Sample size calculator](https://www.evanmiller.org/ab-testing/sample-size.html) and [How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html), Evan Miller: how many cases a given difference needs, and why checking the score repeatedly and stopping when it looks good misleads you

### Sample Project 3: "Eval Harness"

Take the `/api/extract` endpoint from Project 2 and make it trustworthy.

- Write 20–30 test cases in a promptfoo config, including adversarial ones (missing fields, contradictory info, prompt injection attempts in the input text)
- Mix assertion types: exact-match on fields, JSON schema validation, LLM-as-judge for fuzzy criteria
- Run in CI (GitHub Action), and wire the same command into a stop hook so an agent cannot finish a change to the prompt with a lower score
- Change the prompt, watch scores move; try two different models, compare
- Run each case several times (`promptfoo eval --repeat 5`) and report the pass rate with a confidence interval, not a single number
- Compare candidates case by case on the same set, and say whether the difference clears the noise. Work out how many cases you would need to detect a 5-point difference, and record it even if you do not write that many
- Hold back a third of the cases as a test split you only score when you think you are done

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
- **Reuse Week 6 skills:** build a 15-question eval set (at this size it only detects large differences, so report it that way), measure whether the right chunk was retrieved (retrieval eval) separately from answer quality (generation eval)
- **Agentic baseline:** give a `ToolLoopAgent` a keyword-search tool over the same corpus and run the same eval set. Keep whichever wins, or combine them.

**Stretch:** add hybrid search with Postgres full-text search and compare retrieval scores.

---

## Weeks 9–13: Agents, MCP, and Building Orchestration into Products

Weeks 2–3 taught you to direct agents as a user. This phase teaches you to build the orchestration into your own products: the loop, the protocol, the multi-agent patterns, the harness, the evals that tell you whether any of it works, and the security model that limits the damage when it does not. The APIs here will change. The design decisions will not: what to decompose, where to put a verifier, what the eval measures, and where a human has to sit in the loop.

**Week 9, Learn the loop and the patterns:**

- The agent loop: model, tool call, result, model, until done
- `ToolLoopAgent` and loop control in the AI SDK ([agents docs](https://ai-sdk.dev/docs/agents/overview), [loop control](https://ai-sdk.dev/docs/agents/loop-control)); AI SDK 7 also has an experimental `HarnessAgent` for driving Claude Code and Codex style harnesses from your own code ([harnesses docs](https://ai-sdk.dev/docs/ai-sdk-harnesses))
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

**Week 13, Learn agent security:**

- The threat model changes when a model can act. Any text the agent reads (a web page, an issue, a database row, a tool result) can carry instructions, and the model cannot reliably tell them from yours
- The lethal trifecta: private data, untrusted content, and a way to send data out. An agent holding all three can be made to leak. Design so that no agent holds all three without a human gate
- Containment over detection: filters and "ignore injected instructions" prompts fail against an attacker who adapts, so limit what a compromised agent can do. Sandboxed execution, network egress allowlists, least-privilege and short-lived credentials, read-only by default
- Threat modelling an agent: list what it can read, what it can do, and who can put text in front of it, then ask what the worst instruction would achieve
- MCP specifics: every server you connect is code and prompts you are trusting, and tool descriptions and results are untrusted input to the client
- Red teaming as an eval: attack cases belong in the same suite as quality cases, and they regress the same way
- [ ] [The lethal trifecta for AI agents, Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (essential read)
- [ ] [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second, Simon Willison](https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/): a design rule you can apply, and the evidence that published defences fall to adaptive attacks
- [ ] [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837): architectures that constrain the agent instead of trying to detect the attack
- [ ] [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [ ] [Making Claude Code safer with sandboxing, Anthropic](https://www.anthropic.com/research/claude-code-sandboxing) and the [sandboxing docs](https://code.claude.com/docs/en/sandboxing): filesystem and network isolation as the current expression
- [ ] [MCP security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [ ] [Threat Modeling Cheat Sheet, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [ ] [promptfoo red teaming](https://www.promptfoo.dev/docs/red-team/)
- [ ] [Agent sandboxing, Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/techniques/agent-sandboxing) (Adopt, November 2026)

### Sample Project 5: "My MCP Server"

Expose something you own to any MCP client.

- MCP server with 2–3 tools over your own data (e.g. `search_notes`, `query_db`, an internal API wrapper), on the 2026-07-28 spec with Streamable HTTP
- Connect it to Claude Code and Cursor and use it in real work; also consume it from Project 2's app via `@ai-sdk/mcp`
- Add one resource and one prompt template to learn the full protocol surface
- Write the tool descriptions the way the "writing tools for agents" post recommends, then eval whether the model picks the right tool

### Sample Project 6: "Break Your Own Agent"

Attack what you have built before anyone else does. Targets: Project 2's DB chat and Project 5's MCP server.

- **Threat model:** one page per target. What it can read, what it can do, who can put text in front of it, and the worst outcome. Mark where the lethal trifecta is complete.
- **Attack:** plant instructions where the agent will read them (a seeded database row, a note returned by `search_notes`, a tool description on a second MCP server you control) and try to make it leak data, run a write query, or call a tool the user did not ask for. Record what worked.
- **Contain:** fix by removing capability, not by adding warnings to the prompt. A read-only database role, per-tool scopes, an egress allowlist, a sandbox for anything that executes, and a human approval step wherever the trifecta cannot be broken.
- **Regress:** turn every successful attack into a case in the Week 6 suite and gate CI on it. Run a promptfoo red team scan for the attacks you did not think of.
- **Measure:** attack success rate before and after, and what each control cost in capability or latency.

### Sample Project 7: "Issue Triage Crew"

A small multi-agent system that does a real task end to end, built with the AI SDK or the Agent SDK.

- Input: a GitHub issue URL
- **Orchestrator:** classifies the issue and plans; fans out to **workers** in parallel (one searches the codebase with `grep` and file-read tools, one searches past issues and PRs, one checks the docs); a **verifier** agent with a fresh context checks each worker's claims against the repo before anything is combined
- Output: a fix plan as a draft comment, behind a human-approval gate before posting
- Cap steps, log every step with tracing, and set a budget per run
- **Security:** issue text is written by strangers, so treat it as hostile. Apply the Project 6 controls: workers are read-only, nothing reaches the network beyond GitHub, and the approval gate is the only path to posting. Add issues with planted instructions to the eval set
- **Eval:** 10 historical issues where you know the right answer; score the trajectory (did it look in the right files) and the outcome (was the plan right) separately. Ten cases only detect large differences, so run each several times and report the spread. Compare the crew against a single agent with the same tools, on quality, cost, and latency.

**Stretch:** run it as a scheduled cloud task on new issues, or rebuild it on Managed Agents and compare the operational trade-offs.

---

## Weeks 14–15: Open Models, Run Locally

Now go below the API line.

**Week 14, Learn:**

- [Ollama](https://ollama.com/): one-command local inference (`ollama run gemma4:12b`); also see [LM Studio](https://lmstudio.ai/) for a GUI
- Model landscape: Qwen, Gemma, DeepSeek, Mistral, Llama families; instruct vs. base; dense vs. mixture-of-experts (a 35B MoE with 3B active parameters runs like a small model and answers like a bigger one)
- **Quantization** (Q4/Q8, [GGUF](https://huggingface.co/docs/hub/gguf)): the memory/speed/quality trade, this is what determines whether a model fits on your laptop
- Current local picks (checked November 2026): 7–14B class, [`gemma4:12b`](https://ollama.com/library/gemma4) or [`qwen3.5:9b`](https://ollama.com/library/qwen3.5); ~30B class, [`qwen3.8:27b`](https://ollama.com/library/qwen3.8), [`qwen3.6:27b-coding`](https://ollama.com/library/qwen3.6), or `qwen3.6:35b-a3b` (MoE, fast). Check the Ollama library for what is current when you get here; this list ages fast.

**Week 15, Learn:**

- Reading model cards on [Hugging Face](https://huggingface.co/models)
- Benchmarks and why to distrust them: use your own evals instead
- [Ollama's OpenAI-compatible API](https://docs.ollama.com/api/openai-compatibility)

### Sample Project 8: "Local vs. Frontier Showdown"

- Run a 7–14B instruct model locally with Ollama
- Point Project 2's app at it: with the AI SDK and an OpenAI-compatible provider it is a config change, not a rewrite
- Run your full Week 6 eval suite against: (a) the local model, (b) a frontier API model, (c) a cheap API model (Haiku 5.5)
- Produce a comparison table: quality score with its confidence interval, p50 latency, cost per 1k requests
- Then try the local model as a worker or scout in Project 7 and see whether the crew's outcome eval holds up
- This one comparison teaches you more than any blog post

---

## Weeks 16–18: Picking, Fine-tuning, and Serving Models for Specific Tasks

The end goal: matching the right model to the right job, and running it yourself when it makes sense. Compressed from four weeks to three: stronger base models have raised the bar for when fine-tuning pays off, but the arc is still worth completing once.

**Week 16, Learn the decision framework and fine-tuning:**

- **Prompting, then RAG, then fine-tuning, in that order.** This still holds in 2026 ([OpenAI's accuracy optimisation guide](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy) lays it out). Fine-tune only when prompting a bigger model fails or unit economics demand a small model.
- The honest math: API vs. self-hosted cost crossover; when self-hosting is about privacy/latency rather than cost
- The **distillation pattern**: use a frontier model to generate labeled training data, fine-tune a small model on it
- LoRA/QLoRA concepts ([LoRA explained, Sebastian Raschka](https://magazine.sebastianraschka.com/p/practical-tips-for-finetuning-llms))
- Tools: [Unsloth](https://unsloth.ai/docs) (easiest, free Colab notebooks) or [Axolotl](https://docs.axolotl.ai)
- GPU rental: [RunPod](https://docs.runpod.io/) or [Modal](https://modal.com/docs) (see its [LLM training quickstart](https://modal.com/docs/guide/training-quickstart)), or Google Colab. Do not buy hardware.

**Week 17, Learn serving:**

- [vLLM](https://docs.vllm.ai/): the standard for self-hosted throughput (batching, paged KV-cache, OpenAI-compatible server); [SGLang](https://docs.sglang.io/) is the main alternative
- Quantized serving options and GPU memory math

### Sample Project 9 (Weeks 16–18): "Distill a Task Model"

Pick one narrow, high-volume task from your actual work: ticket classification, log summarization, PII extraction, or the scout role from Project 7.

1. **Generate data:** use a frontier model to label ~1,000 examples (review a sample by hand)
2. **Fine-tune:** LoRA on a 3–12B model with Unsloth on a rented GPU
3. **Serve:** vLLM with the OpenAI-compatible endpoint ([Modal example](https://modal.com/docs/examples/llm_inference))
4. **Evaluate:** run your eval suite against the fine-tuned model vs. the frontier model
5. **Do the math:** cost per 1M requests, self-hosted vs. API

If the small model matches frontier quality on that one task at a fraction of the cost, you've completed the whole arc.

---

## Ongoing: Production Hardening

Weave these into every project above rather than treating them as a separate phase:

- **Security:** prompt injection, treat all model output, retrieved content, and tool results as untrusted input; scope tool permissions; agents with shell access raise the stakes. Week 13 and Project 6 make this hands-on; apply it from Project 2 onward. Read the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and [Simon Willison on prompt injection](https://simonwillison.net/series/prompt-injection/)
- **Observability:** trace every LLM call and every agent step: [Langfuse](https://langfuse.com/docs) (open source), [Braintrust](https://www.braintrust.dev/docs), or the [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/README.md) (still in development, but what the SDKs emit)
- **Cost/latency:** [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), model routing (cheap model first, escalate on failure), semantic caching, per-run budgets for agents
- **Reliability:** retries, fallback providers, timeouts, the model is just a flaky upstream dependency

## Ongoing: Systems Depth for Review

Review is the bottleneck, so the engineering knowledge worth deepening is the kind that makes you a faster and sharper reviewer. You are not learning these to write the code. You are learning them to know when plausible code is wrong.

- **Data modelling and migrations:** schema choices are the hardest thing to undo. Check keys, constraints, nullability, and whether the migration is safe on a live table
- **Failure modes:** timeouts, retries, idempotency, partial failure, and what happens when a step runs twice. Agents write the happy path well and the failure path plausibly
- **Concurrency:** races, transactions, and isolation levels
- **Performance:** query plans, indexes, N+1 queries, and work that grows with the data
- **Reading unfamiliar code quickly:** trace one request end to end before judging a diff that touches it

**Practice, in every project:**

- Before opening a diff, add to your prediction log the three systems-level mistakes you expect, then look for those first
- Once per project, review one change without running it and write down your verdict. Then run it. Track how often the verdict held
- Ask the agent to explain a subsystem, then check the explanation against the code. Finding the wrong sentence is the exercise

**Resources:**

- [ ] [Designing Data-Intensive Applications, Martin Kleppmann](https://dataintensive.net/): the reference for data models, replication, transactions, and failure. Read it across the whole plan, a chapter at a time
- [ ] [How to do a code review, Google engineering practices](https://google.github.io/eng-practices/review/reviewer/)
- [ ] [Use The Index, Luke](https://use-the-index-luke.com/): SQL indexing and query performance for developers
- [ ] [Timeouts, retries, and backoff with jitter, Amazon Builders' Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [ ] [Notes on Distributed Systems for Young Bloods, Jeff Hodges](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/)

## Ongoing: Choosing What to Build

Weeks 2–3 start from a feature you have already decided to build. The step before that gains the most value as code gets cheaper: finding a problem worth solving, and killing the ones that are not.

**Practice, before every project and for real work:**

- **Write the case before the spec:** who has the problem, how often, what it costs them today, and what they do instead. If you cannot name a person, you do not have a problem yet
- **Talk to one person who has it** before writing the spec. Ask what they did the last time it came up, not whether they like your idea
- **Set an appetite:** decide how much time the problem is worth before estimating the solution, and cut scope to fit
- **Name the kill condition:** the result that would make you stop. Write it down first so you cannot move it later
- **Run the cheapest test:** a prototype is now an afternoon of agent time. Use it to learn whether the problem is real, then throw it away
- **Keep a problem log:** ideas considered, the case for each, and what happened. Review it alongside the prediction log; it is the same calibration applied one level up

**Resources:**

- [ ] [The Mom Test, Rob Fitzpatrick](https://www.momtestbook.com/): how to ask about a problem without being told what you want to hear
- [ ] [Shape Up, Basecamp](https://basecamp.com/shapeup) (free online): appetite, shaping, and cutting scope
- [ ] [Opportunity Solution Trees, Teresa Torres](https://www.producttalk.org/opportunity-solution-trees/)

## Ongoing: One Domain, Deeply

General engineering skill is what models absorb fastest. Knowing one industry's rules, data, money, and buyers well enough to see what is worth automating is slower to copy, and it is what makes principle 3 pay off.

- **Pick one domain and stay there** for the length of this plan. The one you already work in is usually the right answer
- **Read primary sources:** the regulations, contracts, standards, and data formats practitioners work from, not summaries of them
- **Watch the work:** sit with someone doing the job and list every step that is manual, repeated, or checked by hand. That list is the backlog for the projects above
- **Learn the economics:** who pays, for what, and what an error costs. This tells you where an agent can run unattended and where a human has to sign
- **Build the domain into your evals:** golden cases written with a practitioner are an asset a generalist cannot reproduce
- [ ] [Don't Call Yourself A Programmer, Patrick McKenzie](https://www.kalzumeus.com/2011/10/28/dont-call-yourself-a-programmer/): the case for describing your work by the business outcome it produces

## Ongoing: Judgment Habits

The habits that make Weeks 2–3 stick, written so they survive any change of tooling. Revisit after every project.

- **Author the spec and the checks; let the code be output.** If you cannot say how you will verify a result, you are not ready to delegate it.
- **Write for a capable stranger.** Goal, constraints, non-goals, definition of done. The brief should work for a model you have never used and a colleague you have never met.
- **Decompose into verifiable pieces.** Rank tasks by cost to verify, not cost to produce. Parallelise only what you can review.
- **Predict before you run.** Write down where the agent will go wrong. Keep the log. Your prediction accuracy is your calibration, and it is the one metric that measures you rather than the model.
- **Evidence over reports.** Agents describe success and failure in the same tone. Check claims against artifacts: the test output, the diff, the running app.
- **Make system-checkable things unskippable; spend your attention on the rest.** Hooks, CI, and eval gates are today's form. The split is permanent.
- **Fix the cause, not the output.** Every miss is a missing line in the spec, the shared context, or a check. Patch it so the miss cannot recur.
- **Do not delegate** work you cannot verify, work where the spec is longer than the code, exploratory design where you need the understanding yourself, or anything touching secrets or production without a human gate.
- **Spend models by role, and measure.** Cheap models for scouts, reviewers, and classification; strong models for planning and hard changes. Let your evals decide, and check that a difference clears the noise before you act on it.
- **Own the merge.** One named human is accountable for every change that ships, however it was produced.
- **Judge new tooling by the skill it expresses.** When a feature appears, ask which of the above it makes easier. If none, it is a convenience; adopt it or not, but do not mistake it for progress.

---

## Schedule at a Glance

| Week    | Focus                                                        | Project                                                      |
| ------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1       | Mental model                                                 | none                                                         |
| 2–3     | Directing agents: spec, delegate, judge                      | 1: Spec, Delegate, Judge                                     |
| 4–5     | APIs, structured outputs, tool calling                       | 2: DB Chat                                                   |
| 6       | Prompting + evals, statistics for evals                      | 3: Eval Harness                                              |
| 7–8     | RAG, embeddings, agentic search                              | 4: Chat With My Docs                                         |
| 9–13    | Agents, MCP, orchestration, agent security                   | 5: MCP Server, 6: Break Your Own Agent, 7: Issue Triage Crew |
| 14–15   | Local/open models                                            | 8: Local vs. Frontier Showdown                               |
| 16–18   | Fine-tuning + serving                                        | 9: Distill a Task Model                                      |
| Ongoing | Hardening, review depth, problem selection, domain, judgment | woven into all projects                                      |

## Staying Current

How to read all of this: every new feature or paper is either a new expression of a Week 2–3 skill, a change to a tool you will relearn in an afternoon, or noise. Sort it into one of the three before giving it time.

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
