---
layout: default
title: AI
nav_order: 55
permalink: /ai
---

# AI

The appetite for generating software architecture diagrams with AI is undeniable, with use cases ranging from solution creation through to documenting existing codebases. Social media is awash with stories where an AI agent has generated diagrams, with most authors claiming that the AI has done "a good job". This generally isn't true though.

Most AI-generated software architecture diagrams exhibit the same [common problems](/introduction#common-diagramming-problems) as the hand-drawn diagrams in the introduction. Many of these can be resolved by asking your AI agent to review the diagrams against the [diagram review checklist](/diagrams/checklist).

Better still, don't ask your AI agent to generate diagrams using a diagramming tool, whether UI-driven tools (e.g. Visio, draw.io, etc) or "diagrams as code" tools (e.g. PlantUML, Mermaid, D2, dot). A model-based tool, optionally with an MCP server, can help to enforce the C4 model hierarchy and provide a way to create multiple views onto a single set of elements and relationships for a consistent set of structured diagrams. This model can then be used as data source for human queries too.

![](/images/ai/claude-1.png)

![](/images/ai/claude-2.png)

![](/images/ai/claude-3.png)