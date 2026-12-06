### Arul Selvam Periyasamy

**Robotic Perception Expert** at [Neura Robotics](https://www.neura-robotics.com/). I work on embodied perception and learning for real robots.

**Personal interests:** **agentic robotics** and **[Graph-as-Policy (GaP)](https://graph-robots.github.io/gap/)**. I am exploring a **real → sim → real** pipeline to scale **variational automation**: persistent manipulation across many task instances where objects differ in geometry and pose, not one-off demos. The loop couples **[RoboSimStudio](https://robosimstudio.github.io/)** (rebuild and vary real tasks in simulation) with **[agentic self-learning](https://graph-robots.github.io/agentic-self-learning/)** (a coding agent writes, runs, and revises GaP workflows from simulation feedback) before deployment on hardware.

**Earlier work** (still part of how I build systems): multi-object **6D pose** estimation and tracking, synthetic data, and autonomous bin picking (**[Team NimbRo](https://www.ais.uni-bonn.de/index.html)** / **[NimbRo Picking](https://www.ais.uni-bonn.de/nimbro/Picking/index.html)**).

**Background:** Ph.D., University of Bonn (Autonomous Intelligent Systems); research scientist in edge computing, Siemens AG.

**Topics:** agentic robotics · graph-as-policy · real2sim / sim2real · variational automation · 3D perception · embodied AI

#### Graph-as-Policy in action

![Graph-as-Policy in action](./assets/episode_0020_preview.gif)

<sub>[Watch full resolution (~2 min)](https://cdn.jsdelivr.net/gh/SelvamArul/SelvamArul@main/assets/episode_0020_oblique.mp4)</sub>

*Recorded simulation episode: a **Graph-as-Policy** workflow, an explicit skill graph rather than a single end-to-end learned policy, for perception, manipulation, and task logic.*

**The last object in the bin** rests against the wall; the robot performs a **nudge** to shift it toward the center so later grasps remain reliable. That nudge was not hand-authored: **[agentic self-learning](https://graph-robots.github.io/agentic-self-learning/)** added the behavior after reading failures on earlier simulation episodes (objects hugging the bin wall blocking picks) and editing the GaP workflow and its scripts until the batch succeeded.

**[Graph-as-Policy (GaP)](https://graph-robots.github.io/gap/)** compiles language into a verified skill graph, refines it in simulation, and runs it on sim and real robots for *variational automation*.

**[Agentic self-learning](https://graph-robots.github.io/agentic-self-learning/)** has a coding agent write and revise GaP workflows from **[RoboSimStudio](https://robosimstudio.github.io/)** rollouts and simulation feedback (including tactics such as the nudge above).

[Publications & CV](https://selvamarul.github.io/) · [LinkedIn](https://www.linkedin.com/in/arulselvamperiyasamy)