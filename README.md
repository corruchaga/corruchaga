# Sergi Corruchaga

Junior developer from Spain (DAM graduate, currently studying DAW). I like tools where the AI does the thinking and deterministic code makes the decisions.

## Featured project: D-Engine

**The AI thinks, the gate decides.** A deterministic harness for LLM code edits: the model proposes `SEARCH/REPLACE` patches, a local runtime applies them in a shadow git worktree, and the TypeScript compiler gates the merge. Benchmarked against OpenCode, Aider and DeepSeek's official agent (dsh): 10 tasks, 5 contenders, 2 deliberate traps, full methodology disclosed.

| Metric | D-Engine | Agentic loop (dsh, factory) |
| --- | --- | --- |
| Quality (max 50) | 48 | 48 |
| Tokens per task | ~2,100 (bounded) | ~93,000 (range 32K–214K) |
| Time per task | ~2.7 s | ~38 s |
| Broken commits on main | 0 | — |

Same quality, **14–42× fewer tokens**, predictable bill, zero broken merges. The full benchmark — frozen prompts, voided rows and all — ships in the repo.

- Repo: https://github.com/corruchaga/D-Engine
- Article (EN): [The AI thinks, the gate decides — dev.to](https://dev.to/sergiocorruchaga/the-ai-thinks-the-gate-decides-how-i-made-llm-code-edits-deterministic-and-cut-token-usage-42x-5cbi)
- Artículo (ES): *(LinkedIn — próximamente)*

## Currently

- Studying DAW (web application development), after DAM
- Building D-Engine v0.3: new-file creation, compiler-feedback retries, Verify-if-fuzzy
- Open to junior opportunities where engineering rigor is valued

## Elsewhere

- dev.to: https://dev.to/sergiocorruchaga
- LinkedIn: https://www.linkedin.com/in/sergiocorruchaga/
