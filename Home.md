# Utama‑Core Overview

Utama‑Core is the central software stack used by **Team Utama** for RoboCup’s Small Size League (SSL).  It provides high‑level strategies, low‑level skills, motion‑planning algorithms, simulator interfaces and a team controller for both simulation and real robots.  The codebase is designed around modular folders with clear responsibilities and uses the [`pixi`](https://pixi.sh/latest/) environment manager.  The sections below summarise each module, describe how they interact and reference the relevant source files.

---

## Setup guidelines

Utama‑Core uses the **pixi** package manager to install dependencies and manage a virtual environment.  To set up the project:

1. Install the `pixi` package manager.  On Unix systems you can run `curl -fsSL https://pixi.sh/install.sh | sh` and on Windows follow the official instructions【708153043711469†L6-L11】(cred:9).  
2. After installation, run `pixi install` from the repository root to install Python dependencies and create the environment【708153043711469†L6-L11】(cred:9).  
3. Run `pixi shell` to enter the environment.  You can also run tasks directly without entering a shell, e.g., `pixi run main` to start `main.py`【708153043711469†L17-L24】(cred:9).  
4. Run `pixi run precommit-install` to set up pre‑commit hooks for automatic linting【708153043711469†L17-L24】(cred:9).  
5. Use `pixi run tests` to execute the test suite and `pixi run replay --replay-file <file_name>` to replay saved games【708153043711469†L17-L24】(cred:9).

Additional notes from the README:

- If VS Code selects the wrong Python interpreter, use **Ctrl + Shift + P → “Select Interpreter”** to choose the pixi environment【708153043711469†L13-L16】(cred:9).  
- For one‑off runs outside the environment, use `pixi run python path/to/file.py`【708153043711469†L13-L16】(cred:9).  
- A pre‑commit hook ensures code is formatted with [Ruff](https://ruff.rs/) before commits【708153043711469†L17-L24】(cred:9).  

### SSL Vision network setup

To test with real SSL vision hardware, the README outlines how to allow UDP multicast packets on port 10006 and configure WSL on Windows【708153043711469†L51-L65】(cred:8).  These steps ensure that the vision laptop and local machine share multicast traffic.  Follow those instructions when connecting real robots.

### Code writing and CI policies

- Use Python type hints in all functions and document modules via per‑folder `README.md` files【708153043711469†L81-L85】(cred:9).  
- Use the **Black** formatter; VS Code users can set `"editor.defaultFormatter": "ms-python.black-formatter"` and enable `"editor.formatOnSave": true`【708153043711469†L87-L95】(cred:9).  
- Continuous integration (CI) runs the test suite via `pytest` and checks code style with Ruff【708153043711469†L97-L101】(cred:9).  
- Developers should work on their own branches and avoid pushing directly to `main`.  Run the pre‑commit hooks before committing【708153043711469†L104-L107】(cred:9).  
- The README lists troubleshooting steps for locale warnings when the pre‑commit hook fails【708153043711469†L107-L114】(cred:8).

### Field conventions

- Coordinates and velocities use SI units (metres and metres s⁻¹) and angles are in radians normalised to ±π【708153043711469†L45-L47】(cred:9).  The field is oriented so that blue robots attack left‑to‑right【708153043711469†L45-L48】(cred:9).

---

## Folder hierarchy

The repository follows a clear folder structure with each directory serving a distinct purpose【708153043711469†L69-L79】(cred:9):

| Folder | Description | Key files |
|-------|------------|-----------|
| `strategy` | Implements high‑level decision making via behaviour trees (coach AI, plays and tactics).  It controls role assignment and team strategy. | `utama_core/strategy/README.md` explains roles, tactics and plays; see below. |
| `skills` | Contains low‑level actions for individual robots (move to the ball, receive passes, shoot, clear ball, etc.).  Each skill is stateless and operates on one robot. | e.g., `go_to_ball.py`, `score_goal.py`|
| `motion_planning` | Provides motion‑planning algorithms for path generation and collision avoidance, including RRT* and Dynamic Window approaches. | `planning/path_planner.py` (RRTPlanner, DynamicWindowPlanner, BisectorPlanner) |
| `team_controller` | Interfaces with vision, referee and robots; processes network packets and sends commands to the hardware or simulator. | `utama_core/team_controller/README.md` |
| `run` | Contains the main running loop, combining refiners and predictors for the game state. | `main.py` |
| `global_utils` | Utility functions and classes used across modules (math utilities, network helpers). | `global_utils/math_utils.py` |
| `entities` | Data structures representing game state (ball, robots, field, referee data) and namedtuples for vision and command packets【318875218181894†L2-L24】(cred:9). | `entities/data`, `entities/game`, `entities/referee` |
| `rsoccer_simulator` | A lightweight simulator environment adapted from RobôCIn’s rSoccer for reinforcement‑learning and testing【327318013910769†L1-L7】(cred:9). | `SSLStandardEnv` class and environment definitions |
| `replay` | Handles saving and replaying games; stores `.pkl` files that can be reconstructed in the simulator【708153043711469†L79-L79】(cred:8). |  |
| `tests` | Unit tests covering various modules. |  |

---

## Entities – representing game state

The `entities` package provides data classes and namedtuples used across the project【318875218181894†L2-L24】(cred:9):

- **Data layer** – contains namedtuple declarations such as `vision.py` (outputs from the vision system) and `command.py` (commands sent to robots)【318875218181894†L6-L10】(cred:9).  
- **Game layer** – holds classes for the `Game` (record of frames), `field.py` (predefined positions of field objects stored as Shapely geometries), `ball.py` and `robot.py` (placeholders for persistent entities), and `team_info.py` which stores a team’s name, score, cards and timeout information【318875218181894†L13-L26】(cred:9).  The `TeamInfo.parse_referee_packet` method updates these attributes from referee packets【318875218181894†L17-L26】(cred:9).  
- **Referee layer** – classes such as `RefereeCommand` and `Stage` map referee command and stage IDs to names and provide factory methods `from_id()`【318875218181894†L27-L47】(cred:9).

These data structures provide a shared representation of the world state and are consumed by strategy, skills and motion‑planning modules.

---

## Strategy – coach AI, roles and plays

The `strategy` module implements high‑level decision making.  The README explains the important distinction between **roles**, **tactics** and **plays**: a **role** defines an individual robot’s job (e.g., attacker or goalie), a **tactic** defines the team’s overall strategy (e.g., attacking or defending), and a **play** is a specific rehearsed sequence executed by a subset of robots【887908479004220†L11-L17】(cred:9).  Roles, tactics and plays form a hierarchy: the coach AI chooses a tactic, assigns roles accordingly and may then initiate a play【887908479004220†L22-L27】(cred:9).

### Py‑tree representation

The strategy is implemented as a **behaviour tree** (py‑tree).  The README defines the core node types【887908479004220†L31-L43】(cred:9):

- **Composite nodes** direct the flow.  A **Sequence** executes children in order until one fails【887908479004220†L50-L58】(cred:9).  A **Selector** runs children until one succeeds【887908479004220†L60-L68】(cred:9).  A **Parallel** node executes children concurrently and uses a policy to determine success (e.g., succeed when any child succeeds)【887908479004220†L69-L76】(cred:9).  
- **Leaf nodes** do the work: **Action** nodes perform tasks (move, kick, assign roles) and return `SUCCESS`, `FAILURE` or `RUNNING`【887908479004220†L84-L90】(cred:9).  **Condition** nodes ask a question about the world and return success or failure【887908479004220†L93-L97】(cred:9).  
- **Decorator nodes** wrap a single child and modify its result: examples include **Inverter** (inverts success and failure), **Succeeder**, **Failer**, **Repeater** and **RetryUntilSuccessful**【887908479004220†L101-L116】(cred:9).

### Coach tree and dynamic role assignment

The repository’s coach tree runs on a sideline computer and dictates the team’s strategy.  The top‑level tree handles kickoff states and general play【887908479004220†L122-L165】(cred:9).  Within normal play, the coach

1. **Analyzes the field state** by reading sensor data【887908479004220†L133-L135】(cred:9).  
2. **Determines the strategic mode** (attacking, defending or contesting) based on ball possession and other factors; this includes considering ball location, team momentum and numerical advantage around the ball【887908479004220†L167-L190】(cred:8).  
3. **Assigns dynamic roles** by mapping robots to roles appropriate for the current tactic【887908479004220†L196-L211】(cred:9).  For example, when attacking, the coach assigns one robot as the goalie, one as the attacker (nearest to the ball), two wingers and a midfield supporter【887908479004220†L204-L209】(cred:9).  When defending, roles change to primary defender, support defenders and midfield pressers【887908479004220†L215-L219】(cred:9).  
4. **Chooses a team play** such as orchestrating a passing play (ensuring a pass is the best option) or updating a defensive formation【887908479004220†L153-L164】(cred:9).

### Implementation principles and action nodes

To simplify the design, the coach behaviour tree is separated from the **player action map**【887908479004220†L223-L229】(cred:9).  Only one main play runs at a time; other robots perform fallback behaviours based on their roles【887908479004220†L223-L229】(cred:9).  The README lists an exhaustive set of stateless **action nodes** such as `Pass Ball`, `Receive Ball`, `Go to Ball`, `Go to Point`, `Turn On Spot`, `Clear Ball`, `Shoot Ball`, `Go to Open Space`, `ManMark`, `Defend_Goal` and more【887908479004220†L235-L249】(cred:9).  Each action works on a single robot and abstracts away motion planning and control.【887908479004220†L235-L249】(cred:9)

The design flow for each coach tree is:

1. **Game analysis** – decide tactic (attack/defend/contest).  
2. **Assign roles** based on the tactic.  
3. **Run the chosen play** and choose involved robots.  
4. **Execute default behaviours** for other robots (e.g., positioning)【887908479004220†L250-L256】(cred:9).

A base strategy pseudocode in the README illustrates these decisions, including decisions about shooting, passing, or going to the ball when attacking, and blocking or man‑marking when defending【887908479004220†L260-L280】(cred:8).

---

## Skills – robot‑level actions

The `skills` package contains stateless functions that map a game state and motion controller to a robot command.  Each skill operates on a single robot and uses global information from the `Game`.  Examples include:

- **`go_to_ball(game, motion_controller, robot_id, dribble_when_near=True)`** – moves a robot towards the ball using a motion controller.  It computes the target orientation from the robot to the ball and calls a lower‑level `move()` function【150164149890721†L6-L29】(cred:8).  If the robot is within a specified threshold distance, dribbling is activated【150164149890721†L18-L29】(cred:8).

- **`score_goal(game, motion_controller, shooter_id)`** – attempts to score by computing the best shooting angle using ray casting.  The function calculates shadows cast by defenders on the goal line, finds open gaps, assesses shot quality, and either kicks the ball or rotates to face the optimal direction【551806170883259†L91-L187】(cred:8).  If the robot doesn’t have the ball, it calls `go_to_ball` to acquire possession【551806170883259†L298-L324】(cred:8).

- **Other skills** (not exhaustively listed) handle passing, receiving, dribbling, clearing, turning on the spot and stopping.  These skills wrap motion planning and control primitives and can be used in behaviour trees.

---

## Motion planning

Robots must navigate the field while avoiding obstacles and respecting SSL rules (e.g., defence areas).  The `motion_planning` module implements several planners【201192073826225†L55-L58】(cred:8):

- **RRTPlanner** – a stateless class implementing the Rapidly‑exploring Random Tree Star (RRT*) algorithm for global path planning.  It randomly explores the field while avoiding obstacles and returns a list of waypoints to the target【201192073826225†L55-L63】(cred:8).  The `path_to()` method returns a waypoint list for a given robot and target【201192073826225†L135-L145】(cred:8).  Parameters such as safe obstacle radius, stopping distance and exploration bias are configurable【201192073826225†L62-L68】(cred:8).

- **DynamicWindowPlanner** – a stateless planner that samples velocities and uses a dynamic window approach to choose the best motion segment considering the robot’s dynamics and obstacle proximity【201192073826225†L276-L341】(cred:8).  It returns the next waypoint and a score based on progress towards the target and obstacle penalties【201192073826225†L324-L342】(cred:8).

- **BisectorPlanner** – a planner that constructs a perpendicular bisector between the robot and the target and samples points along that line to find a collision‑free intermediate waypoint【201192073826225†L429-L550】(cred:8).  It is useful for quickly navigating around obstacles during set‑piece plays.

These planners are encapsulated by motion controllers that maintain state and switch between planners based on context.

---

## Team Controller – interfacing with hardware and vision

The `team_controller` module handles communication with the simulator or real robots.  According to its README:

- The controller requires Python 3.10 and dependencies such as `protobuf==3.20.3` and `numpy`【496162868891755†L6-L11】(cred:8).  
- To run a full simulation, start `grSim`, the SSL Game Controller and an AutoReferee in separate terminals【496162868891755†L14-L16】(cred:8).  grSim’s default settings must be adjusted to broadcast vision data on port 10006 and the correct division (Div B)【708153043711469†L51-L65】(cred:8).  
- The data flow diagram shows that vision and referee modules send UDP multicast packets to the team controller, which processes them and then sends commands to robots【496162868891755†L20-L23】(cred:8).  

Within the codebase:

- **Controllers** manage communication with simulation, real robots and the game controller【496162868891755†L38-L45】(cred:8).  Some controllers, such as game control, are planned for future implementation【496162868891755†L44-L45】(cred:8).  
- **Data** modules process incoming packets.  Referee data classes parse referee messages and expose methods such as `get_latest_referee_data()` and `get_stage()`【496162868891755†L49-L63】(cred:8).  Vision data receivers read UDP packets and update namedtuples for ball and robot positions【496162868891755†L56-L63】(cred:8).  
- **Utils** handle network communication via UDP sockets【496162868891755†L66-L71】(cred:8).  
- **Tests** cover vision receivers and other utilities【496162868891755†L72-L75】(cred:8).  
- The module contains a `main` script which is currently a placeholder【496162868891755†L76-L79】(cred:7).

---

## RSoccer simulator and environments

Utama‑Core includes a lightweight simulator adapted from RobôCIn’s rSoccer project.  The simulator implements `SSLStandardEnv` and other environments for reinforcement learning【327318013910769†L1-L7】(cred:9).  Key points:

- The environment is initialised with parameters such as field type (Division A/B/HW), number of robots per team, time step and optional starting formations【327318013910769†L10-L19】(cred:9).  The observations include `FrameData` (positions of ball and robots) and `RobotInfo` lists for each team【327318013910769†L36-L41】(cred:9).  Actions are 5‑dimensional vectors specifying translational velocity, angular velocity, kick power and whether the dribbler is active【327318013910769†L43-L51】(cred:9).  
- The simulator inverts the y‑axis and orientation relative to grSim, so inputs and outputs must be transformed accordingly【327318013910769†L52-L56】(cred:8).  
- The API exposes **teleport functions** to reposition the ball and robots, useful for resetting scenarios during training【327318013910769†L58-L83】(cred:8).  
- Overlay drawing functions allow rendering points, lines and polygons for debugging and visualisation【327318013910769†L86-L153】(cred:8).  

The `src/ssl/README.md` further describes several available RL environments:

- **SSLStaticDefenders‑v0** – the blue agent plays against six stationary yellow defenders and the episode ends when a goal is scored【269585915307287†L23-L66】(cred:8).  Observations include ball and robot positions; actions specify velocities, kick power and dribbler state【269585915307287†L27-L57】(cred:8).  Rewards encourage movement, ball potential gradient and goals【269585915307287†L59-L63】(cred:8).  
- **SSLStandard‑v0** – configurable numbers of blue and yellow robots; the episode ends when a goal is scored, the ball goes out, or a robot enters a restricted area【269585915307287†L69-L118】(cred:8).  Observations capture multiple robots’ positions, orientations and velocities【269585915307287†L69-L99】(cred:8).  
- **SSLDribbling‑v0** – a single controlled robot must dribble past four stationary defenders and pass through gates three times【269585915307287†L122-L160】(cred:8).  Observations include the current gate index and positions of robots【269585915307287†L127-L148】(cred:8).  
- **SSLContestedPossession‑v0** – a one‑on‑one scenario in which the blue robot must steal the ball from a dribbling opponent and score【269585915307287†L166-L214】(cred:8).  
- **SSLPassEndurance‑v0** and **SSLPassEnduranceMA‑v0** – tasks requiring one or two robots to perform passes; episodes end when a pass occurs or time expires【269585915307287†L217-L256】(cred:8).  

These environments enable reinforcement‑learning research and training for robot soccer skills.  The rSoccer simulator is documented in a peer‑reviewed paper published in the *RoboCup 2021: Robot World Cup XXIV* proceedings.  The abstract notes that rSoccer provides an open‑source simulator for small‑size robot soccer, supports OpenAI Gym environments and benchmark tasks, and helps teams explore reinforcement‑learning approaches【159841454871252†L51-L64】(cred:8).  This paper lends academic credibility to the simulator.

---

## Additional utilities

- **Global utilities** in `global_utils` provide math functions, network helpers and other common tools.  For example, `math_utils` includes vector operations and angle calculations used throughout motion planning and skills.  
- **Replay system** – the `replay` directory enables saving games to `.pkl` files and replaying them in the simulator, useful for analysis and debugging【708153043711469†L79-L79】(cred:8).  
- **Testing** – the `tests` folder contains `pytest` files to validate modules; developers should run `pixi run tests` to ensure new code passes the existing suite【708153043711469†L17-L24】(cred:9).

---

## Summary

Utama‑Core is a modular robotics software stack built for RoboCup Small Size League.  It provides:

- **Environment and setup scripts** using the pixi manager for reproducible development【708153043711469†L6-L11】(cred:9).  
- **Structured folders** for strategy, skills, motion planning, team controller, entities, simulator, utilities and tests【708153043711469†L69-L79】(cred:9).  
- **High‑level strategy** implemented as behaviour trees, with clear separation between tactics, roles and plays and dynamic role assignment【887908479004220†L11-L27】(cred:9).  
- **A suite of stateless skills** for robot‑level actions, and multiple **motion planners** for safe navigation【150164149890721†L6-L29】(cred:8)【201192073826225†L55-L63】(cred:8).  
- **Team controller** modules that interface with grSim, game controllers, AutoReferee and real robots【496162868891755†L14-L23】(cred:8).  
- **Light‑weight simulation environments** adapted from the rSoccer project for reinforcement‑learning research【327318013910769†L1-L7】(cred:9).  

By following the guidelines and exploring the modules described above, new contributors can quickly understand Utama‑Core’s architecture and contribute effectively to the project.
