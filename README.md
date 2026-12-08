# ITAVEM Multi-Agent Platform — Architecture Reference

A portfolio-safe architecture reference for the agent environment described by its owner. It focuses on component boundaries, persistent memory, MCP integration, human governance, and sandbox isolation. This repository is documentation-first; it does not deploy or reproduce the operational platform.

> **Authorship boundary:** OpenBot is shown only as an upstream runtime and is not included or presented as original ITAVEM code. Institutional knowledge sources, production data, credentials, network configuration, and service deployment files are deliberately excluded.

## Architecture

```mermaid
flowchart LR
    U[Human operator] -->|requests and approvals| R[Upstream agent runtime<br/>OpenBot — external component]
    R -->|MCP calls| M[ITAVEM-owned MCP services]
    M --> A[Agent Memory MCP<br/>persistent, scoped memory]
    M --> Q[DEV Pilot MCP broker<br/>submit job / inspect status]
    Q -->|queued synthetic job| H[Human approval gate]
    H -->|explicit run-once action| W[Isolated container worker]
    W -->|bounded output and status| Q
    A --> P[(PostgreSQL memory store)]
```

The diagram records the boundaries, not a claim that every connection is bundled in this repository. OpenBot remains an upstream dependency. Agent Memory MCP is maintained separately. The DEV Pilot broker and worker are described from the owned prototype; operational install scripts and secrets are not included here.

## Technical description

The owned DEV Pilot prototype exposes two MCP tools: submit a synthetic Python job and query its status. Submission places a job in a bounded queue; the MCP request does not execute submitted code. A human operator separately runs the next queued job. The worker uses a disposable Docker container with network disabled, a read-only root filesystem, dropped Linux capabilities, resource/time/output limits, and no host mounts for the submitted code.

Persistent agent memory is represented by the separate [Agent Memory MCP](https://github.com/italoantonio-dev/agent-memory-mcp), rather than by exporting the institutional knowledge base. That service has its own repository, documentation, and limitations.

## Scope and limitations

- This repository contains an architecture reference only; it has no runnable multi-agent server or deployment manifest.
- The diagram does not include OpenBot source or imply authorship of upstream code.
- No institutional knowledge-base content, database snapshots, email messages, credentials, private IPs, host paths, or production configuration are included.
- The DEV Pilot is a controlled development prototype, not a general-purpose code execution service or production security certification.
- Human approval is required before a queued job is run; the MCP submission path alone does not grant execution.
- The exact production topology and connected agents are intentionally not documented here.

## How to use this reference

1. Review the diagram as a component-boundary overview.
2. Use the Agent Memory MCP repository for the independent memory-service implementation and its synthetic local setup.
3. Treat the upstream runtime as a separately maintained dependency.
4. Do not copy deployment settings from an operational host into this repository.

## LinkedIn project description

**ITAVEM Multi-Agent Platform — Architecture Reference** documents the boundaries around an agent runtime, independently maintained MCP services, persistent agent memory, human approval, and isolated development execution. The reference distinguishes upstream OpenBot from ITAVEM-owned components and intentionally excludes institutional knowledge, production configuration, and credentials. It is an architecture portfolio artifact—not a claim that this repository contains or deploys the complete platform.

## LinkedIn post draft

A multi-agent system is more than a collection of prompts. Its boundaries matter: which component owns memory, which actions require human approval, and where untrusted code can execute.

I’ve prepared an architecture reference for the ITAVEM multi-agent environment. It separates the upstream agent runtime from the MCP services around it, points persistent memory to the independently documented Agent Memory MCP, and describes the development broker’s human approval gate and isolated worker.

This repository is intentionally documentation-first. It does not include upstream OpenBot source, institutional knowledge, credentials, live network settings, or operational deployment files. The goal is to explain the engineering boundaries without presenting third-party code as my own or implying a production security certification.

#AppliedAI #AgenticAI #MCP #MultiAgentSystems #AIEngineering #Docker
