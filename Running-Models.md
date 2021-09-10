# Running a Model

This is where you actually put the trained models to good use. By running them you can recognise patterns in input parameters and be notified in the form of pre-defined output values.

>🧠 Trained Model + 🕹️ Live Parameters --> 🎚️ Outputs

## The Run Node

To run a Model you use the Machine Learning Robot blueprint node with the required model plugged into it (or directly selected in the node input drop-down UI).

<table><tr><td align="center">[[images/ui/Example_ModelVariableRun.png]]<br>Hooking up a Model asset variable</td><td align="center">[[images/ui/Example_ModelConstantRun.png]]<br>Setting a specific Model asset</td></tr></table>

>See [[Asset Types]] for information on Model assets 👉

>See [[Model Types]] to find out about the models available 👉

## Parameters

Just like when [[Recording Examples]], input parameters are provided in the form of a structure type (called "InteractMLParameters") and can be built using the "Collect All The Things!" Blueprint node from a variety of input data types (int, float, bool, vector, etc.).

[[images/ui/Example_RunningParameterInputs.png]]

>See [[Collecting Parameters]] to learn about sourcing parameter values 👉

