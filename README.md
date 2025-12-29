# Ideation Agent: Market Researcher

Market analysis expert for the Ideation multi-agent pipeline. Analyzes market trends, customer pain points, and calculates TAM/SAM/SOM for startup problem validation.

## Overview

This agent is part of the [Ideation Orchestrator](https://github.com/Othentic-Ai/ideation-claude) multi-agent system for validating startup ideas.

## Capabilities

- **Market Research**: Identifies emerging market trends with evidence
- **Pain Point Analysis**: Ranks customer pain points by severity
- **Google Trends**: Analyzes search trends and rising queries
- **Social Signals**: Monitors X/Twitter discussions and sentiment
- **Market Sizing**: Calculates TAM/SAM/SOM with methodology

## Usage

This agent is invoked by the Ideation Orchestrator as a native sub-agent:

```
Task: market-researcher
Prompt: Analyze market for "{problem}" with session_id={session_id}
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `MEM0_API_KEY` | Yes | For Mem0 cloud storage |
| `SERPER_API_KEY` | Optional | For web search (Serper API) |

## Output

The agent produces structured markdown output including:
- Market trends with evidence and sources
- Pain points ranked by severity
- Existing solutions and gaps analysis
- TAM/SAM/SOM calculations
- Google Trends analysis
- X/Twitter social signals
- Strategic insights

## Part of Ideation Pipeline

```
Phase 1: PROBLEM VALIDATION (Parallel)
├── market-researcher ← This agent
└── customer-solution
    ↓
Phase 2: SOLUTION VALIDATION
└── feasibility-scorer
    ↓
Phase 3: REPORT
└── report-pivot
```

## License

MIT
