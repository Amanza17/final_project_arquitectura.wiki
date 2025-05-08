# 🧭 Navigation

## Structure
Navigation server and client.

## Map used

![map_lab](https://github.com/user-attachments/assets/06ebc89a-92d4-4859-8c9e-66de2553eb92)

## Finite State Machine
Currently, the node has three different states: Esperando, De Camino y De Vuelta.
- Esperando: it will enter in this state when the Robot is waiting for the other computer to publish a destination and when it has arrived to its destination. It will wait a few seconds and then it will return to the base position.
- De camino: it will enter when the robot server accept the goal, and it starts to navigate to the destination.
- De vuelta: After achieve the goal, the Robot wait a few seconds and then it will enter in this state, coming back to the base.