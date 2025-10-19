# Utama‑Core Overview

Utama‑Core is the central software stack used by **Team Utama** for RoboCup’s Small Size League (SSL).  It provides high‑level strategies, low‑level skills, motion‑planning algorithms, simulator interfaces and a team controller for both simulation and real robots.  The codebase is designed around modular folders with clear responsibilities and uses the [`pixi`](https://pixi.sh/latest/) environment manager.  The sections below summarise each module, describe how they interact and reference the relevant source files.

---

## Field conventions
- All coordinates and velocities will be in meters or meters per second.
- All angular properties will be in radians or radians per second, normalised between [pi, -pi]. A heading of radian 0 indicates a robot facing towards the positive x-axis (ie left to right).
- Unless otherwise stated, the coordinate system is aligned such that blue robots are on the left and yellow robots are on the right.

![field_guide](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/assets/images/field_guide.jpg)

---

## Robot IDs

![robot_ids](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/assets/images/robot_ids.svg)

---

## Folder hierarchy

The repository follows a clear folder structure with each directory serving a distinct purpose:

| Folder | Description | Key files |
|-------|------------|-----------|
| `strategy` | Implements high‑level decision making via behaviour trees (coach AI, plays and tactics).  It controls role assignment and team strategy. | `utama_core/strategy/README.md` explains roles, tactics and plays; see below. |
| `skills` | Contains low‑level actions for individual robots (move to the ball, receive passes, shoot, clear ball, etc.).  Each skill is stateless and operates on one robot. | e.g., `go_to_ball.py`, `score_goal.py`|
| `motion_planning` | Provides motion‑planning algorithms for path generation and collision avoidance, including RRT* and Dynamic Window approaches. | `planning/path_planner.py` (WORK IN PROGRESS) |
| `team_controller` | Interfaces with vision, referee and robots; processes network packets and sends commands to the hardware or simulator. | `utama_core/team_controller/README.md` |
| `run` | Contains the main running loop, combining refiners and predictors for the game state. | `main.py` |
| `global_utils` | Utility functions and classes used across modules (math utilities, network helpers). | `global_utils/math_utils.py` |
| `entities` | Data structures representing game state (ball, robots, field, referee data) and namedtuples for vision and command packets. | `entities/data`, `entities/game`, `entities/referee` |
| `rsoccer_simulator` | A lightweight simulator environment adapted from RobôCIn’s rSoccer for reinforcement‑learning and testing. | `SSLStandardEnv` class and environment definitions |
| `replay` | Handles saving and replaying games; stores `.pkl` files that can be reconstructed in the simulator. |  |
| `tests` | Unit tests covering various modules. |  |

---

## Motion planning

Robots must navigate the field while avoiding obstacles and respecting SSL rules (e.g., defence areas).  The `motion_planning` module implements several planners:

(WORK IN PROGRESS)

---

## Team Controller – interfacing with hardware and vision [README](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/utama_core/team_controller/README.md)

The `team_controller` module handles communication with the simulator or real robots:

- To run a full simulation, start `grSim`, the SSL Game Controller and an AutoReferee in separate terminals.  grSim’s default settings must be adjusted to broadcast vision data on port 10006 and the correct division (Div B).  
- The data flow diagram shows that vision and referee modules send UDP multicast packets to the team controller, which processes them and then sends commands to robots.  

Within the codebase:

- **Controllers** manage communication with the simulation, real robots and the game controller. 
- **Data** modules process incoming packets.  Referee data classes parse referee messages and expose methods such as `get_latest_referee_data()` and `get_stage()`.  Vision data receivers read UDP packets and update namedtuples for ball and robot positions.  
- **Utils** handle network communication via UDP sockets.  

---

## RSoccer simulator and environments

Utama‑Core includes a lightweight simulator adapted from RobôCIn’s rSoccer project.  The simulator implements `SSLStandardEnv` and other environments for reinforcement learning.  Key points:

- The environment is initialised with parameters such as field type (Division A/B/HW), number of robots per team, time step and optional starting formations.  The observations include `FrameData` (positions of ball and robots) and `RobotInfo` lists for each team.  Actions are 5‑dimensional vectors specifying translational velocity, angular velocity, kick power and whether the dribbler is active.  
- The simulator inverts the y‑axis and orientation relative to grSim, so inputs and outputs must be transformed accordingly.  
- The API exposes **teleport functions** to reposition the ball and robots, useful for resetting scenarios during training.  
- Overlay drawing functions allow rendering points, lines and polygons for debugging and visualisation.  

These environments enable reinforcement‑learning research and training for robot soccer skills.  The rSoccer simulator is documented in a peer‑reviewed paper published in the *RoboCup 2021: Robot World Cup XXIV* proceedings.  The abstract notes that rSoccer provides an open‑source simulator for small‑size robot soccer, supports OpenAI Gym environments and benchmark tasks, and helps teams explore reinforcement‑learning approaches.  This paper lends academic credibility to the simulator.

---

## Additional utilities

- **Global utilities** in `global_utils` provide math functions, network helpers and other common tools.  For example, `math_utils` includes vector operations and angle calculations used throughout motion planning and skills.  
- **Replay system** – the `replay` directory enables saving games to `.pkl` files and replaying them in the simulator, useful for analysis and debugging.  
- **Testing** – the `tests` folder contains `pytest` files to validate modules; developers should run `pixi run tests` to ensure new code passes the existing suite.

---
 
