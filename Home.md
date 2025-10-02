# Utama‑Core Overview

Utama‑Core is the central software stack used by **Team Utama** for RoboCup’s Small Size League (SSL).  It provides high‑level strategies, low‑level skills, motion‑planning algorithms, simulator interfaces and a team controller for both simulation and real robots.  The codebase is designed around modular folders with clear responsibilities and uses the [`pixi`](https://pixi.sh/latest/) environment manager.  The sections below summarise each module, describe how they interact and reference the relevant source files.

---

### Field conventions
- All coordinates and velocities will be in meters or meters per second.
- All angular properties will be in radians or radians per second, normalised between [pi, -pi]. A heading of radian 0 indicates a robot facing towards the positive x-axis (ie left to right).
- Unless otherwise stated, the coordinate system is aligned such that blue robots are on the left and yellow robots are on the right.

![field_guide](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/assets/images/field_guide.jpg)

---

### Robot IDs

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

## Entities – representing game state

The `entities` package provides data classes and namedtuples used across the project:

- **Data layer** – contains namedtuple declarations such as `vision.py` (outputs from the vision system) and `command.py` (commands sent to robots).  
- **Game layer** – holds classes for the `Game` (record of frames), `field.py` (predefined positions of field objects stored as Shapely geometries), `ball.py` and `robot.py` (placeholders for persistent entities), and `team_info.py` which stores a team’s name, score, cards and timeout information.  The `TeamInfo.parse_referee_packet` method updates these attributes from referee packets.  
- **Referee layer** – classes such as `RefereeCommand` and `Stage` map referee command and stage IDs to names and provide factory methods `from_id()`. (WORK IN PROGRESS)

These data structures provide a shared representation of the world state and are consumed by strategy, skills and motion‑planning modules.

---

## Strategy – coach AI, roles and plays

The `strategy` module implements high‑level decision making.  The [README](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/utama_core/strategy/README.md) explains in detail the important distinction between **roles**, **tactics** and **plays**.

| Feature    | Role                    | Tactic                      | Play                               |
| :--------- | :---------------------- | :-------------------------- | :--------------------------------- |
| **Scope** | Individual Robot        | Entire Team                 | 2-3 Robots                         |
| **Purpose**| Defines a robot's job   | Defines team's strategy     | A specific, rehearsed action       |
| **Duration**| Dynamic, can change instantly | Situational, lasts for a phase | Short-term, finite sequence        |
| **Example**| `Attacker`, `Goalie`    | `ATTACKING`, `DEFENDING`    | "Dynamic Pass", "Give-and-Go"      |

### Py‑tree representation

The strategy is implemented as a **behaviour tree** (py‑tree):

| Node Type | Discription | Examples |
|-------| ------------------- | ----------- |
| **Composite nodes** | A **Sequence** executes children in order until one fails; A **Selector** runs children until one succeeds;  **Parallel** node executes children concurrently and uses a policy to determine success | Sequence, Selector, Parallel |
| **Leaf nodes** | **Action** nodes perform tasks; **Condition** nodes ask a question about the world | Actions(move, kick, assing roles), Condition(Has_ball?) |
| **Decorator nodes** | This node wraps a single child and modifies its result| Inverter, RetryUntilSuccessful |


### Main tree and dynamic role assignment

The repository’s tree runs on a sideline computer and dictates the team’s strategy.  The top‑level tree handles kickoff states and general play.  Within normal play, the coach

1. **Checks Referee state** to determine if there are specific actions to perform outside of the standard gameplay cycle. For example, Ball Placement, Penalty, STOP, etc.
2. **Analyzes the field state** by reading sensor data.  
3. **Determines the strategic mode** (attacking, defending or contesting) based on ball possession and other factors; this includes considering ball location, team momentum and numerical advantage around the ball.  
4. **Assigns dynamic roles** by mapping robots to roles appropriate for the current tactic.  For example, when attacking, the coach assigns one robot as the goalie, one as the attacker (nearest to the ball), two wingers and a midfield supporter.  When defending, roles change to primary defender, support defenders and midfield pressers.  
5. **Chooses a team play** such as orchestrating a passing play (ensuring a pass is the best option) or updating a defensive formation.

---

## Skills – robot‑level actions

The `skills` package contains stateless functions that map a game state and motion controller to a robot command.  Each skill operates on a single robot and uses global information from the `Game`.  Examples include:

- **`go_to_ball(game, motion_controller, robot_id, dribble_when_near=True)`** – moves a robot towards the ball using a motion controller.  It computes the target orientation from the robot to the ball and calls a lower‑level `move()` function.  If the robot is within a specified threshold distance, dribbling is activated.

- **`score_goal(game, motion_controller, shooter_id)`** – attempts to score by computing the best shooting angle using ray casting.  The function calculates shadows cast by defenders on the goal line, finds open gaps, assesses shot quality, and either kicks the ball or rotates to face the optimal direction.  If the robot doesn’t have the ball, it calls `go_to_ball` to acquire possession.

- **Other skills** (not exhaustively listed) handle passing, receiving, dribbling, clearing, turning on the spot and stopping.  These skills wrap motion planning and control primitives and can be used in behaviour trees.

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
 
