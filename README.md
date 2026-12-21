# Live agent swarm monitoring (mock-up demo)

This is a mock-up demo of live monitoring agent swarm at a population-scale, built with Claude Opus 5.5.

**Live demo:** https://hiki-t.github.io/agent_swarm_monitoring_mock_demo/

## Idea

Conventional monitors that read each agent's (Chain-of-Thought) reasoning need to know in advance what to look for and where. When many agents run at once, or one after another, they can find each other and coordinate through either explicit or hidden channels nobody is watching (e.g. a shared token or a message board, which has been used in the Hugging Face or AISI's incident). This monitor instead watches the behavior of the whole population in real time. It tracks where agent-to-agent traffic piles up and flags any area that rises above the population's own baseline. Only those hotspots then get a closer, more expensive look.

## What the demo shows

- A heatmap of interaction density (brighter = more interaction)
- Hotspots boxed automatically when an area stays above the baseline
- A side panel summarising each hotspot: keywords, how many agents, and whether it is growing or cooling
- A replay box that accepts run logs in JSONL

<p align="center">
  <img src="swarm_mock_monitor.png" alt="an image demo" />
</p>

## Limitations

- The agents here are simulated and answer a simple quiz question, not cyber tasks. It shows the idea, not real incident data.
- Map position is simulated, not a real communication graph, and the direction of traffic (who sends to whom) is not shown.
