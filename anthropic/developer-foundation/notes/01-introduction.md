# Developer Foundation Course Notes

## MSO Foundations

- How LLMs Behave
    - tokens: smallest units of text processed by LLMs | it can be char, subword, word or multiword - dependes on tokenizer
    - context window: total number of tokens the model can take in for a single request
    - sampling: why the same prompt can give different answers | temperature, low->less random, high->more random
    - non-determinism: why the same prompt can give different answers | evals - semantic testing

- Models & Reasoning | Haiku, Sonnet, Opus, Fable | Reasoning mode
- Prompting Modes | Zero-shot, Few-shot
- SDKs vs REST | sync vs streaming | both are async | AsyncAnthropic vs Message Batches API

## Production-Grade Prompting

- Prompting Structural Pieces | 1. system prompts, 2. output constraints, 3. XML tags, 4. few-shot examples | output_config.format -> json_schema, tool use constrains -> strict |
- Extended Thinking | Decide when to enable extended thinking
- Tool Schema (name, description, and input_schema) | Tool Calling Patterns/Loop (1. Define schema, 2. Send message, 3. tool_use block, 4. Execute tool, 5. Return result, 6. Claude continues) | 1. text block, 2. tool_use block, 3. tool_result block, 4. thinking block
- Streaming Responses | consume, assemble, recover | (message_start, content_block_start, content_block_delta, content_block_stop, message_delta, message_stop)

- Context Engineering | pruning, compaction, clearing, subagent | prompt caching and token counting | RAG: Chunking, Embedding, Assembly
- Agent Building | workflow vs agent | Raw Messages API loop - Agent SDK - Claude Managed Agents | HITL
- Agent Memory | multiple sessions -> persistent storage (memory) | context, external storage, summarized memory, no persistent memory | SKILL.md vs CLAUDE.md
- Images, PDFs (Files API) | high-volume processing -> Batch Ingestion

## Claude Code & MCP

- Claude Code (explore, plan, code) | Permission Modes (default, plan, acceptEdits, auto, dontAsk, bypassPermissions) | Human Gates
- Durable Project Context | CLAUDE.md, instruction files, hooks, subagents | hooks events (PreToolUse, PostToolUse, UserPromptSubmit, Stop, Notification, SessionStart, SessionEnd)
- Packaging Workflows | skills, custom commands, plugin | SKILL.md (Claude Code, Messages API, Agent SDK, Claude Managed Agents) | Plugin bundles (skills, hooks, subagents, and MCP servers)

- MCP Servers | enables integration with external services | Build(tools, resources, prompts)
- Enterprise Integration | OAuth, API keys, stdio

## Production Engineering, Evals & Security

- Evals & Judges | design document -> states the success criteria, failure handling, cost and latency budget, trust boundary | 1. Exact or string match 2. Schema check (eg. valid JSON) 3. LLM-as-judge
- Testing & Tracing | unit test, functional test, integration test, end-to-end test
- Failure Handling & Model Selection | retriable, terminal

- Cost & Orchestration | token usage (input and output tokens), latency, and error rate | Prompt caching & Batches API | Subagents & Multi-agent orchestration
- Security | Prompt injection, Jailbreaks, Over-broad access, Sandbox escape | least privilege, scoped secrets | Hook-based guardrails | OS-level sandboxing

## Accelerators & IP Contribution

- Packaging for Reuse | parameterized agent template, configurable MCP server, portable eval test suite
- Contributing Back | claude cookbook - reference pattern implementations
- Requirements & Lifecycle | business requirements to functional and infrastructure requirements

- Deployment & Versioning | Claude API, AWS, Amazon Bedrock, Legacy, Vertex AI, Microsoft Foundry | model = "claude-haiku-4-5-20251001"
- Comparing Platforms | latency, compliance, cost
- Trust Boundaries | Least privilege

## Comparing it to github copilot

1. AGENTS.md | CLAUDE.md
2. copilot-instructions.md
3. custom.agent.md
4. custom.instructions.md
5. custom.skill.md | SKILL.md
6. custom.prompt.md
7. custom.hooks.md
8. custom.agents.md
