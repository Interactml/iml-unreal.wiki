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

Here is an example showing three fields:

1. Number - *An integer value*
2. Coordinate - *A 2D Vector (floating point) value*
3. Text - *A text value*

[[images/ui/Interface_LabelTypePanel.png]]

New label fields can be added/removed/edited here using the standard [Unreal Blueprint Structure editing panel](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/Blueprints/UserGuide/Variables/Structs/#usingcustomstructs).

>⚠️ It is important to mention that editing a Label Type will invalidate any recorded examples or trained models that are using this as an Expected Output or Ouput value.  This will also invalidate Blueprint graphs using it and you will need to update/refresh/rebuild the graph around those nodes and their structure use.

## Working with Composite Labels

[[images/ui/Example_MakeLabelStruct.png]]

[[images/ui/Example_BreakLabelStruct.png]]

[[images/ui/Example_SplitLabelStruct.png]]

[[images/ui/Example_SplitLabelStruct2.png]]

