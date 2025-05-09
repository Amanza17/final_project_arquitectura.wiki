# 🧭 Navigation

## Structure
Navigation server and client.

## Map used

![map_lab](https://github.com/user-attachments/assets/06ebc89a-92d4-4859-8c9e-66de2553eb92)

## Detailed Cycle Description

### DeCamino

- The robot starts in the **DeCamino** state after receiving the first goal.
- During this state, the robot waits for the inactivity timer to be triggered, which indicates that it has reached its destination.
- Once inactivity is detected (when the robot stops), the robot transitions to the **Esperando** state.

### Esperando (First Time)

- The robot has reached its destination, and it waits for 5 seconds.
- During this time, an audio is played indicating that the robot has reached its destination.
- After the 5 seconds of waiting, the robot transitions to the **DeVuelta** state.

### DeVuelta

- The robot is now heading back to base.
- In this state, the robot waits for the goal to be completed, and once the action is considered finished (after a predetermined time of 10 seconds, as indicated in the code), the robot transitions back to the **Esperando** state.

### Esperando (Second Time)

- After the robot returns to base, it enters the **Esperando** state again.
- It waits for another 5 seconds, simulating the process of waiting at the base.
- After this 5-second wait, the robot transitions back to the **DeVuelta** state.

### DeVuelta (Second Time)

- In this final state, the robot marks the action as completed by printing "Action completed successfully."
- The robot then waits for a new goal to restart the cycle.
