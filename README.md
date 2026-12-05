### Arul Selvam Periyasamy

**Robotic Perception Expert** at [Neura Robotics](https://www.neura-robotics.com/). I work on perception and learning for **embodied systems**, connecting vision, language, and action on real platforms.

**Personal interests:** **agentic robotics** and **Graph-as-Policy (GaP)**. I am exploring a **real → sim → real** pipeline to scale **variational automation**: persistent manipulation across many task instances where objects differ in geometry and pose, not one-off demos. The loop couples **RoboSimStudio** (rebuild and vary real tasks in simulation) with **agentic self-learning** (a coding agent writes, runs, and revises GaP workflows from simulation feedback) before deployment on hardware.

**Earlier work** (still part of how I build systems): multi-object **6D pose** estimation and tracking, synthetic data, and competition-scale autonomous manipulation (**Team NimbRo** / **NimbRo Picking**).

**Background:** Ph.D., University of Bonn (Autonomous Intelligent Systems); research scientist in edge computing, Siemens AG.

**Topics:** agentic robotics · graph-as-policy · real2sim / sim2real · variational automation · 3D perception · embodied AI

#### Graph-as-Policy in action

<a href="https://github.com/SelvamArul/SelvamArul/blob/main/assets/episode_0020_oblique.mp4">
  <img src="https://raw.githubusercontent.com/SelvamArul/SelvamArul/main/assets/episode_0020_poster.jpg" alt="Graph-as-Policy in action: click to play demo video" width="100%" />
</a>

<sub>Click the image to play the demo (~2 min).</sub>

*Recorded simulation episode: a **Graph-as-Policy** workflow, an explicit skill graph rather than a single end-to-end learned policy, for perception, manipulation, and task logic.*

**From ~1:30** the last object in the bin rests against the wall; the robot performs a **nudge** to shift it toward the center so later grasps remain reliable. That nudge was not hand-authored: **agentic self-learning** added the behavior after reading failures on earlier simulation episodes (objects hugging the bin wall blocking picks) and editing the GaP workflow and its scripts until the batch succeeded.

**Graph-as-Policy (GaP)** compiles a natural-language task into a verified graph of modular skills, improves it using simulation feedback, and runs that **graph** on simulators and real robots. It targets *variational automation*, reliable performance across varying instances.  
[Code](https://github.com/graph-robots/graph-as-policy) · [Paper](https://arxiv.org/abs/2607.05369) · [Project page](https://graph-robots.github.io/gap/)

**Agentic self-learning** closes the loop around GaP: a coding agent authors a `workflow.json` policy, GaP validates it, **RoboSimStudio** rolls it out on training episodes, structured **feedback** (state, relations, outcomes) is rendered for the agent, and the agent edits the policy, including new tactics such as the nudge above, until scores or budgets are met; the best iterate is then scored held-out and can run on hardware.  
[Code](https://github.com/graph-robots/agentic-self-learning) · [Paper](https://arxiv.org/abs/2611.09030) · [Project page](https://graph-robots.github.io/agentic-self-learning/)

[Publications & CV](https://selvamarul.github.io/) · [LinkedIn](https://www.linkedin.com/in/arulselvamperiyasamy)