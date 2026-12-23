<div align="center">

<img src="figures/banner.png" width="100%" alt="Awesome Code World Models: executable programs as worlds">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Papers](https://img.shields.io/badge/papers-101-2f6db5.svg)](#content)
[![Last Update](https://img.shields.io/badge/last%20update-Nov%202026-2e8b57.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-7b4fb3.svg)](#-contributing)

</div>

**Awesome Code World Models** is a curated and continuously updated collection of research on executable programs as world models, for planning, simulation, and video generation.

A code world model represents the state of a world and the rules by which it changes as a program that can be run: a Python transition function, a PDDL domain, a physics simulator script, a Blender or game-engine scene, or a procedural generator. Compared with a purely neural world model, such a representation is inspectable, editable, and checkable by execution, and it can encode long-horizon rules, object permanence, and conservation laws exactly. The cost is that someone must write the program; the recent shift is that coding agents can now write, run, and repair these programs themselves.

Two research lines are converging here. In agents and planning, [WorldCoder [Hao Tang et al., '24]](https://arxiv.org/abs/2402.12275) and [GIF-MCTS [Nicola Dainese et al., '24]](https://arxiv.org/abs/2405.15383) showed that an LLM can build a usable world model by writing and refining code from interaction, and [CWM [FAIR CodeGen team, '25]](https://arxiv.org/abs/2510.02387) trained a code LLM on execution traces so that it models program execution itself. In video generation, [GPT4Motion [Jiaxi Lv et al., '23]](https://arxiv.org/abs/2311.12631) and [PhysGen [Shaowei Liu et al., '24]](https://arxiv.org/abs/2409.18964) drove video synthesis with scripted physics, and [Code World Model [Yiwen Chen et al., '26]](https://arxiv.org/abs/2608.25927) proposes a division of labor in which a coding agent maintains the world state in code while a video model renders appearance and fine motion.

**Inclusion rule.** A paper is listed only if an executable program represents how a world evolves over time: its state and the rules that change it. Code that only describes a static scene, a reward, or a layout is not covered by this rule; a few influential works of this kind are listed under [Related Directions](#related-directions). Purely neural world models are covered by the lists under [Related Awesome Lists](#related-awesome-lists). Each paper appears once, in its primary section; secondary topics are marked with tags (`Video`, `Agent`, `RSI`, `Benchmark`, `3D`, `Embodied`).

This project is curated and maintained by [Ping Liu](https://pinglmlcv.github.io/pingliu264/) ([University of Nevada, Reno](https://www.unr.edu/cse)). If you believe additional works should be included, please email <pingl@unr.edu> or [raise an issue](../../issues).

## News

* [2026.12] 🔥 New: [Code as Memory](https://arxiv.org/abs/2612.36366), a training-free loop in which a coding agent writes newly generated scene structure back into a Blender script that serves as KiB-scale world memory for long-horizon video generation.
* [2026.12] 🔥 New: [MemoRenderer](https://arxiv.org/abs/2611.37359), a generative renderer for code-driven worlds that retrieves past appearance through engine-rendered geometric correspondences, evaluated on the new CodeMemBench.
* [2026.12] 🔥 New: [Eidetic Code World Model](https://arxiv.org/abs/2611.28878), pairs an executable geometric proxy with a 3D Gaussian appearance memory so revisited regions keep their first-visit detail, evaluated on the new Expedition-33.
* [2026.12] 🔥 New: [CoDeR](https://arxiv.org/abs/2609.26458), code plans an explicit Three.js world that keeps evolving out of view while a video model renders its observations.
* [2026.12] 🔥 New: [Programmable World Model](https://arxiv.org/abs/2609.10540), an agent writes entity states and transition rules that a lightweight engine executes, and state-augmented 3D boxes condition a video renderer.
* [2026.12] 🔥 New: [Video2World](https://arxiv.org/abs/2610.04432), a benchmark of 222 instances in which coding agents rebuild robot and human videos as simulations, scored on geometric fidelity, dynamic fidelity and functional correctness.
* [2026.12] 🔥 New: [PROWBench](https://arxiv.org/abs/2610.02205), a benchmark that logs program-specified world states and events as replayable records and checks whether video models render them.
* [2026.12] 🔥 New: [Code2Worlds-2](https://arxiv.org/abs/2610.17651), compiles generated scenes into MuJoCo worlds and revises physical settings and dynamics from simulator feedback.
* [2026.12] 🔥 New: [Code2Games](https://arxiv.org/abs/2610.05033), turns a game intent and a base world into a runnable Unreal Engine 5 project and repairs it from compiler, runtime and gameplay feedback.
* [2026.12] 🔥 New: [WorldCoder-Bench](https://arxiv.org/abs/2606.01869), a benchmark of executable Three.js worlds whose runtime states and transitions are verified against hidden contracts.
* [2026.12] 🔥 New: [Video Generation Meets Agent Harness](https://arxiv.org/abs/2610.40191), a survey of agentic video generation, agentic world modeling and recursive self-improvement through the agent harness.
* [2026.12] 🔥 New: [Code2Anything](https://arxiv.org/abs/2612.32888), a survey of how executable world models and agent harnesses co-evolve, grouping systems by what they revise (world model, policy, harness or the update procedure) and where they retain it, and proposing matched-budget comparisons of joint versus single-component revision.
* [2026.12] 🔥 New: [Agentic Programming of Articulated Motion](https://arxiv.org/abs/2612.25288), an agent that writes a Blender motion program for the scene, an articulated actor and its motion from a photo, renders it to guide a video model, and edits the video by revising only the affected code across successive edits.
* [2026.12] 🔥 New: [WorldMax](https://arxiv.org/abs/2612.25832), a multi-agent framework for long-form multi-shot video in which a persistent executable Three.js world carries scene state across cuts, coarse blockout proxies convey geometry and motion while references and text carry appearance and actions, and shot dependencies come from visible overlap in the shared world.
* [2026.12] 🔥 New: [3DSceneBench](https://arxiv.org/abs/2612.25847), a benchmark of 49 whole rooms in which coding agents build one simulated MuJoCo world from posed pictures, and hidden object tests and multistage robot tasks compare its responses with a human-verified reference, showing that leading agents lose about half of their functionality on objects they never build.
* [2026.12] 🔥 New: [AuraWorld](https://arxiv.org/abs/2612.26709), an agent harness that builds an executable world from one reference image and places the video renderer inside the agents' feedback loop, training a world-specific adapter over rounds on agent-reviewed proxy-video pairs while each round's tasks target the renderer's diagnosed weaknesses.
* [2026.12] 🔥 New: [4DCodeArena](https://arxiv.org/abs/2612.22564), a benchmark of 158 image- and video-prefix tasks in which coding agents rebuild an observed scene as an editable Blender program and evolve it toward a new goal, scored separately on world construction and world transition, with contact-rich physical causality the hardest dimension for every system.
* [2026.12] 🔥 New: [Code-As-Policy](https://arxiv.org/abs/2612.06940), a training-free framework in which coding MLLMs compile scene states and their transitions into executable drafts that guide image generation and editing, with an analysis of where current models fail and an extension to embodied video generation through programmatic trajectories distilled from robot videos.
* [2026.12] 🔥 New: [CodeV](https://arxiv.org/abs/2612.07890), a framework in which hierarchical coding agents build verified spatiotemporal clay proxies for complex action, camera and scene-state constraints, and a proxy renderer trained across proxy granularities turns them into video, with CodeVid-Bench.
* [2026.12] 🔥 New: [Seoul Drive Model](https://arxiv.org/abs/2612.11222), a programmable driving world model for Seoul in which an LLM agent turns what-if requests into executable programs in a city-scale traffic simulation, and a video generator renders the result on real streets from any vehicle.
* [2026.12] 🔥 New: [DominoPlanner](https://arxiv.org/abs/2612.02403), a planner that composes physics and geometry code tools into verified plans, routes their computed results into frozen video generators, and learns when computation helps, with DominoChainBench for multistage causal chains.
* [2026.12] 🔥 New: [FastCWM](https://arxiv.org/abs/2612.01144), a streaming code world model in which a coding agent emits small state-transition patches over 3D proxies chunk by chunk, so edits take effect in seconds, and the agent learns from physical and visual checks on its own renders.
* [2026.11] 🔥 New: [Code2RSI](https://arxiv.org/abs/2611.40749), an agentic framework that builds real-to-sim code worlds for dynamic scenes, deformable objects and robot interaction, repairing each world program from execution feedback and distilling the repairs into reusable harness skills, open-sourced.
* [2026.11] 🔥 New: [VideoRSI](https://arxiv.org/abs/2611.38151), a code-to-video director that improves itself under an executable 4D verifier, which reads object and camera states from the scene program to filter its own trajectories and gate edits to its harness.
* [2026.11] 🔥 New: [FrontierVideo](https://arxiv.org/abs/2611.39988), a benchmark of 100 professional video production tasks for coding agents that grades reconstruction by executing the submitted project and checking each object's properties against a reference, open-sourced with code and data.
* [2026.11] 🔥 New: [VibeVideoAgent](https://arxiv.org/abs/2611.34237), a training-free framework that lets coding agents inspect their video drafts during production through short-lived perception calls and compact grounded findings, improving every tested coding model on all 239 VibeVideoBench tasks.
* [2026.11] 🔥 New: [Coda-DaVinci](https://arxiv.org/abs/2611.26595), a controlled study of proxy granularity, physics simulation and prompting in Code2Video, and a task-adaptive agent that chooses between proxy-guided and direct generation for each task, open-sourced.
* [2026.11] 🔥 New: [CodeReel](https://arxiv.org/abs/2611.22967), an execution layer that speeds up code-to-video agents by reusing exactly matching frames across versions and scheduling checks before renders, with EditLoop, a benchmark of replayable agent sessions.
* [2026.11] 🔥 New: [Code World Model 2.0](https://arxiv.org/abs/2611.22925), a streaming renderer that turns engine and simulator proxies of any granularity into controllable video in four causal steps, sustaining 30-minute rollouts, open-sourced with code and weights.
* [2026.11] 🔥 New: [TelePhysica](https://arxiv.org/abs/2611.18078), a coding agent that rebuilds a single photograph as an executable multi-regime physical world, verified by silhouette critique and a gravitational equilibrium check, whose simulated rollouts condition a video diffusion model.
* [2026.11] 🔥 New: [VibePrevisBench](https://arxiv.org/abs/2611.15789), 242 tasks in which coding agents build multi-shot 4D scenes in Blender whose graybox renders condition a real-world video generator, scored against hidden ground-truth facts and by a VLM judge.
* [2026.11] 🔥 New: [PhysOPSD](https://arxiv.org/abs/2611.12411), which turns real-world physical scenes into executable simulation programs and uses their rendered drafts as privileged context to teach a video generator physics by on-policy self-distillation.
* [2026.11] 🔥 New: [Video-Coder](https://arxiv.org/abs/2611.09894), a coding agent trained with agentic RL to write Blender code for dynamic 3D scenes whose renders guide a video generator, open-sourced with its data and models.
* [2026.10] 🔥 New: [CodeCap-Bench](https://arxiv.org/abs/2610.37341), a benchmark of 323 structured 2D videos that asks whether executable code can serve as a faithful video caption, scored by rendering the code back into video.
* [2026.10] 🔥 New: [VibeVideoBench](https://arxiv.org/abs/2610.35864), 239 tasks in which multimodal agents must deliver a finished video with sound built entirely through code, graded by about 13k task-specific rubric checks.
* [2026.10] 🔥 New: [Code2Video-Compass](https://arxiv.org/abs/2610.28416), a benchmark of 2,104 code-based video generation tasks across T2V, I2V and V2V, graded by construction, animation and state-dependency complexity.
* [2026.10] 🚀 Public release with **65 papers** in 7 sections.
* [2026.10] 🎉 Repository created with **63 papers**.

## Content

---

- [1. 🎬 Code for Video World Models](#1--code-for-video-world-models)
  - [1.1 Simulation-Conditioned Video Generation](#11-simulation-conditioned-video-generation)
  - [1.2 Video-to-Simulation](#12-video-to-simulation)
  - [1.3 Code-Rendered Video](#13-code-rendered-video)
  - [1.4 Code-Based Verification of Video](#14-code-based-verification-of-video)
- [2. 🧭 Code World Models for Planning and Agents](#2--code-world-models-for-planning-and-agents)
- [3. 🤖 Code for Physical and Embodied Simulation](#3--code-for-physical-and-embodied-simulation)
- [4. 🧊 Code for Dynamic 3D/4D Scenes](#4--code-for-dynamic-3d4d-scenes)
- [5. ♻️ Self-Improving Code World Models](#5--self-improving-code-world-models)
- [6. 📊 Benchmarks and Datasets](#6--benchmarks-and-datasets)
- [7. 📚 Surveys](#7--surveys)
- [Related Directions](#related-directions)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#-contributing)

---

## 1. 🎬 Code for Video World Models

### 1.1 Simulation-Conditioned Video Generation

A program or physics simulator evolves the world state, and a video generator renders it.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code as Memory: Succinct World Modeling for Long-Horizon Video Generation** (Xinyi Chen, Hanxin Zhu, Zhibo Chen) · [📄 Paper](https://arxiv.org/abs/2612.36366) · `Agent` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory** (Ming Lin, Li Yin, Zehuan Huang, Yuzhen Wang, Yang-Tian Sun, Haoran Feng, Jianyi Zhang, Zhenghao Song, Hongxing Fan, Yan-Pei Cao, Lu Sheng) · [📄 Paper](https://arxiv.org/abs/2611.37359) · `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Eidetic Code World Model** (Wenqing Tian, Zijian Zhang, Qiang Liu, Liang Wang) · [📄 Paper](https://arxiv.org/abs/2611.28878) · `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code Plans, Diffusion Renders: Open-Ended Generative World Modeling** (Zixun Fang, Yawen Shao, Kai Zhu, Jie Xiao, Shihan Chen, Yu Liu, Xueyang Fu, Yang Cao, Wei Zhai, Zheng-Jun Zha) · [📄 Paper](https://arxiv.org/abs/2609.26458) · `Agent` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Programmable World Model** (Zheng-Hui Huang, Guixu Lin, Jiacheng Lin, Yi-Chuan Huang, Ruihan Yu, Muyao Niu, Siqi Yang, Yu-Lun Liu, Yung-Yu Chuang, Kaipeng Zhang, Zhixiang Wang) · [📄 Paper](https://arxiv.org/abs/2609.10540) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Agentic Programming of Articulated Motion for Video Authoring and Editing** (Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov, Jun-Yan Zhu, Fabian Caba Heilbron, Josef Sivic, Cusuh Ham, Bryan Russell) · [📄 Paper](https://arxiv.org/abs/2612.25288) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **WorldMax: Agentic Long Video Generation from a Code World** (Renhua Ding, Jingwen Zhang, Xiao Yang, Kun He, Zhengwei Fang, Kang Zhao) · [📄 Paper](https://arxiv.org/abs/2612.25832) · [💻 Code](https://github.com/jankinf/WorldMax) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **AuraWorld: An Agent Harness for Self-Evolving Code to World** (Yaqi Zhao, Zeyue Tian, Lin Wang, Mingzhe Zheng, Mengtian Li, Weijia Chen, Ziyu Wan, Qifeng Chen, Hongyu Liu) · [📄 Paper](https://arxiv.org/abs/2612.26709) · `Agent` `RSI`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code-As-Policy Towards Agentic Generative Intelligence** (Chengzu Li, Shasha Li, Seokhwan Kim, Hejie Cui, Ziyu Guo, Ivan Vulić, Igor Shelvinskyi, Anna Korhonen, Sercan O Arik) · [📄 Paper](https://arxiv.org/abs/2612.06940) · `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **CodeV: Taming Video Generation via Agentic Coding** (Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen) · [📄 Paper](https://arxiv.org/abs/2612.07890) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds** (Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun) · [📄 Paper](https://arxiv.org/abs/2612.11222) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **DominoPlanner: Making Physical Dynamics Programmable in Video Generation** (Jinfa Huang, Yusheng Xie, Yipeng Gao, Junze Sun, Tianyi Xiong, Chenxi Liu, Tan Wang, Quanzeng You, Mubarak Shah, Ali Thabet, Jiebo Luo) · [📄 Paper](https://arxiv.org/abs/2612.02403) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **FastCWM: Streaming Code World Models That Learn from Their Own Renders** (Hao Wu, Fan Zhang, Yuqi Li, Yizhao Zhao, Yingli Tian, Linsey Pang, Prakhar Mehrotra, Qingsong Wen, Ming-Hsuan Yang) · [📄 Paper](https://arxiv.org/abs/2612.01144) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Coda-DaVinci: Reimagining Video Generation with Code2Video** (Yiyan Ji, Qixun Wang, Yang Shi, Zhuoran Zhang, Yifan Xu, Tengfei Liu, Yuqi Tang, Xiaohan Zhang, Shujie Li, Jiafu Tang, Xuanyu Zhu, Xinyu Liu, et al.) · [📄 Paper](https://arxiv.org/abs/2611.26595) · [💻 Code](https://github.com/FrankYang-17/Coda) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code World Model 2.0: Towards Infinite Controllable Video Generation** (Ruoyu Wang, Hao Zhong, Yanming Yang, Jiahao Tian, Lin Liu, Biao Gong, Guoshan Lu, Yiding Tian, Chunhua Shen, Zhenzhong Lan, Chi Zhang) · [📄 Paper](https://arxiv.org/abs/2611.22925) · [💻 Code](https://github.com/inclusionAI/CodeWorldModel)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **TelePhysica: Agentic Reconstruction of Physically Interactive Scenes** (Ruiqi Shu, Xufeng Zhan, Yuanzhi Liang, Haibin Huang, Chi Zhang, Xuelong Li) · [📄 Paper](https://arxiv.org/abs/2611.18078) · `Agent` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VibePrevisBench: Evaluating Agentic Coding for 4D Scene Generation in Blender** (Yuzhe Chen, Muxi Diao, Lele Yang, Wenbin Xu, Xuyang Liu, Qile Su, Changyi Liu, Jiankang Chen, Kaiyu Jiang, Haoyu Zhang, Hongyi Fu, Jianxiong Wang, et al.) · [📄 Paper](https://arxiv.org/abs/2611.15789) · `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **PhysOPSD: Code as Privilege for Physically Plausible Video Generation** (Harold Haodong Chen, Rui Peng, Lingteng Qiu, Kejie Qiu, Chao Xu, Zilong Dong) · [📄 Paper](https://arxiv.org/abs/2611.12411) · [💻 Code](https://github.com/aigc3d/PhysOPSD) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Video-Coder: Reinforcing Agentic Coding for Video Generation** (Chaoyang Wang, Sicheng Gao, Junan Hu, Kunyang Li, Dongyang Chen, Yiyang Zhou, Huaxiu Yao, Yong Jae Lee, Radu Timofte, Yuzhang Shang) · [📄 Paper](https://arxiv.org/abs/2611.09894) · [💻 Code](https://github.com/CYWang735/Video-Coder) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Agentic Physics-Grounded Video Generation via Memory-Augmented In-Context Reasoning** (Xikang Guan, Shaocong Yang, Yanqi Bao, Can Wang, Zheng Gu, Zhengqing Chen, Kai Chen, Jing Huo, Yang Gao) · [📄 Paper](https://arxiv.org/abs/2610.23677) · [💻 Code](https://xxkkxxx.github.io/PhysRepair-Website/) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code World Model: Coding Agent as World Brain** (Yiwen Chen, Guosheng Lin, Chi Zhang) · [📄 Paper](https://arxiv.org/abs/2608.25927) · [💻 Code](https://github.com/buaacyw/code-world-model) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **PhysAgent: Reflective Agentic Physics Control for Physically Plausible Video Generation** (Qirui Li, Jinkun Hao, Yibo Li, Ran Yi, Paul L. Rosin, Yu-Kun Lai) · [📄 Paper](https://arxiv.org/abs/2607.16355) · `Agent`
- ![CVPR 2026](https://img.shields.io/badge/CVPR-2026-1f6feb?style=flat-square) 🔥 **Physical Simulator In-the-Loop Video Generation** (Lin Geng Foo, Mark He Huang, Alexandros Lattas, Stylianos Moschoglou, Thabo Beeler, Christian Theobalt) · [📄 Paper](https://arxiv.org/abs/2603.06408)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **RealWonder: Real-Time Physical Action-Conditioned Video Generation** (Wei Liu, Ziyu Chen, Zizhang Li, Yue Wang, Hong-Xing Yu, Jiajun Wu) · [📄 Paper](https://arxiv.org/abs/2603.05449)
- ![CVPR 2026](https://img.shields.io/badge/CVPR-2026-1f6feb?style=flat-square) 🔥 **MoReGen: Multi-Agent Motion-Reasoning Engine for Code-based Text-to-Video Synthesis** (Xiangyu Bai, Bishoy Galoaa, Shayda Moezzi, He Liang, Utsav Nandi, Yuhang He, Sarah Ostadabbas) · [📄 Paper](https://arxiv.org/abs/2512.04221) · [💻 Code](https://github.com/ostadabbas/MoReGen-Multi-Agent-Motion-Reasoning-Engine) · `Agent`
- ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-7b4fb3?style=flat-square) **PhysCtrl: Generative Physics for Controllable and Physics-Grounded Video Generation** (Chen Wang, Chuhao Chen, Yiming Huang, Zhiyang Dou, Yuan Liu, Jiatao Gu, Lingjie Liu) · [📄 Paper](https://arxiv.org/abs/2509.20358)
- ![ICCV 2025](https://img.shields.io/badge/ICCV-2025-1f6feb?style=flat-square) **WonderPlay: Dynamic 3D Scene Generation from a Single Image and Actions** (Zizhang Li, Hong-Xing Yu, Wei Liu, Yin Yang, Charles Herrmann, Gordon Wetzstein, Jiajun Wu) · [📄 Paper](https://arxiv.org/abs/2505.18151)
- ![CVPR 2025](https://img.shields.io/badge/CVPR-2025-1f6feb?style=flat-square) **PhysGen3D: Crafting a Miniature Interactive World from a Single Image** (Boyuan Chen, Hanxiao Jiang, Shaowei Liu, Saurabh Gupta, Yunzhu Li, Hao Zhao, Shenlong Wang) · [📄 Paper](https://arxiv.org/abs/2503.20746)
- ![CVPR 2025](https://img.shields.io/badge/CVPR-2025-1f6feb?style=flat-square) **PhysAnimator: Physics-Guided Generative Cartoon Animation** (Tianyi Xie, Yiwei Zhao, Ying Jiang, Chenfanfu Jiang) · [📄 Paper](https://arxiv.org/abs/2501.16550)
- ![arXiv 2024](https://img.shields.io/badge/arXiv-2024-b31b1b?style=flat-square) **PhysMotion: Physics-Grounded Dynamics from a Single Image** (Xiyang Tan, Ying Jiang, Xuan Li, Zeshun Zong, Tianyi Xie, Yin Yang, Chenfanfu Jiang) · [📄 Paper](https://arxiv.org/abs/2411.17189)
- ![ECCV 2024](https://img.shields.io/badge/ECCV-2024-1f6feb?style=flat-square) **PhysGen: Rigid-Body Physics-Grounded Image-to-Video Generation** (Shaowei Liu, Zhongzheng Ren, Saurabh Gupta, Shenlong Wang) · [📄 Paper](https://arxiv.org/abs/2409.18964) · [💻 Code](https://github.com/stevenlsw/physgen)
- ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-7b4fb3?style=flat-square) **MotionCraft: Physics-based Zero-Shot Video Generation** (Luca Savant Aira, Antonio Montanaro, Emanuele Aiello, Diego Valsesia, Enrico Magli) · [📄 Paper](https://arxiv.org/abs/2405.13557)
- ![CVPR Workshop 2024](https://img.shields.io/badge/CVPR%20Workshop-2024-6a737d?style=flat-square) **GPT4Motion: Scripting Physical Motions in Text-to-Video Generation via Blender-Oriented GPT Planning** (Jiaxi Lv, Yi Huang, Mingfu Yan, Jiancheng Huang, Jianzhuang Liu, Yifan Liu, Yafei Wen, Xiaoxin Chen, Shifeng Chen) · [📄 Paper](https://arxiv.org/abs/2311.12631) · [💻 Code](https://github.com/jiaxilv/GPT4Motion) · `3D`

### 1.2 Video-to-Simulation

An agent recovers an executable simulation or program that explains an observed video.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Video2World: Benchmarking Coding Agents for Interactive World Modeling from Embodied Videos** (Jinzhou Tang, Zijun Zhang, Jing Yang, Yuchen Yan, Kun Zhou, Lingjun Mao, Ruobing Han, Jinglin Cao, Wenpeng Xu, Lukun He, Minghao Fu, Fan Feng, Biwei Huang) · [📄 Paper](https://arxiv.org/abs/2610.04432) · [💻 Code](https://github.com/AetherLabsAI/Video2World) · `Agent` `Benchmark` `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling** (Zheng Jiang, Dongyu Chen, Rui Zhu, Yiming Chen, Houde Qian, Chaoyang Li, He Wang, Ling Li, Bo Peng, Yuxuan Liu, Lifeng Sun) · [📄 Paper](https://arxiv.org/abs/2612.22564) · `Agent` `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **CodeCap-Bench: Can Code Serve as a Good Video Caption?** (Jiafu Tang, Yifan Xu, Eric Tang, Junjie Zhao, Shipeng Luo, Te Sun, Haoxuan Hu, Yiyan Ji, Xinlong Chen, Zihao Wang, Yang Shi, Yuanxing Zhang, et al.) · [📄 Paper](https://arxiv.org/abs/2610.37341) · `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **4DCodeBench: Benchmarking Agents on Inverse Graphics of Dynamic Scenes** (Ruihong Shen, Žiga Kovačič, Peter Kulits, Xingrui Wang, Zizhang Li, Joshua B. Tenenbaum, Alan Yuille, Jieneng Chen, Jiajun Wu) · [📄 Paper](https://arxiv.org/abs/2610.03715) · [💻 Code](https://github.com/4DCodeBench/4DCodeBench) · `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code as Worlds: Agentic Discovery of Executable World Representations for Physical Reasoning** (Hanyang Wang, Yimo Cai, Weiliang Chen, Jiawei Chi, Haowen Sun, Qiyu Dai, Yi-Hsin Hung, Xingzhuo Guo, Jinshan Ren, Runmao Yao, Ziwei Liu, Mingsheng Long, Yueqi Duan, Jun Gao, Jiangran Lyu, Fangfu Liu, Jialong Wu) · [📄 Paper](https://arxiv.org/abs/2608.27549) · `Agent` `RSI`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **MPMWorlds: Material-Point-Method Simulations for Inferring and Extrapolating Physical Dynamics** (Žiga Kovačič, Kevin Ellis) · [📄 Paper](https://arxiv.org/abs/2606.01538) · `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VisPhyWorld: Probing Physical Reasoning via Code-Driven Video Reconstruction** (Jiarong Liang, Max Ku, Ka-Hei Hui, Ping Nie, Wenhu Chen) · [📄 Paper](https://arxiv.org/abs/2602.13294) · [💻 Code](https://github.com/TIGER-AI-Lab/VisPhyWorld) · `Benchmark`
- ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) **Programmatic Video Prediction Using Large Language Models** (Hao Tang, Kevin Ellis, Suhas Lohit, Michael J. Jones, Moitreya Chatterjee) · [📄 Paper](https://arxiv.org/abs/2505.14948)
- ![CVPR 2024](https://img.shields.io/badge/CVPR-2024-1f6feb?style=flat-square) **Video2Game: Real-time, Interactive, Realistic and Browser-Compatible Environment from a Single Video** (Hongchi Xia, Zhi-Hao Lin, Wei-Chiu Ma, Shenlong Wang) · [📄 Paper](https://arxiv.org/abs/2404.09833) · `3D`

### 1.3 Code-Rendered Video

An agent writes animation or scene code whose execution produces the video.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **FrontierVideo: Benchmarking Coding Agents for Professional Video Production** (Tianfu Wang, Yin Wu, Yuan Feng, Haowen Yang, Yi Zhan, Zhezheng Hao, et al.) · [📄 Paper](https://arxiv.org/abs/2611.39988) · [💻 Code](https://github.com/FrontierVideo/FrontierVideo) · `Agent` `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation** (Xuanyu Zheng, Luoyuan Zhang, Yancheng Long, Haoyang Xu, Muxi Diao, Yuzhe Chen, Kaiyu Jiang, Bin Wen, Tingting Gao) · [📄 Paper](https://arxiv.org/abs/2611.34237) · `Agent`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **CodeReel: Accelerating Code-to-Video Agents with Exact Frame Reuse and Blocking-Aware Scheduling** (Junyi Shen, Yao Lu) · [📄 Paper](https://arxiv.org/abs/2611.22967) · `Agent` `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation** (Muxi Diao, Wenbin Xu, Lele Yang, Xuyang Ma, Yuzhe Chen, Jiankang Chen, Kaiyu Jiang, Changyi Liu, Haoyu Zhang, Hongyi Fu, Jianxiong Wang, Tianke Zhang, et al.) · [📄 Paper](https://arxiv.org/abs/2610.35864) · `Agent` `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2Video-Compass: A Comprehensive Benchmark for General-Purpose Code-Based Video Generation across T2V, I2V, and V2V** (Zhenghan Chen, Zekai Shao, Xin Lin, Leting Cheng, Siming Chen) · [📄 Paper](https://arxiv.org/abs/2610.28416) · [💻 Code](https://github.com/code2video-compass/Code2Video-Compass) · `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **The GEST-Engine: From Event Graphs to Synthetic Video. A Full Technical Report** (Nicolae Cudlenco, Mihai Masala, Marius Leordeanu) · [📄 Paper](https://arxiv.org/abs/2607.12231) · `Agent`
- ![ICML 2026](https://img.shields.io/badge/ICML-2026-7b4fb3?style=flat-square) 🔥 **Code2Video: A Code-centric Paradigm for Educational Video Creation** (Yanzhe Chen, Kevin Qinghong Lin, Mike Zheng Shou) · [📄 Paper](https://arxiv.org/abs/2510.01174) · [💻 Code](https://github.com/showlab/Code2Video) · `Agent`
- ![arXiv 2024](https://img.shields.io/badge/arXiv-2024-b31b1b?style=flat-square) **Kubrick: Multimodal Agent Collaborations for Synthetic Video Generation** (Liu He, Yizhi Song, Hejun Huang, Pinxin Liu, Yunlong Tang, Daniel Aliaga, Xin Zhou) · [📄 Paper](https://arxiv.org/abs/2408.10453) · `Agent` `3D`

### 1.4 Code-Based Verification of Video

Simulators or executable checks evaluate the physical consistency of generated video.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **PROWBench: Do Video Models Render What the Program Specifies?** (Zheng-Hui Huang, Guixu Lin, Yu-Ju Tsai, Jian-Kai Zhu, Fengbo Lan, Yu-Lun Liu, Yung-Yu Chuang, Kaipeng Zhang, Zhixiang Wang) · [📄 Paper](https://arxiv.org/abs/2610.02205) · `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **RigidBench: Evaluating Rigid-Body Physics in Video Generation Models** (Swarnim Jain, Shangzhe Wu) · [📄 Paper](https://arxiv.org/abs/2608.15555) · `Benchmark`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **GAUGE: A Measurement-Grounded Benchmark for Physical Fidelity in Simulation Engines and Video World Models** (Shuai Wang, Yaxin Feng, Xuekun Jiang, Shihan Tian, Ningyu Yan, Xing Shen, Chaoyang Lyu, Hui Wang, Yunsong Zhou, Hanqing Wang, Jiangmiao Pang, Yang Xiang, et al.) · [📄 Paper](https://arxiv.org/abs/2608.05948) · `Benchmark`

## 2. 🧭 Code World Models for Planning and Agents

The model writes the transition function or domain model (Python, PDDL, probabilistic programs) and plans with it, or is trained to model program execution.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VisualPatchWorld: Code World Models as Latent Structured Representations for Planning** (Jiaxin Bai, Jiaxuan Xiong) · [📄 Paper](https://arxiv.org/abs/2607.25236) · [💻 Code](https://github.com/HKBU-KnowComp/VisualPatchWorld)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2World: A GUI World Model via Renderable Code Generation** (Yuhao Zheng, Li'an Zhong, Yi Wang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Linyuan Lv, Philip Torr, Kevin Qinghong Lin) · [📄 Paper](https://arxiv.org/abs/2602.09856) · [💻 Code](https://github.com/AMAP-ML/Code2World)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Learning Abstractions for Hierarchical Planning in Program-Synthesis Agents** (Zergham Ahmed, Kazuki Irie, Joshua B. Tenenbaum, Christopher J. Bates, Samuel J. Gershman) · [📄 Paper](https://arxiv.org/abs/2602.00929)
- ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) **Agent2World: Learning to Generate Symbolic World Models via Adaptive Multi-Agent Feedback** (Mengkang Hu, Bowei Xia, Yuran Wu, Ailing Yu, Yude Zou, Qiguang Chen, Shijian Wang, Jiarui Jin, Kexin Li, Wenxiang Jiao, Yuan Lu, Ping Luo) · [📄 Paper](https://arxiv.org/abs/2512.22336)
- ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-7b4fb3?style=flat-square) 🔥 **One Life to Learn: Inferring Symbolic World Models for Stochastic Environments from Unguided Exploration** (Zaid Khan, Archiki Prasad, Elias Stengel-Eskin, Jaemin Cho, Mohit Bansal) · [📄 Paper](https://arxiv.org/abs/2510.12088)
- ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-7b4fb3?style=flat-square) 🔥 **Code World Models for General Game Playing** (Wolfgang Lehrach, Daniel Hennes, Miguel Lazaro-Gredilla, Xinghua Lou, Carter Wendelken, Zun Li, Antoine Dedieu, Jordi Grau-Moya, Marc Lanctot, Atil Iscen, John Schultz, Marcus Chiam, et al.) · [📄 Paper](https://arxiv.org/abs/2510.04542)
- ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) **CWM: An Open-Weights LLM for Research on Code Generation with World Models** (FAIR CodeGen team, Jade Copet, Quentin Carbonneaux, Gal Cohen, Jonas Gehring, Jacob Kahn, Jannik Kossen, Felix Kreuk, Emily McMilin, Michel Meyer, Yuxiang Wei, David Zhang, et al.) · [📄 Paper](https://arxiv.org/abs/2510.02387)
- ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-7b4fb3?style=flat-square) **PoE-World: Compositional World Modeling with Products of Programmatic Experts** (Wasu Top Piriyakulkij, Yichao Liang, Hao Tang, Adrian Weller, Marta Kryven, Kevin Ellis) · [📄 Paper](https://arxiv.org/abs/2505.10819)
- ![CoRL 2025](https://img.shields.io/badge/CoRL-2025-2e8b57?style=flat-square) **LLM-Guided Probabilistic Program Induction for POMDP Model Estimation** (Aidan Curtis, Hao Tang, Thiago Veloso, Kevin Ellis, Joshua Tenenbaum, Tomás Lozano-Pérez, Leslie Pack Kaelbling) · [📄 Paper](https://arxiv.org/abs/2505.02216)
- ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-7b4fb3?style=flat-square) **WALL-E 2.0: World Alignment by NeuroSymbolic Learning improves World Model-based LLM Agents** (Siyu Zhou, Tianyi Zhou, Yijun Yang, Guodong Long, Deheng Ye, Jing Jiang, Chengqi Zhang) · [📄 Paper](https://arxiv.org/abs/2504.15785)
- ![ICML 2026](https://img.shields.io/badge/ICML-2026-7b4fb3?style=flat-square) 🔥 **Synthesizing World Models for Bilevel Planning** (Zergham Ahmed, Joshua B. Tenenbaum, Christopher J. Bates, Samuel J. Gershman) · [📄 Paper](https://arxiv.org/abs/2503.20124)
- ![TMLR 2025](https://img.shields.io/badge/TMLR-2025-7b4fb3?style=flat-square) **Generating Symbolic World Models via Test-time Scaling of Large Language Models** (Zhouliang Yu, Yuhuan Yuan, Tim Z. Xiao, Fuxiang Frank Xia, Jie Fu, Ge Zhang, Ge Lin, Weiyang Liu) · [📄 Paper](https://arxiv.org/abs/2502.04728)
- ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-7b4fb3?style=flat-square) **Generating Code World Models with Large Language Models Guided by Monte Carlo Tree Search** (Nicola Dainese, Matteo Merler, Minttu Alakuijala, Pekka Marttinen) · [📄 Paper](https://arxiv.org/abs/2405.15383) · [💻 Code](https://github.com/nicoladainese96/code-world-models) · `Benchmark`
- ![NeurIPS 2024](https://img.shields.io/badge/NeurIPS-2024-7b4fb3?style=flat-square) **WorldCoder, a Model-Based LLM Agent: Building World Models by Writing Code and Interacting with the Environment** (Hao Tang, Darren Key, Kevin Ellis) · [📄 Paper](https://arxiv.org/abs/2402.12275) · `RSI`
- ![NeurIPS 2023](https://img.shields.io/badge/NeurIPS-2023-7b4fb3?style=flat-square) **Leveraging Pre-trained Large Language Models to Construct and Utilize World Models for Model-based Task Planning** (Lin Guan, Karthik Valmeekam, Sarath Sreedharan, Subbarao Kambhampati) · [📄 Paper](https://arxiv.org/abs/2305.14909) · [💻 Code](https://github.com/GuanSuns/LLMs-World-Models-for-Planning)

## 3. 🤖 Code for Physical and Embodied Simulation

LLMs and agents write simulators, simulated tasks, and articulated assets whose dynamics are defined in code.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2Worlds-2: Physically Plausible Agent Harness for Embodied World Simulation** (Haoyu Zhang, Siming Li, Zeyu Zhang, Yi Zhang, Tat-Seng Chua, Hao Tang) · [📄 Paper](https://arxiv.org/abs/2610.17651) · [💻 Code](https://github.com/AIGeeksGroup/Code2Worlds-2) · `Agent` `3D` `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **NeoWorld-3: From Pixels to Code-Defined Physical Worlds** (Eachen Soong, Zijian Niu, Haoran Xu, Yihong Dong, Yunbo Wang, Xiaokang Yang) · [📄 Paper](https://arxiv.org/abs/2610.27690) · [💻 Code](https://github.com/NeoWorldProject/NeoWorldStudio) · `3D` `RSI` `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **ChronoAgentic: A Code-based Multi-Agent World Simulator for Physically Grounded Simulation Construction** (Hongyu Wang, Jingquan Wang, Ashvin Anilkumar, Bocheng Zou, Radu Serban, Dan Negrut) · [📄 Paper](https://arxiv.org/abs/2605.14398) · `Agent`
- ![ICML 2025](https://img.shields.io/badge/ICML-2025-7b4fb3?style=flat-square) **Video2Policy: Scaling up Manipulation Tasks in Simulation through Internet Videos** (Weirui Ye, Fangchen Liu, Zheng Ding, Yang Gao, Oleh Rybkin, Pieter Abbeel) · [📄 Paper](https://arxiv.org/abs/2502.09886) · `Video`
- ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-7b4fb3?style=flat-square) **Articulate-Anything: Automatic Modeling of Articulated Objects via a Vision-Language Foundation Model** (Long Le, Jason Xie, William Liang, Hung-Ju Wang, Yue Yang, Yecheng Jason Ma, Kyle Vedder, Arjun Krishna, Dinesh Jayaraman, Eric Eaton) · [📄 Paper](https://arxiv.org/abs/2410.13882) · [💻 Code](https://github.com/vlongle/articulate-anything) · `3D`
- ![CoRL 2024](https://img.shields.io/badge/CoRL-2024-2e8b57?style=flat-square) **GenSim2: Scaling Robot Data Generation with Multi-modal and Reasoning LLMs** (Pu Hua, Minghuan Liu, Annabella Macaluso, Yunfeng Lin, Weinan Zhang, Huazhe Xu, Lirui Wang) · [📄 Paper](https://arxiv.org/abs/2410.03645) · [💻 Code](https://github.com/GenSim2/GenSim2)
- ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-7b4fb3?style=flat-square) **Real2Code: Reconstruct Articulated Objects via Code Generation** (Zhao Mandi, Yijia Weng, Dominik Bauer, Shuran Song) · [📄 Paper](https://arxiv.org/abs/2406.08474) · [💻 Code](https://github.com/MandiZhao/real2code) · `3D`
- ![ICML 2024](https://img.shields.io/badge/ICML-2024-7b4fb3?style=flat-square) **RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation** (Yufei Wang, Zhou Xian, Feng Chen, Tsun-Hsuan Wang, Yian Wang, Katerina Fragkiadaki, Zackory Erickson, David Held, Chuang Gan) · [📄 Paper](https://arxiv.org/abs/2311.01455) · [💻 Code](https://github.com/Genesis-Embodied-AI/RoboGen)
- ![ICRA 2024](https://img.shields.io/badge/ICRA-2024-2e8b57?style=flat-square) **Gen2Sim: Scaling up Robot Learning in Simulation with Generative Models** (Pushkal Katara, Zhou Xian, Katerina Fragkiadaki) · [📄 Paper](https://arxiv.org/abs/2310.18308)
- ![ICLR 2024](https://img.shields.io/badge/ICLR-2024-7b4fb3?style=flat-square) **GenSim: Generating Robotic Simulation Tasks via Large Language Models** (Lirui Wang, Yiyang Ling, Zhecheng Yuan, Mohit Shridhar, Chen Bao, Yuzhe Qin, Bailin Wang, Huazhe Xu, Xiaolong Wang) · [📄 Paper](https://arxiv.org/abs/2310.01361) · [💻 Code](https://github.com/liruiw/GenSim)

## 4. 🧊 Code for Dynamic 3D/4D Scenes

Dynamic scenes whose motion and physics are specified as programs.

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2Games: Enabling Coding Agents for Gaming World Generation** (Wei Wu, Ziyang Xu, Zeyu Zhang, Yang Zhao, Hao Tang) · [📄 Paper](https://arxiv.org/abs/2610.05033) · [💻 Code](https://github.com/AIGeeksGroup/Code2Games) · `Agent` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **SimWorlds: A Multi-Agent System for Dynamic 3D Scene Creation** (Chunjiang Liu, Xiaoyuan Wang, Haoyu Chen, Yizhou Zhao, Ming-Hsuan Yang, László A. Jeni) · [📄 Paper](https://arxiv.org/abs/2607.01766) · `Agent`
- ![ICML 2026](https://img.shields.io/badge/ICML-2026-7b4fb3?style=flat-square) 🔥 **Code2Worlds: Empowering Coding LLMs for 4D World Generation** (Yi Zhang, Yunshuang Wang, Zeyu Zhang, Hao Tang) · [📄 Paper](https://arxiv.org/abs/2602.11757) · `Video`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Training and Benchmarking Code Generation for Physics-Inspired Animations** (Yanan Wang, Renxi Wang, Yongxin Wang, Xuezhi Liang, Fajri Koto, Timothy Baldwin, Xiaodan Liang, Haonan Li) · [📄 Paper](https://arxiv.org/abs/2602.10840) · `Benchmark` `Video`

## 5. ♻️ Self-Improving Code World Models

Agents that iteratively rewrite their own world or environment code from execution or visual feedback. General self-improving agents are covered by the lists in [Related Awesome Lists](#related-awesome-lists).

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models** (Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, Hao Tang) · [📄 Paper](https://arxiv.org/abs/2611.40749) · [💻 Code](https://github.com/AIGeeksGroup/Code2RSI) · `3D` `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation** (Cheng Chen, Yi Tan, Tianrun Chen, Qi Guo, Xinyao Liao, Deyi Ji, Qi Zhu, Lanyun Zhu, Keyu Wen, Zhenshan Tan, Guosheng Lin, Fayao Liu) · [📄 Paper](https://arxiv.org/abs/2611.38151) · `Video`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Self-Evolving Coding Agents: From Digital Programs to Physical-World Intelligence** (Hongcheng Gao, Jingjing Zhou, Zelin Zheng, Shijia Ge, Jay Zhu, Yazhe Wang, Jianshu Zeng, Xuan Shangguan, Di Wu, Lingyu He, Zhiqi Jia, Sihang Wu, et al.) · [📄 Paper](https://arxiv.org/abs/2609.35432) · `Agent`
- ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-7b4fb3?style=flat-square) 🔥 **SimWorld Studio: Automatic Environment Generation with Evolving Coding Agent for Embodied Agent Learning** (Haoqiang Kang, Xiaokang Ye, Yuhan Liu, Siddhant Hitesh Mantri, Lingjun Mao, James Fleming, Drishti Regmi, Lianhui Qin) · [📄 Paper](https://arxiv.org/abs/2605.09423) · `Embodied`
- ![CoRL 2024](https://img.shields.io/badge/CoRL-2024-2e8b57?style=flat-square) **Eurekaverse: Environment Curriculum Generation via Large Language Models** (William Liang, Sam Wang, Hung-Ju Wang, Osbert Bastani, Dinesh Jayaraman, Yecheng Jason Ma) · [📄 Paper](https://arxiv.org/abs/2411.01775) · [💻 Code](https://github.com/eureka-research/eurekaverse) · `Embodied`
- ![ICLR 2025](https://img.shields.io/badge/ICLR-2025-7b4fb3?style=flat-square) **OMNI-EPIC: Open-endedness via Models of human Notions of Interestingness with Environments Programmed in Code** (Maxence Faldor, Jenny Zhang, Antoine Cully, Jeff Clune) · [📄 Paper](https://arxiv.org/abs/2405.15568) · [💻 Code](https://github.com/maxencefaldor/omni-epic) · `Embodied`

## 6. 📊 Benchmarks and Datasets

Benchmarks for writing world models or simulators as code. Video-specific benchmarks are kept under Section 1.

- ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-7b4fb3?style=flat-square) 🔥 **WorldCoder-Bench: Benchmarking Physically Grounded 3D World Synthesis** (Shuo Lu, Yinuo Xu, Kecheng Yu, Siru Jiang, Yongcan Yu, Yubin Wang, Haitao Yang, Yuxiang Zhang, Bin Wang, Ran He, Jian Liang) · [📄 Paper](https://arxiv.org/abs/2606.01869) · [💻 Code](https://anonymous.4open.science/r/WorldCoder-Bench/) · `Benchmark` `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **3DSceneBench: Can Coding Agents Build Functional and Versatile 3D Worlds?** (Yani Zhang, Xinyu Wang, Hanwei Wu, Jindu Wang, Evan Sun, Wenkai Li, Siyuan Luo, Xinyuan Fu, Zonglin Di, Yiyou Sun, Yi Zhu) · [📄 Paper](https://arxiv.org/abs/2612.25847) · [💻 Code](https://github.com/PranaLabs/3DSceneBench) · `3D` `Embodied`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **WorldSolver: Can LLM Agents Simulate the Physical Dynamics via Solver Generation?** (Siru Jiang, Yongzhe Lyu, Shuo Lu, Yubin Wang, Yuxiang Zhang, Yue Liao, Bin Wang, Jian Liang, Tieniu Tan) · [📄 Paper](https://arxiv.org/abs/2610.08720) · [💻 Code](https://github.com/sirujiang/WorldSolver)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **PhysCodeBench: Benchmarking Physics-Aware Symbolic Simulation of 3D Scenes via Self-Corrective Multi-Agent Refinement** (Tianyidan Xie, Peiyu Wang, Hu Jiaxin, Yuyi Qian, Yuxuan Wang, Shenyi Wang, Rui Ma, Yanlun Peng, Lanjun Wang, Ying Tai, Jian Yang, Zili Yi) · [📄 Paper](https://arxiv.org/abs/2604.23580) · `3D`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **PhySimCode: A Benchmark and Evaluation Method for Physics Video to Code Generation** (Souraja Kundu, Aditya Gupta, Joel Julin, Yizhou Zhao, Liuyue Xie, Laszlo A. Jeni) · [📄 Paper](https://arxiv.org/abs/2610.15722) · [💻 Code](https://github.com/SourajaKundu/PhySimCode)· `Physics`
- ![ACL Findings 2025](https://img.shields.io/badge/ACL%20Findings-2025-2e8b57?style=flat-square) **Text2World: Benchmarking Large Language Models for Symbolic World Model Generation** (Mengkang Hu, Tianxing Chen, Yude Zou, Yuheng Lei, Qiguang Chen, Ming Li, Yao Mu, Hongyuan Zhang, Wenqi Shao, Ping Luo) · [📄 Paper](https://arxiv.org/abs/2502.13092)
- ![arXiv 2024](https://img.shields.io/badge/arXiv-2024-b31b1b?style=flat-square) **SimBench: A Framework for Evaluating and Diagnosing LLM-Based Digital-Twin Generation for Multi-Physics Simulation** (Jingquan Wang, Andrew Negrut, Hongyu Wang, Harry Zhang, Dan Negrut) · [📄 Paper](https://arxiv.org/abs/2408.11987) · [💻 Code](https://github.com/uwsbel/simbench)
- ![EMNLP 2023](https://img.shields.io/badge/EMNLP-2023-2e8b57?style=flat-square) **ByteSized32: A Corpus and Challenge Task for Generating Task-Specific World Models Expressed as Text Games** (Ruoyao Wang, Graham Todd, Eric Yuan, Ziang Xiao, Marc-Alexandre Côté, Peter Jansen) · [📄 Paper](https://arxiv.org/abs/2305.14879) · [💻 Code](https://github.com/cognitiveailab/BYTESIZED32)

## 7. 📚 Surveys

- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Video Generation Meets Agent Harness: Agentic Video Generation, Agentic World Modeling and Recursive Self-Improvement** (Liaoyuan Fan, Yuhao Zheng, Dongxing Mao, Hangyu Ran, Siyuan Hu, Weijia Mao, Rui Zhao, Weijia Wu, Guian Fang, Yanzhe Chen, Zeyu Zhu, Yuxin Jiang, et al.) · [📄 Paper](https://arxiv.org/abs/2610.40191) · `Video` `Agent` `RSI`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Code2Anything: Agent Harness and World Model Co-Evolution** (Ziyang Xu, Wei Wu, Zeyu Zhang, Ling Shao, Hao Tang) · [📄 Paper](https://arxiv.org/abs/2612.32888) · [💻 Code](https://github.com/AIGeeksGroup/Code2Anything) · `Agent` `RSI`
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) 🔥 **Agentic Environment Engineering for Large Language Models: A Survey of Environment Modeling, Synthesis, Evaluation, and Application** (Jiachun Li, Zhuoran Jin, Tianyi Men, Yupu Hao, Kejian Zhu, Lingshuai Wang, Dongqi Huang, Longxiang Wang, Shengjia Hua, Lu Wang, Jinshan Gao, Hongbang Yuan, et al.) · [📄 Paper](https://arxiv.org/abs/2606.12191)
- ![ACL Findings 2025](https://img.shields.io/badge/ACL%20Findings-2025-2e8b57?style=flat-square) **LLMs as Planning Formalizers: A Survey for Leveraging Large Language Models to Construct Automated Planning Models** (Marcus Tantakoun, Xiaodan Zhu, Christian Muise) · [📄 Paper](https://arxiv.org/abs/2503.18971)
- ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) **Exploring the Evolution of Physics Cognition in Video Generation: A Survey** (Minghui Lin, Xiang Wang, Yishan Wang, Shu Wang, Fengqi Dai, Pengxiang Ding, Cunxiang Wang, Zhengrong Zuo, Nong Sang, Siteng Huang, Donglin Wang) · [📄 Paper](https://arxiv.org/abs/2503.21765) · `Video`

---

## Related Directions

Influential work that uses code for rewards, static scenes, layouts, or one-off computations rather than for world dynamics.

- ![ICLR 2024](https://img.shields.io/badge/ICLR-2024-7b4fb3?style=flat-square) **Eureka: Human-Level Reward Design via Coding Large Language Models** (Yecheng Jason Ma, William Liang, Guanzhi Wang, De-An Huang, Osbert Bastani, Dinesh Jayaraman, Yuke Zhu, Linxi Fan, Anima Anandkumar) · [📄 Paper](https://arxiv.org/abs/2310.12931) · [💻 Code](https://github.com/eureka-research/Eureka)
- ![CVPR 2023](https://img.shields.io/badge/CVPR-2023-1f6feb?style=flat-square) **Infinite Photorealistic Worlds using Procedural Generation** (Alexander Raistrick, Lahav Lipson, Zeyu Ma, Lingjie Mei, Mingzhe Wang, Yiming Zuo, Karhan Kayan, Hongyu Wen, Beining Han, Yihan Wang, Alejandro Newell, Hei Law, et al.) · [📄 Paper](https://arxiv.org/abs/2306.09310) · [💻 Code](https://github.com/princeton-vl/infinigen)
- ![ICML 2024](https://img.shields.io/badge/ICML-2024-7b4fb3?style=flat-square) **SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code** (Ziniu Hu, Ahmet Iscen, Aashi Jain, Thomas Kipf, Yisong Yue, David A. Ross, Cordelia Schmid, Alireza Fathi) · [📄 Paper](https://arxiv.org/abs/2403.01248)
- ![ICLR 2024](https://img.shields.io/badge/ICLR-2024-7b4fb3?style=flat-square) **LLM-grounded Video Diffusion Models** (Long Lian, Baifeng Shi, Adam Yala, Trevor Darrell, Boyi Li) · [📄 Paper](https://arxiv.org/abs/2309.17444) · [💻 Code](https://github.com/TonyLianLong/LLM-groundedVideoDiffusion)
- ![CVPR 2025](https://img.shields.io/badge/CVPR-2025-1f6feb?style=flat-square) **The Scene Language: Representing Scenes with Programs, Words, and Embeddings** (Yunzhi Zhang, Zizhang Li, Matt Zhou, Shangzhe Wu, Jiajun Wu) · [📄 Paper](https://arxiv.org/abs/2410.16770) · [💻 Code](https://github.com/zzyunzhi/scene-language)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **NEWTON: Agentic Planning for Physically Grounded Video Generation** (Yuxiang Feng, Juncheng Wang, Chao Xu, Yijie Qian, Huihan Wang, Wenlong Hou, Yang Liu, Baigui Sun, Yong Liu, Shujun Wang) · [📄 Paper](https://arxiv.org/abs/2605.18396)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Code-based Image Generation: Benchmarking, Baselines, and Improved Rewards** (Nicole Wang, Zhanhao Liang, Xingjian Leng, Liang Zheng) · [📄 Paper](https://arxiv.org/abs/2612.02434)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Code Any Shape: Feedforward 3D Program Generation from a Single Image** (Zehan Zheng, Wei Cao, Chenlong Wang, Xingrui Wang, Esther Xu Fei, Jianwen Xie, Yaoyao Liu, Jieneng Chen, Alan Yuille) · [📄 Paper](https://arxiv.org/abs/2612.11712)
- ![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-7b4fb3?style=flat-square) **HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation** (Hanlin Chen, Chung-Ching Lin, Yuyang Zhao, Dongyue Lu, Zhengyuan Yang, Xiaofei Wang, Kevin Lin, Zhendong Wang, Yu Yang, Lijuan Wang) · [📄 Paper](https://arxiv.org/abs/2612.11499)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Code-Native Visual Intelligence** (Zechuan Zhang, Anmin Liu, Xinyu Zheng, Zongxin Yang, Yi Yang) · [📄 Paper](https://arxiv.org/abs/2612.14575)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Code as Pixels: Language Model Programs for Better Image Diffusion** (Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang) · [📄 Paper](https://arxiv.org/abs/2612.17346) · [💻 Code](https://github.com/Hongyang-Du/code_as_pixels)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness** (Jiacheng Cui, Xinyue Bi, Jiacheng Liu, Xiaohan Zhao, Zhiqiang Shen) · [📄 Paper](https://arxiv.org/abs/2612.27210) · [💻 Code](https://github.com/Jiacheng8/CEVR)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **Look Before You Code: Visual Priors for Agentic Image Generation** (Jiahang Li, Jiang Lin, Weitao Chen, Duo Li, Zili Yi) · [📄 Paper](https://arxiv.org/abs/2612.32791)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **CoCo: Code as CoT for Text-to-Image Preview and Rare Concept Generation** (Haodong Li, Chunmei Qing, Huanyu Zhang, Dongzhi Jiang, Yihang Zou, Hongbo Peng, Dingming Li, Yuhong Dai, ZePeng Lin, Juanxi Tian, Yi Zhou, Siqi Dai, Jingwei Wu) · [📄 Paper](https://arxiv.org/abs/2603.08652) · [💻 Code](https://github.com/micky-li-hd/CoCo)
- ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) **GenClaw: Code-Driven Agentic Image Generation** (Junyan Ye, Jun He, Zilong Huang, Dongzhi Jiang, Xuan Yang, Rui Chen, Weijia Li) · [📄 Paper](https://arxiv.org/abs/2605.30248) · [💻 Code](https://github.com/yejy53/GenClaw)

## Related Awesome Lists

- [Awesome-Physical-AIGC-lists](https://github.com/mengsiwei/Awesome-Physical-AIGC-lists): physics-aware generation across 3D, 4D and video, with datasets and benchmarks; companion to the IJCAI 2025 survey [Grounding Creativity in Physics](https://arxiv.org/abs/2502.07007).
- [Awesome-World-Models](https://github.com/leofan90/Awesome-World-Models): world models for video generation, embodied AI, and autonomous driving.
- [Awesome-From-Video-Generation-to-World-Model](https://github.com/ziqihuangg/Awesome-From-Video-Generation-to-World-Model): video generation evolving toward world models.
- [Awesome-Self-Improving-Agents](https://github.com/selfimproving-agent/awesome-Self-Improving-Agents): self-improvement in foundation-model agents.
- [awesome-autoresearch](https://github.com/alvinreal/awesome-autoresearch): autonomous research and improvement loops.

---

## 🤝 Contributing

Pull requests are welcome. Please add each paper to its primary section in the format below, keeping the list in reverse chronological order:

```markdown
- ![CVPR 2026](https://img.shields.io/badge/CVPR-2026-1f6feb?style=flat-square) 🔥 **Paper Title** (Author One, Author Two) · [📄 Paper](https://arxiv.org/abs/XXXX.XXXXX) · [💻 Code](https://github.com/owner/repo) · `Video`
```

Badge colors: ![](https://img.shields.io/badge/arXiv-b31b1b?style=flat-square) preprint, ![](https://img.shields.io/badge/CV%20conference-1f6feb?style=flat-square) vision conference, ![](https://img.shields.io/badge/ML%20venue-7b4fb3?style=flat-square) machine learning venue, ![](https://img.shields.io/badge/journal-1d7486?style=flat-square) journal, ![](https://img.shields.io/badge/other%20venue-2e8b57?style=flat-square) other conference, ![](https://img.shields.io/badge/workshop-6a737d?style=flat-square) workshop. 🔥 marks papers from 2026. Tags mark secondary topics of a paper listed in another section.

---

## Star History

<p align="center">
<a href="https://star-history.com/#pinglmlcv/Awesome-Code-World-Models&Date">
<img src="https://api.star-history.com/svg?repos=pinglmlcv/Awesome-Code-World-Models&type=Date" width="80%" alt="Star History Chart">
</a>
</p>
