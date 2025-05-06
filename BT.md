# 🌲 Behavior Tree – MainTree

This page describes the structure and logic of the behavior tree used in the project (main pc with the camera).

## XML Structure

<root main_tree_to_execute="MainTree">
    <BehaviorTree ID="MainTree">
        <SequenceStar>
            <Condition ID="WaitForRobotNode"/>
            <Sequence name="root_sequence">
                <Condition ID="check_person"/>
                <Action ID="AskForDestinationNode"/>
            </Sequence>
        </SequenceStar>
    </BehaviorTree>

    <TreeNodesModel>
        <Action ID="AskForDestinationNode"/>
        <Condition ID="WaitForRobotNode"/>
        <Condition ID="check_person"/>
    </TreeNodesModel>
</root>

## Behavior Logic

At first, we used a sequence star that runs the children in order and if one of them fails, the next tick retries the failed one. For example, if we have detected a person but the dialog fails, the dialog will be repetead until it returns SUCCESS.

1. Condition: WaitForRobotNode
Waits until the robot is availabe (in base), if it does not, the bt ends with FAILURE here.

2. Condition: check_person
Checks if a person is detected (less than 1 meter to the camera).

3. Action: AskForDestinationNode
Starts a dialog with the person to specify the destination and send it to the other robot.

## Groot diagram:


## Summary

This tree waits for the robot (to be availabe), checks for a person near 1 meter, and then asks for a destination and send it to the Robot.