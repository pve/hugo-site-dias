---
date: '2025-05-11T14:57:38Z'
draft: true
title: 'A brief history of LLM tooling - draft'
weight: 460
notes: |
    From units-notes/unit-46.md, thinned 2026-12-12:
    Spine for the unit: build on the live MCP explainer: cutoff date -> RAG injects data -> function calls ("ask the calculator tool") -> one-by-one tool additions -> Anthropic's general protocol, MCP -> on startup the model asks each MCP server "what are your capabilities". Source: sources/delivery-ccsk159-2025-online-may.md
    Payoff for MCP: SOC/SIEM correlation (logs, identity, threat intel, vulnerabilities, posture) as manual work, "AI as interface glue". Same source.
    Dated timeline, replace the "(check)" date; use 2-3 beats only: Feb 2023 students run ChatGPT live (sources/delivery-ccsk2023-online-cohort-patterns.md); Jan 2024 note "chatbot listening in to this chat?" (sources/delivery-ccsk150-2024-online-jan.md); Dec 2024 live @ai chatbot realized (sources/delivery-ccak14-2024-governance-cohort-mj-interview.md); 2025 @ai routine (sources/delivery-ccsk158-2025-online-mar.md).
    Line: "prioritizing competing buzzwords" as hardest part of adoption. Source: sources/archive-2024-cff-transcript-carlo-g.md
    RAG case: CCSK v5 body of knowledge duplication; ChatPDF.com and Poe.com vs own LangChain pipeline; findings: naive splitting ignores headings (Markdown-aware splitter), embeddings miss acronyms (hybrid search). Source: sources/oudemeuk-llm-rag-body-of-knowledge.md
    Closing-era example: LLM-as-judge control verification (Librechat/Ollama/OpenRouter, llm-eval-cli, github.com/pve/parallamr; Nvidia "documented capabilities" verdict maybe, 60-70%); ties to promise fulfillment. Source: sources/talk-zuria-genai-risk-olra-2025.md
    Maybe: chatbot summarizing CCZT ch.1 well, ch.2 poorly (sources/cczt-material-notes-and-log.md); diagram-tool spectrum belongs in "Deployment diagrams" (140), brief cross-reference only; DORA metrics as pre-AI baseline, home "The automation business case" (370) (sources/misc-signature-speech-2021-2022.md).
    Open: MCP SaaS-permissions scene from "The automation business case" (370) harvest, cross-reference both ways.
---

In order to illustrate the development of technology through tracking the development of LLM related tooling.

In December 2023 (check) ChatGPT came out.
Within days people from around the world were using it.

RAG - companies
Langchain

Agents

MCP and A2A

MCP spinoffs
