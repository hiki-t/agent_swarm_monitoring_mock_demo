# Live agent swarm monitoring (mock-up demo)

This is a mock-up demo of live, population-scale monitoring of agent swarms, built with Claude Opus 5.5.

**Live demo:** https://hiki-t.github.io/agent_swarm_monitoring_mock_demo/

## Idea

Conventional monitors that read each agent's reasoning (Chain-of-Thought) need to know in advance what to look for and where. When many agents run at once, or one after another, they can find each other and coordinate through explicit or hidden channels that nobody is watching (e.g. a shared token or a message board, as in the UK AISI cyber evaluation incident). This monitor instead watches the behaviour of the whole population in real time. It tracks where agent-to-agent traffic piles up and flags any area that rises above the population's own baseline. Only those hotspots then get a closer, more expensive look.

## What the demo shows

- A heatmap of interaction density (brighter = more interaction)
- Hotspots boxed automatically when an area stays above the baseline
- A side panel summarising each hotspot: keywords, how many agents, and whether it is growing or cooling
- A replay box that accepts run logs in JSONL

<p align="center">
  <img src="swarm_mock_monitor.png" alt="Screenshot of the monitor: interaction heatmap with boxed hotspots and a side panel of hotspot summaries" />
</p>

## Simulated task

Each agent answers how many unique UK landmarks Queen Elizabeth II used for her 80th birthday events in 2006, based on two Buckingham Palace press releases. Neutral agents start mostly at 4. Two groups of role agents hold firm. A comprehensive historian says 5 (counts both releases) and a strict textual analyst says 3 (counts only the first).

## Limitations

- The agents are simulated and answer a simple quiz question, not cyber tasks. Messages come from short templates, not live model calls. It shows the idea, not real incident data.
- Map position is simulated, not a real communication graph, and the direction of traffic (who sends to whom) is not shown.
