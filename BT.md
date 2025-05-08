# 🌲 Behavior Tree – MainTree

This page describes the structure and logic of the behavior tree used in the project (main pc with the camera).

## XML Structure
```xml
<?xml version="1.0"?>
<root main_tree_to_execute="MainTree">
    <!-- ////////// -->
    <BehaviorTree ID="MainTree">
        <SequenceStar>
            <Condition ID="WaitForRobotNode"/>
            <Sequence name="root_sequence">
                <Condition ID="check_person"/>
                <Action ID="Speak" params="" speech_text="Por favor, marque en el teclado el lugar al que desea ir."/>
                <Action ID="AskForDestinationNode" destination_name="{dest}"/>
                <Action ID="Speak" params="{dest}" speech_text="¡Allá vamos! Sigue al robot, te acompañará hasta la clase de []."/>
            </Sequence>
        </SequenceStar>
    </BehaviorTree>
    <!-- ////////// -->
    <TreeNodesModel>
        <Action ID="AskForDestinationNode">
            <output_port name="destination_name"/>
        </Action>
        <Action ID="Speak">
            <input_port name="params"/>
            <input_port name="speech_text"/>
        </Action>
        <Condition ID="WaitForRobotNode"/>
        <Condition ID="check_person"/>
    </TreeNodesModel>
    <!-- ////////// -->
</root>
```

## Behavior Logic

At first, we used a sequence star that runs the children in order and if one of them fails, the next tick retries the failed one. For example, if we have detected a person but the dialog fails, the dialog will be repetead until it returns SUCCESS.

1. Condition: WaitForRobotNode
Waits until the robot is availabe (in base), if it does not, the bt ends with FAILURE here.

2. Condition: check_person
Checks if a person is detected (less than 1 meter to the camera).

3. Action: AskForDestinationNode
Starts a dialog with the person to specify the destination and send it to the other robot.

## Groot diagram:

![Untitled](https://github.com/user-attachments/assets/c38517c0-102a-43a9-8fc9-a04175302c7f)

## Summary

This tree waits for the robot (to be available), checks for a person near 1 meter, and then asks for a destination and send it to the Robot and it waits till the robot arrives back to base