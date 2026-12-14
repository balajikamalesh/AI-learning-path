# AI Engineering — Master Learning Checklist

Plan: Dec 2026 → Jun 2027 (6 months)
How to use: Tick a topic once every course that covers it is done and your notes on it are merged. The numbers in brackets are the courses that cover each topic. Merge notes from all of them into one section of the master material.

## Course legend

| # | Course | Platform |
|---|--------|----------|
| 1 | Python Fundamentals | — |
| 2 | AI Engineer Core Track (Ed Donner) | Udemy |
| 3 | AI Engineer Agentic Track (Ed Donner) | Udemy |
| 4 | AI SDLC (Ed Donner) | Udemy |
| 5 | AI FDE: Forward Deployed Engineer & Agentic AI Architect (Ed Donner) | Udemy |
| 6 | AI Engineer Production Track (Ed Donner) | Udemy |
| 7 | AI Engineer Path | Scrimba |
| 8 | Learn AI Agents | Scrimba |
| 9 | Generative AI with LLMs | DeepLearning.AI |
| 10 | Transformers in Practice | DeepLearning.AI |
| 11 | Getting Structured LLM Output | DeepLearning.AI |
| 12 | Retrieval Augmented Generation (RAG) | DeepLearning.AI |
| 13 | Building and Evaluating Advanced RAG | DeepLearning.AI |
| 14 | Agentic AI (Andrew Ng) | DeepLearning.AI |
| 15 | MCP: Build Rich-Context AI Apps with Anthropic | DeepLearning.AI |
| 16 | Build Interactive Agents with Generative UI | DeepLearning.AI |
| 17 | Evaluating AI Agents | DeepLearning.AI |
| S | Self-directed specialization: your own frontend experience, docs and projects | — |

---

## Phase 1 — Python Foundations

- [ ] Python syntax, data types, control flow [1]
- [ ] Functions, modules, packages [1]
- [ ] Data structures: lists, dicts, sets, tuples, comprehensions [1]
- [ ] OOP: classes, dataclasses, inheritance [1]
- [ ] Error handling and exceptions [1]
- [ ] File I/O, JSON, environment variables (.env) [1, 2]
- [ ] Type hints [1, 11]
- [ ] Virtual environments and package management (uv / pip) [1, 2]
- [ ] Async / await and concurrency basics [1, 3]
- [ ] HTTP requests and REST APIs [1, 2, 7]
- [ ] Jupyter notebooks workflow [2, 9, 12]
- [ ] Pydantic models and validation [3, 11]

## Phase 2 — How LLMs Work

- [ ] What generative AI is; the generative AI project lifecycle [9]
- [ ] Transformer architecture (encoder, decoder, encoder–decoder) [2, 9, 10]
- [ ] Tokens and tokenization [2, 7, 10]
- [ ] Embeddings and positional encoding [9, 10]
- [ ] Attention and self-attention [9, 10]
- [ ] The autoregressive generation loop [10]
- [ ] Token sampling: temperature, top-k, top-p [7, 9, 10, 12]
- [ ] Context windows and their limits [2, 10]
- [ ] Pre-training objectives and scaling laws [9]
- [ ] Compute-optimal models and hardware constraints [9, 10]
- [ ] LLM internals and observed behaviour [10]
- [ ] Hallucinations and why they happen [9, 12]

## Phase 3 — Working with LLM APIs

- [ ] AI engineering basics: what an AI engineer does [2, 7]
- [ ] Frontier models overview (OpenAI, Anthropic, Google, etc.) [2, 7]
- [ ] Getting API keys and making your first API call [2, 7]
- [ ] Message roles: system, user, assistant [2, 7]
- [ ] Multi-turn conversations and chat memory [2, 7]
- [ ] Streaming responses [2, 7]
- [ ] Prompt engineering techniques (zero-shot, few-shot, chain-of-thought) [2, 7, 9]
- [ ] In-context learning [9]
- [ ] Model selection: leaderboards, benchmarks, cost vs quality [2, 5]
- [ ] Open-source models and Hugging Face (pipelines, tokenizers, Hub) [2, 7]
- [ ] Running models locally (Ollama, in-browser models) [2, 7]
- [ ] Multimodal: images, files, vision, text-to-speech, image generation [2, 7]
- [ ] Building quick UIs for LLM apps (Gradio) [2]
- [ ] Building AI apps in JavaScript / Vercel AI SDK [7]

## Phase 4 — Structured Output

- [ ] Why structured output matters for applications and agents [11]
- [ ] JSON mode and provider structured-output APIs [11, 2]
- [ ] Defining schemas with Pydantic [11, 3]
- [ ] Retry / re-prompting based validation (e.g. Instructor) [11]
- [ ] Constrained decoding (logit-level control) [11]
- [ ] Regex and grammar-based generation (e.g. Outlines) [11]
- [ ] Structured output for tool calls and agent hand-offs [3, 11]

## Phase 5 — Embeddings, Vector Databases & RAG

- [ ] Why RAG: grounding LLMs in your own data [2, 7, 12]
- [ ] RAG architecture: retriever + generator [12]
- [ ] Embeddings and semantic similarity [2, 7, 12]
- [ ] Keyword search: TF-IDF and BM25 [12]
- [ ] Semantic (vector) search [12]
- [ ] Hybrid search and metadata filtering [12]
- [ ] Vector databases (Chroma, FAISS, Supabase/pgvector, etc.) [2, 7, 12]
- [ ] Approximate nearest neighbour indexes (HNSW) [12]
- [ ] Document loading and chunking strategies [2, 7, 12]
- [ ] Query parsing and rewriting [12]
- [ ] Re-ranking (cross-encoders) [12]
- [ ] Prompt construction with retrieved context [12]
- [ ] Citations and reducing hallucination [12]
- [ ] Advanced retrieval: sentence-window retrieval [13]
- [ ] Advanced retrieval: auto-merging (hierarchical) retrieval [13]
- [ ] RAG with LangChain / LlamaIndex [2, 7, 13]
- [ ] Multimodal RAG [12]
- [ ] Agentic RAG [12, 14]
- [ ] RAG in production: cost, latency, security [12, 6]

## Phase 6 — Evaluating LLMs & RAG

- [ ] Why evaluating LLM systems differs from traditional testing [9, 17]
- [ ] Classic metrics: ROUGE, BLEU, benchmarks [9]
- [ ] RAG triad: context relevance, groundedness, answer relevance [13]
- [ ] Retrieval metrics: precision, recall, MRR [12]
- [ ] LLM-as-a-judge [12, 13, 17]
- [ ] Evaluation frameworks (TruLens, RAGAS) [13]
- [ ] Building eval datasets and running experiments [13, 17]

## Phase 7 — Fine-Tuning & Model Optimisation

- [ ] When to fine-tune vs prompt vs RAG [2, 9]
- [ ] Instruction fine-tuning [9]
- [ ] Catastrophic forgetting and multi-task fine-tuning [9]
- [ ] Parameter-efficient fine-tuning (PEFT) [9]
- [ ] LoRA and QLoRA [2, 9]
- [ ] Soft prompts / prompt tuning [9]
- [ ] Fine-tuning frontier models via API [2]
- [ ] Fine-tuning open-source models (training loop, Weights & Biases) [2]
- [ ] RLHF, reward models, PPO, reward hacking [9]
- [ ] Constitutional AI and alignment basics [9]
- [ ] Quantization, distillation, pruning [9, 10]
- [ ] Inference optimisation and running on real hardware [9, 10]

## Phase 8 — Agent Fundamentals

- [ ] What is an agent; degrees of autonomy [3, 8, 14]
- [ ] Workflows vs agents [3, 14]
- [ ] The agent loop: reason → act → observe (ReAct) [8, 9, 14]
- [ ] Tool use / function calling [2, 3, 7, 8, 14]
- [ ] Writing good tool definitions and descriptions [3, 8, 14]
- [ ] Task decomposition [14]
- [ ] Workflow patterns: prompt chaining [3]
- [ ] Workflow patterns: routing [3, 17]
- [ ] Workflow patterns: parallelisation [3]
- [ ] Workflow patterns: orchestrator–workers [3]
- [ ] Workflow patterns: evaluator–optimizer [3]
- [ ] Design pattern: reflection [14]
- [ ] Design pattern: tool use [14]
- [ ] Design pattern: planning [14]
- [ ] Design pattern: multi-agent collaboration [3, 14]
- [ ] Agent memory (short-term and long-term) [3, 7, 17]
- [ ] Context engineering for agents [7]
- [ ] Code execution as a tool [14]
- [ ] Web search / research agents [3, 14]
- [ ] Building agents without frameworks (raw Python / JS) [8, 14]

## Phase 9 — Agent Frameworks

- [ ] Framework landscape: when to use which [3]
- [ ] OpenAI Agents SDK: agents, tools, handoffs, guardrails [3]
- [ ] CrewAI: agents, tasks, crews [3]
- [ ] LangGraph: state, nodes, edges, checkpoints [2, 3]
- [ ] AutoGen / AG2: multi-agent conversations [3]
- [ ] LangChain agents [2, 7, 16]
- [ ] Vercel AI SDK agents [7]

## Phase 10 — Model Context Protocol (MCP)

- [ ] Why MCP: the problem it solves [3, 7, 15]
- [ ] MCP architecture: host, client, server [3, 15]
- [ ] MCP primitives: tools, resources, prompts [15]
- [ ] Building an MCP server (FastMCP) [3, 15]
- [ ] Building an MCP client [3, 15]
- [ ] Connecting to reference / third-party MCP servers [3, 15]
- [ ] Using MCP with Claude Desktop and other hosts [15]
- [ ] Transports: stdio, SSE, streamable HTTP [15]
- [ ] Remote MCP servers and deployment [6, 15]
- [ ] MCP in agent frameworks [3]

## Phase 11 — Agent UX: Generative UI

- [ ] What generative UI is and why plain-text agents fall short [16]
- [ ] Generative UI spectrum: controlled, declarative, open-ended [16]
- [ ] Controlled generative UI (predefined components) [16]
- [ ] Declarative generative UI (A2UI) [16]
- [ ] Open-ended generative UI (MCP-powered) [16]
- [ ] AG-UI protocol: agent ↔ frontend communication [16]
- [ ] CopilotKit with React front ends [16]
- [ ] Shared state, human-in-the-loop and interactive components (charts, forms, canvases) [16]

## Phase 12 — Specialization: AI-Native Frontend Engineering

Use your frontend background as your differentiator: build interfaces where agents return structured output that renders as live UI. This is where generative UI, AI agents and frontend engineering meet.

### Frontend skill → AI application

- [ ] Streaming → real-time LLM response rendering (token streaming, partial markdown) [2, 7, S]
- [ ] Server-Sent Events (SSE) → streaming agent events (tool calls, steps, status) [15, 16, S]
- [ ] State management → agent execution state (runs, steps, shared state) [16, S]
- [ ] React architecture → AI application architecture (client, BFF, agent backend) [7, 16, S]
- [ ] Component systems → dynamic AI-generated interfaces (component registries) [16, S]
- [ ] Drag and drop → visual agent workflow builders (node-based graph editors) [S]
- [ ] Error handling → agent failure, retry and recovery UI [S]
- [ ] Data visualization → AI-generated analytics and charts [16, S]

### Structured output → rendered UI

- [ ] Mapping schemas to components (structured output → React props) [11, 16, S]
- [ ] Rendering partial / streaming structured output (progressive UI) [11, S]
- [ ] Charts generated by agents [16, S]
- [ ] Data tables generated by agents [S]
- [ ] Forms generated by agents (dynamic fields, validation) [16, S]
- [ ] Approval workflows and human-in-the-loop UI (approve / reject / edit) [16, S]
- [ ] Interactive dashboards assembled by agents [S]
- [ ] User-executable actions (buttons that trigger tools / agent steps) [16, S]

### Supporting topics

- [ ] Frontend tools: letting agents read and act on app state [16, S]
- [ ] Optimistic UI, cancellation and interrupting agent runs [S]
- [ ] Showing agent reasoning, steps and tool calls transparently [S]
- [ ] Security for AI-generated UI (sanitising output, whitelisting components) [S]
- [ ] Accessibility and performance of dynamic AI interfaces [S]
- [ ] Testing AI-driven UIs (mocking LLM responses, snapshot of schemas) [S]

## Phase 13 — Evaluating & Observing Agents

- [ ] Decomposing an agent into evaluable components [17]
- [ ] Tracing and observability for agents [3, 6, 17]
- [ ] Evaluating router / tool selection [17]
- [ ] Evaluating skills and tool outputs [17]
- [ ] Evaluating agent trajectories and convergence [17]
- [ ] Code-based evals vs LLM-as-a-judge evals [14, 17]
- [ ] Error analysis and component-level fixes [14, 17]
- [ ] Experiments and iterating on prompts [17]
- [ ] Monitoring agents in production [5, 6, 17]
- [ ] Observability tools (Arize Phoenix, LangFuse, LangSmith) [6, 17]

## Phase 14 — Production, Deployment & LLMOps

- [ ] Prototype → production: what changes [5, 6]
- [ ] Building APIs around LLM apps (FastAPI) [6]
- [ ] Containerisation with Docker [6]
- [ ] Deploying full-stack LLM apps (Vercel, App Runner) [6]
- [ ] Authentication, users and subscriptions (Clerk) [6]
- [ ] Serverless on AWS: Lambda, API Gateway, S3, CloudFront, Route 53 [6]
- [ ] Managed model platforms: AWS Bedrock, SageMaker [6]
- [ ] Deploying on Azure and GCP [6]
- [ ] Vector storage in production (S3 Vectors) [6]
- [ ] Multi-agent systems in production (queues, Aurora, SQS) [6]
- [ ] Agent runtimes (Bedrock AgentCore) [5, 6]
- [ ] Infrastructure as code (Terraform) [6]
- [ ] CI/CD for AI apps [4, 6]
- [ ] Cost, latency and scaling optimisation [5, 6, 12]
- [ ] Guardrails, security and responsible AI [3, 5, 6]
- [ ] Enterprise rollout patterns [5, 6]

## Phase 15 — AI-Native SDLC

- [ ] What the AI SDLC is and why it must change with coding agents [4]
- [ ] Coding agents: Claude Code, Cursor, Copilot [4]
- [ ] Vibe coding vs agentic/vibe engineering [4]
- [ ] Spec-driven development with agents [4]
- [ ] Context files, rules and skills for coding agents [4]
- [ ] Human-in-the-loop: AI proposes, humans decide [4]
- [ ] Code review and PR workflows with AI [4]
- [ ] Testing strategies for AI-written code [4]
- [ ] Team and organisational adoption [4]

## Phase 16 — Forward Deployed Engineering & Architecture

- [ ] The FDE role: embedding with customers [5]
- [ ] Discovery: requirements and problem framing [5]
- [ ] Agentic AI architecture and system design [5]
- [ ] Proof of concept → production delivery [5]
- [ ] Evals and observability for client systems [5]
- [ ] Responsible AI and governance [5]
- [ ] Choosing build vs buy, models and platforms [5]

## Phase 17 — Capstone Projects

- [ ] RAG knowledge-base app [2, 7, 12]
- [ ] Multi-agent system (e.g. research / trading / planner) [3, 6]
- [ ] MCP server for a real tool or API [3, 15]
- [ ] Agent with a generative UI front end (React + Python) [16]
- [ ] AI-native frontend showcase: agent that renders charts, tables, forms, approvals and actions [16, S]
- [ ] Visual agent workflow builder (drag-and-drop) [S]
- [ ] Production deployment with auth, monitoring and evals [6, 17]
- [ ] Master learning material compiled from all notes
- [ ] AI evaluation and testing dashboard
- [ ] Multi-agent research system
