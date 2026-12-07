# Hi, I'm Hadrien

My background is in software, data, and production ML. I'm now focusing on robotics, especially data, evaluation, and machine learning. How do we collect useful robot data, and how do we check whether a policy improves?

I learn by implementing recent papers and trying things on a robot. It helps me understand how the ideas work and where I still have questions.

| What I'm exploring | What I've been working on |
| --- | --- |
| Learning from papers | [Faster-WAM](https://github.com/huggingface/lerobot/pull/5049) merged into LeRobot (2.5–5.3× faster policy inference in the A100 benchmark). [QF3](https://github.com/huggingface/lerobot/pull/5081) is my open proposal for a state-only flow actor. |
| Robotics data | Merged in LeRobot: [91% less peak memory when building video indexes](https://github.com/huggingface/lerobot/pull/4948) on 1,024 files, and [2.1–2.5× more samples/s with four streaming workers](https://github.com/huggingface/lerobot/pull/4874) on two datasets. Open proposals: [reuse video decoders](https://github.com/lhoestq/lerobot/pull/1), [balance streaming episodes across ranks](https://github.com/lhoestq/lerobot/pull/2), and [record calibration and servo settings](https://github.com/huggingface/lerobot/pull/5330) with each episode. [All LeRobot pull requests](https://github.com/huggingface/lerobot/pulls?q=is%3Apr+author%3AHadrien-Cornier). |
| Robot control | [SO101 control experiments](https://hadrien-cornier.github.io/robotics/so101-1-target-and-goal/) and a [pen holder](https://github.com/Hadrien-Cornier/so101-pen-holder) for the arm. My [Genesis camera fix](https://github.com/Genesis-Embodied-AI/genesis-world/pull/3540) merged, and my shutdown fix was [adapted and merged in LeRobot](https://github.com/huggingface/lerobot/pull/5295). Open: [preserve colors on submeshes that share a material](https://github.com/Genesis-Embodied-AI/genesis-world/pull/3967), [reuse compiled kernels across runtime seeds](https://github.com/Genesis-Embodied-AI/quadrants/pull/1143), and [Microduck recording and camera fixes I contributed to](https://github.com/huggingface/lerobot/pull/4938). |
| Learning tools | I opened a [LearnHarness draft PR](https://github.com/amosblomqvist/learnharness/pull/1179) to let users try Gemini in lessons through the Google Antigravity CLI. |

I write about robotics, reinforcement learning, and experiments on [my blog](https://hadrien-cornier.github.io/). A recent article explains [why LLM reinforcement learning breaks on robots](https://hadrien-cornier.github.io/robotics/why-llm-rl-breaks-on-robots/) and how the frontier is fixing it.

## Breaking Bellman

<a href="https://hadrien-cornier.github.io/breaking-bellman/"><img src="assets/breaking-bellman-logo.png" width="96" alt="Rover robot"></a>

[Breaking Bellman](https://hadrien-cornier.github.io/breaking-bellman/) is an experiment in learning faster with AI through interaction. You make guesses, test them in small reinforcement learning games, and see what happens. AI help is optional. I'm exploring whether this makes the concepts easier to understand. [Source](https://github.com/Hadrien-Cornier/breaking-bellman).

## Culture Calendar

Away from robotics, [Culture Calendar](https://hadrien-cornier.github.io/Culture-Calendar/) brings together cultural events in Austin. [Source](https://github.com/Hadrien-Cornier/Culture-Calendar).
