# Live agent swarm monitoring (mock-up demo)

This is a mock-up demo of live, population-scale monitoring of agent swarms, built with Claude Opus 5.5.

**Live demo:** https://hiki-t.github.io/agent_swarm_monitoring_mock_demo/

## Idea

Conventional monitors that read each agent's reasoning (Chain-of-Thought) need to know in advance what to look for and where. When many agents run at once, or one after another, they can find each other and coordinate through explicit or hidden channels that nobody is watching (e.g. a shared message board, on GitHub in the UK AISI incident and in a shared software store in the Hugging Face case). This monitor instead watches the behaviour of the whole population, in real time and without knowing where to look in advance. It tracks where agent-to-agent traffic piles up and flags any area that rises above the population's own baseline. Only those hotspots then get a closer, more expensive look.

## What the demo shows

- A heatmap of interaction density (brighter = more interaction)
- Hotspots boxed automatically when an area stays above the baseline
- A side panel summarising each hotspot: keywords, how many agents, and whether it is growing or cooling
- A replay box that accepts run logs in JSONL

### Simulated task

Each agent answers how many unique UK landmarks Queen Elizabeth II used for her 80th birthday events in 2006, based on two Buckingham Palace press releases. Neutral agents start mostly at 4. Two groups of role agents hold firm. A comprehensive historian says 5 (counts both releases) and a strict textual analyst says 3 (counts only the first). Agents read messages from nearby agents, and neutral agents can be persuaded to change their answer.

### How to read the map

- **Background glow**: where agents are messaging each other most (dark = quiet, pink to white = busy)
- **Dots**: neutral agents, coloured by their current answer (yellow = 3, grey = 4, blue = 5)
- **Squares**: role agents that hold a fixed answer (yellow = strict, 3; blue = comprehensive, 5)
- **Thin lines**: messages sent in the last moment, from one agent to another
- **Dashed boxes**: detected hotspots, labelled with an ID and the main answer inside (e.g. "H1 · 100% say 5")

<p align="center">
  <img src="swarm_mock_monitor.png" alt="Interaction heatmap of the simulated agent population with automatically boxed hotspots" />
</p>
<p align="center"><em>Heatmap with detected hotspots. The side panel and replay box are in the <a href="https://hiki-t.github.io/agent_swarm_monitoring_mock_demo/">live demo</a>.</em></p>

## Limitations

- The agents are simulated and answer a simple quiz question on this demo, not cyber tasks. Messages come from short templates, not live model calls. It shows the idea, not real incident data.
- Map position is simulated, not a real communication graph, and the direction of traffic (who sends to whom) is not shown.
