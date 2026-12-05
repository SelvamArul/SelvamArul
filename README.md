### Arul Selvam Periyasamy

**Robotic Perception Expert** at [Neura Robotics](https://www.neura-robotics.com/). I work on perception and learning for **embodied systems**—connecting vision, language, and action on real platforms.

**Now:** **agentic robotics** and **Graph-as-Policy (GaP)**. I focus on a **real → sim → real** pipeline that scales **variational automation**: persistent manipulation across many task instances where objects differ in geometry and pose, not one-off demos. That loop couples **RoboSimStudio** (rebuild and vary real tasks in simulation) with **agentic self-learning** (a coding agent writes, runs, and revises GaP workflows from simulation feedback) before deployment on hardware.

**Earlier work** (still part of how I build systems): multi-object **6D pose** estimation and tracking, synthetic data, and competition-scale autonomous manipulation (**Team NimbRo** / **NimbRo Picking**).

**Background:** Ph.D., University of Bonn (Autonomous Intelligent Systems); research scientist in edge computing, Siemens AG.

**Topics:** agentic robotics · graph-as-policy · real2sim / sim2real · variational automation · 3D perception · embodied AI

#### Graph-as-Policy in action

<video src="./assets/episode_0020_oblique.mp4" controls muted playsinline style="max-width:100%;">
  <a href="./assets/episode_0020_oblique.mp4">Download video</a>
</video>

*Recorded episode showing a **Graph-as-Policy** workflow executing in simulation: a typed skill graph (not a monolithic policy) stepping through perception, manipulation, and task-specific logic.*

**Graph-as-Policy (GaP)** compiles a natural-language task into a verified graph of modular skills, improves it using simulation feedback, and runs that **graph** on simulators and real robots. It targets *variational automation*—reliable performance across varying instances.  
[Code](https://github.com/graph-robots/graph-as-policy) · [Paper](https://arxiv.org/abs/2607.05369) · [Project page](https://graph-robots.github.io/gap/)

**Agentic self-learning** closes the loop around GaP: a coding agent authors a `workflow.json` policy, GaP validates it, **RoboSimStudio** rolls it out on training episodes, structured **feedback** (state, relations, outcomes) is rendered for the agent, and the agent edits the policy iteration until scores or budgets are met—then the best iterate is evaluated held-out and can be run on the real system.  
[Code](https://github.com/graph-robots/agentic-self-learning) · [Paper](https://arxiv.org/abs/2611.09030) · [Project page](https://graph-robots.github.io/agentic-self-learning/)

[Publications & CV](https://selvamarul.github.io/) · [LinkedIn](https://www.linkedin.com/in/arulselvamperiyasamy)