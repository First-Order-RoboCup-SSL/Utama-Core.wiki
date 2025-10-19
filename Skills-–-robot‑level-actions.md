The `skills` package contains stateless functions that map a game state and motion controller to a robot command.  Each skill operates on a single robot and uses global information from the `Game`.  Examples include:

- **`go_to_ball(game, motion_controller, robot_id, dribble_when_near=True)`** – moves a robot towards the ball using a motion controller.  It computes the target orientation from the robot to the ball and calls a lower‑level `move()` function.  If the robot is within a specified threshold distance, dribbling is activated.

- **`score_goal(game, motion_controller, shooter_id)`** – attempts to score by computing the best shooting angle using ray casting.  The function calculates shadows cast by defenders on the goal line, finds open gaps, assesses shot quality, and either kicks the ball or rotates to face the optimal direction.  If the robot doesn’t have the ball, it calls `go_to_ball` to acquire possession.

- **Other skills** (not exhaustively listed) handle passing, receiving, dribbling, clearing, turning on the spot and stopping.  These skills wrap motion planning and control primitives and can be used in behaviour trees.