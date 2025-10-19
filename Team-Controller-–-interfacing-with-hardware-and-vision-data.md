[README](https://github.com/First-Order-RoboCup-SSL/Utama-Core/blob/main/utama_core/team_controller/README.md)

The `team_controller` module handles communication with the simulator or real robots:

- To run a full simulation, start `grSim`, the SSL Game Controller and an AutoReferee in separate terminals.  grSim’s default settings must be adjusted to broadcast vision data on port 10006 and the correct division (Div B).  
- The data flow diagram shows that vision and referee modules send UDP multicast packets to the team controller, which processes them and then sends commands to robots.  

Within the codebase:

- **Controllers** manage communication with the simulation, real robots and the game controller. 
- **Data** modules process incoming packets.  Referee data classes parse referee messages and expose methods such as `get_latest_referee_data()` and `get_stage()`.  Vision data receivers read UDP packets and update namedtuples for ball and robot positions.  
- **Utils** handle network communication via UDP sockets.  

---
