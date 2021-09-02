# Unreal Blueprints

"Blueprints" is the name of the visual scripting system built into Unreal Engine. They provide a friendly way of adding functionality to your application or game without needing to dig down into code.

[[images/ui/UnrealBlueprintsExample.png]]

InteractML systems are built within the Blueprint editor via a custom set of nodes for working with training data and machine learning models. You get to create your own ML systems whilst leveraging all the power that the library of built in (and 3rd party) Blueprints brings.

>Learn more about the Unreal [Blueprint Visual Scripting](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Blueprints/) system 👉

# Adding Nodes

The custom nodes provided are under the **InteractML** section of the node graph context menu.

[[images/ui/BlueprintContextMenuMainNodes.png]]

# Main Node Types

These four main nodes provide the majority of the functionality you will need to build machine learning systems in Unreal.

## Collect All The Things

The first node you will need is the Parameter Collection node.  This is used to combine the assorted input values you will be training and matching against.  These are the values the drive your system.  They could be player position, hand positions, head orientation, mouse position, button states, or any else that falls under the loose category of 'an input'.

The output pin is used to house the collected values together as a single 'value'.  The input parameters are converted into a list of floating point values, which can then be passed around as inputs for the training set recording node or model running node.

[[images/ui/Node_CollectAllTheThings.png]]

The following Parameter types are supported by the New Parameter input pins:

* **Integer** - whole numbers (-1, 0, 1, 2, 3, etc.)
* **Float** - real numbers (1.0, 3.1415, -98.76, etc.)
* **Boolean** - logical values (false or true)
* **2D Vector** - two floating point numbers (e.g. a point, size, or direction in two dimensions)
* **3D Vector** - three floating point numbers (e.g. a point, size, or direction in three dimensions)
* **Rotation** - rotation information
* **Colour** - Red, Green, Blue (and alpha) values in floating point form (0.0 to 1.0 for each channel)

>NOTE: Rotation uses quaternion representation which is better for interpolation than Euler angle representation in general, but you may find converting a direction into a unit vector (2D or 3D) produces better results.

Pins can be added as needed via the **Add Pin +** button on the node and removed by right clicking on the input pin and selecting **Remove parameter**.

## Example Recorder

Next you will need to record the examples the machine learning model will learn from.  This is done using the Example Recorder node.

[[images/ui/Node_ExampleRecorder.png]]

This takes a Training Set object to record into, the Parameters and Ouputs that are to be associated together as an example, and several control pins.

### Training Set Input


### Example Inputs


### Control Inputs



## Teach The Machine
[[images/ui/Node_TeachTheMachine.png]]

## Machine Learning Robot
[[images/ui/Node_MachineLearningRobot.png]]
