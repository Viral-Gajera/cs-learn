# Developer Foundation Course Notes

## MSO Foundations

- How LLMs Behave
    - tokens: smallest units of text processed by LLMs | it can be char, subword, word or multiword - dependes on tokenizer
    - context: total number of tokens the model can take in for a single request
    - sampling: why the same prompt can give different answers | temperature, low->less random, high->more random
    - non-determinism: why the same prompt can give different answers | evals - semantic testing

- Models & Reasoning | Haiku, Sonnet, Opus, Fable | Reasoning mode
- Prompting Modes | Zero-shot, Few-shot | Chain-of-Thought
- SDKs vs REST | sync vs streaming | both are async | AsyncAnthropic vs Message Batches API

## Production-Grade Prompting, Agents & Tool Use

- Prompting Structural Pieces | 1. system prompts, 2. output constraints, 3. XML tags, 4. few-shot examples | output_config.format -> json_schema, tool use constrains -> strict |
- Extended Thinking | Decide when to enable extended thinking
- Tool Schema (name, description, and input_schema) | Tool Calling Patterns/Loop (1. Define schema, 2. Send message, 3. tool_use block, 4. Execute tool, 5. Return result, 6. Claude continues) | 1. text block, 2. tool_use block, 3. tool_result block, 4. thinking block
- Streaming Responses | consume, assemble, recover | (message_start, content_block_start, content_block_delta, content_block_stop, message_delta, message_stop)

- Model selection, Context Engineering | pruning, compaction, clearing, subagent | prompt caching and token counting | RAG: Chunking, Embedding, Assembly
- Building Agent | workflow vs agent | Raw Messages API loop - Agent SDK - Claude Managed Agents | HITL
- Agent Memory | multiple sessions -> persistent storage (memory) | context, external storage, summarized memory, no persistent memory | SKILL.md vs CLAUDE.md
- Images, PDFs (Files API) | high-volume processing -> Batch Ingestion

## Claude Code, MCP & Integration
