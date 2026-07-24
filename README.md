<img align="right" width="200" src="assets/musa.jpg" alt="Musa Khan">

# Hi, I'm Musa 👋

Machine learning researcher and engineer. BS in Computer Science and Mathematics from NYU Abu Dhabi, with a semester at NYU Courant taking graduate ML courses.

I care about why a method works, how it compares to the alternatives, and what the literature actually says: then I go build the thing.

- 🔬 Currently: Machine Learning Research Assistant @ Clinical AI Lab, NYU Abu Dhabi

<br clear="right">

## Research

**Adapting LLMs to Arabic medical tasks.** Parameter-efficient targeted LoRA adaptation, where the layers to adapt are chosen using activation patching and KL divergence evidence rather than picked by convention. Also aligned Arabic and English representations at the identified probe layer. Evaluated against general purpose models, medical models, and standard adaptation baselines. Submitted to EMNLP 2026.

**Learned cost models for compilers.** Extended the LOOPer and DRL-based PEARL cost models in Tiramisu, comparing GNNs, transformers, and recurrent architectures for the cost prediction component.

**Deep RL for robot self-flocking.** Extending work on non-holonomic robot flocking from range and bearing data, and the harder range-only case: built the simulation environment and a PPO-based training strategy.

**Self-supervised world models.** Implemented a JEPA to model agent trajectories in a two-room environment, trained on 2.5M frames with VICReg for collapse prevention. Placed 2nd of 36 teams in the graduate CSCI-GA.2572 Deep Learning course competition.

## Systems and engineering

The research above only works if the engineering underneath it does, so a lot of my time goes to training infrastructure, HPC jobs, experiment tracking, evaluation pipelines, and data tooling. Outside of ML I've built interpreters and worked through operating systems, compilers, networks, and programming language semantics.

## LLM Engineering

MCP servers and tool calling to connect models to real systems, multi step workflows with explicit failure handling, and evals that separate retrieval failures from generation failures.

## Tech

Python (PyTorch, scikit-learn, numpy, pandas, W&B), C, C++, JavaScript (ReactJS, NextJS, Node), SQL, Git, Bash, OCaml

## Selected work

| Project | What it is |
| --- | --- |
| Cross-lingual Medical Adaptation | https://github.com/MusaToTheMoon/Adaptation |
| JEPA World Model | Joint embedding predictive architecture trained with VICReg on agent trajectories |
| MiniOO Interpreter | Interpreter for an Object-Oriented language in OCaml: static scoping checks and small-step operational semantics |

## Reach me

- Email: musa.khan@nyu.edu
- LinkedIn: https://www.linkedin.com/in/musa-ji

⚡ Fun fact: I come from Jhelum, Pakistan where Alexander the Great fought the famous Battle of the Hydaspes (Jhelum) with King Porus of the Paurava kingdom.
