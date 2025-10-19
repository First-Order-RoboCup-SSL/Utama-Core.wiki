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