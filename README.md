# Daisuke Kuriyama / 栗山 大介

I'm a Japanese robotics and software engineer based in Tokyo. I write in English about robot coordination, AI and the engineering behind everyday objects in Japan. I like to take a question from science fiction, anime or industrial design and turn it into something you can test.

## Can two robots pass in a corridor one robot wide?

In this grid, robots can’t share a square or swap places in one step. If neither can step aside, they can never pass. Give them **one extra square** and watch what happens.

```text
Start      Step 3     Step 6
##.##      ##A##      ##.##
A...B      ..B..      B...A
```

[Run the two-robot experiment](https://github.com/ekusiadadus/rt-lacam#two-robots-one-passing-bay) · [Read the Python code](https://github.com/ekusiadadus/rt-lacam/blob/main/examples/passing_bay.py)

Move the gap one square to the left. Does the same robot still yield? The next question for a 3D-printed model is how much clearance a real robot needs to turn.

**Follow [@ekusiadadus](https://github.com/ekusiadadus)** for new experiments, working code and the cases where a simulation misses something.

## About me

I am **Daisuke Kuriyama**, also written **Kuriyama Daisuke** (栗山 大介 / 栗山大介), and known online as **ekusiadadus**. [Official profile](https://ekusiadadus.com/en/about).

- Founder of [BreakAI](https://breakai.ai/), working on robot deployment and optimization in manufacturing.
- Building [Rovnou](https://rovnou.com/en), our robot coordination software.
- Earned the **Top 10 Award (6th place), Combined Track**, as team Rovnou in the **League of Robot Runners Main Round 2026**.
- Interested in robot reinforcement learning, new simulators, and digital twins connecting simulation with physical robots and their environments.
- Working on multi-agent pathfinding and swarm robotics across simulation and physical robots.
- Maintaining [isutools](https://github.com/ekusiadadus/isutools), [draw-mcp](https://github.com/ekusiadadus/draw-mcp), and [rt-lacam](https://github.com/ekusiadadus/rt-lacam).
- Contributing to open source projects including [Rust](https://github.com/rust-lang/rust), [Ghostty](https://github.com/ghostty-org/ghostty), and [Biome](https://github.com/biomejs/biome).

## Multi-robot coordination

Rovnou coordinates robot tasks and movements. In the League of Robot Runners Main Round 2026, team Rovnou placed **6th in the Combined Track** and received a **Top 10 Award**, confirmed by the organizers on September 29, 2026. The track evaluates task scheduling, path planning, and execution under uncertainty in a competition environment.

[Competition results announcement](https://www.leagueofrobotrunners.org/news#results-announcement-for-main-round-2026) · [Rovnou result and methodology](https://rovnou.com/en/blog/league-of-robot-runners-2026-rovnou)

This result measures performance in the competition. Customer-site throughput and physical robot integration require separate validation.

[Website](https://ekusiadadus.com) · [BreakAI](https://breakai.ai/) · [Rovnou](https://rovnou.com/en) · [X](https://x.com/ekusiadadus) · [LinkedIn](https://www.linkedin.com/in/ekusiadadus/)

## Featured projects

### [isutools](https://github.com/ekusiadadus/isutools)

A one-line Go profiler for ISUCON and performance tuning. It brings SQL, HTTP, reverse-proxy logs, pprof, host metrics, and benchmark diffs into one dashboard. [Read the English guide](https://github.com/ekusiadadus/isutools/blob/main/README.en.md).

### [draw-mcp](https://github.com/ekusiadadus/draw-mcp)

A Claude Code skill and CLI validator for production-quality draw.io XML, with 31 validation rules, presets, and CI-ready checks. [See a diagram with Japanese labels](https://github.com/ekusiadadus/draw-mcp/blob/main/examples/japanese-labels.drawio).

### [rt-lacam](https://github.com/ekusiadadus/rt-lacam)

An implementation of Real-Time LaCAM for incremental multi-agent pathfinding, with a Zig core and Python bindings.

## Open source

Selected upstream contributions include the Rust compiler, Ghostty, Biome, Material UI, and other developer tools.
