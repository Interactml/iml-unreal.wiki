# What are Labels?

A Label is the *type* of an **Expected Output** (associated with Parameters by the Example Recorder node when recording examples) or an **Output** (produced by the Machine Learning Robot node when running a model).  These are the values associated with each set of parameter values and used by the model to indicate the set of parameters it recognises.

>See [[Machine Learning]] for more on the function of Outputs 👉

# Label Forms

A Label can take one of two forms:

1. A simple numeric value (floating point number).
2. A composite structured value (multiple values of a variety of types).

The **Example Recorder** and **Machine Learning Robot** nodes have properties to configure which of these forms are used for their input/output pins.

>See [[Blueprint Nodes]] and [[Recording Examples#expected output]] or [[Running Models#output type]] for more on node configuration. 👉

# Composite Labels

Composite label types are defined by creating and setting up a Label asset and selecting that in the node properties.

<table><tr>
<td align="center"><img src="/Interactml/iml-ue4/wiki/images/icons/InteractMLLabel_128.png" alt="Label Asset Icon"/><br><strong>Label</strong><br><em>Definition of a composite Label,<br>the type of an Expected Output or Output</em></td>
</tr></table>

>See [[Asset Types]] for more information on asset types 👉

## Defining Label Types

Double-click on a Label Type asset to open the custom editing window.

>💡 This is actually based on the built-in [Blueprint Structure asset type](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Blueprints/UserGuide/Variables/Structs/) and uses the same editing UI.

Here is an example showing three variables:

1. Number - *An integer value*
2. Coordinate - *A 2D Vector (floating point) value*
3. Text - *A text value*

[[images/ui/Interface_LabelTypePanel.png]]

New label variables can be added/removed/edited here using the standard [Unreal Blueprint Structure editing panel](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Blueprints/UserGuide/Variables/Structs/#usingcustomstructs).

>⚠️ It is important to mention that editing a Label Type will invalidate any recorded examples or trained models that are using this as an Expected Output or Ouput value.  This will also invalidate Blueprint graphs using it and you will need to update/refresh/rebuild the graph around those nodes and their structure use.

## Supported Types

Label definitions are based on Unreal structure definitions, but, InteractML labels can only support variables with the following data types:

* **Integer** - *All integer type (signed, unsigned, int, short, char, long)*
* **Real** - *All floating point types (float, double)*
* **Structures** - *Any structured types that contain compatible variable types, including more structures. (This means types like Colour and 2D Vectors are supported.)*
* **Text** - *Both the Unreal Text and String types are supported*
* **Bool** - *Mapped to 0 for false and 1 for true*

## Working with Composite Labels

Labels (like Structure types) in Blueprints are represented as a single pin/wire type but they can be expanded out to their component elements in a variety of ways.

### Making Label Values

When recording examples you will need to construct label values to feed into the Example Recorder node so they can be associated with the input parameters. This can either be done using the provided Make node:

1. Drag away the input pin
1. Select the provided Make*** entry in the popup
1. Connect to the inputs of the new Make node

[[images/ui/Example_MakeLabelStruct.png]]

Alternately you can split the input pin directly on the Example Recorder Node:

1. Right click on the Expected Output pin
1. Select the "Split Struct Pin" option
1. Connect directly to the individual structure pins on the node

[[images/ui/Example_SplitLabelStruct.png]]

### Using Label Values

When you are running a model and need to use the composite label Output pin you can access the individual elements in a similar way.
Either use the provided Break node:

1. Drag away the output pin
1. Select the provided Break*** entry in the popup
1. Connect to the outputs of the new Break node

[[images/ui/Example_BreakLabelStruct.png]]

Alternately you can split the input pin directly on the Machine Learning Robot Node:

1. Right click on the Output pin
1. Select the "Split Struct Pin" option
1. Connect directly to the individual structure pins on the node

[[images/ui/Example_SplitLabelStruct2.png]]

