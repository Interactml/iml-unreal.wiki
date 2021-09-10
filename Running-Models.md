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

It is these parameters that are compared with the trained state of the model when it is running.

>See [[Collecting Parameters]] to learn about sourcing parameter values 👉

# User Interaction

Running a model can be user triggered but would normally run based on some scripted logic:

1. **Continuous** - providing constant output values that change as the input parameters change (e.g. monitoring player position)
2. **Triggered** - only run when some application state requires a new output (e.g. a photo was taken)
3. **Burst** - run on an accumulated set of input parameters in one go (e.g. a handwritten gesture was completed)

## Continuous Run

The simplest form of this is just to set the [[images/ui/Pin_Bool.png]]**Run** input of the node true permanently. This means it will always run and be continuously evaluating the input parameters to produce output values.  This applies to Classification and Regression models types only.

🔨TODO: continuous running

## Triggered Run

A more advanced form of running is to only run in response to an event, the simplest example of which would be the user pressing a button or key.

🔨TODO: key triggered run

You might also run the model when some in-world criteria is met such as the user moving into a trigger zone or perhaps on a timer.

## Burst Run

For the Dynamic Timewarp model, a series of input parameters is needed. A series is recorded whilst the **Run** input is true and the accumulated values are fed into the model to produce an output only when the **Run** input returns to false. This is matched against the trained series of parameters to find one that resembles the way the parameters changed over time. Once the recognition phase of the run has completed, a new output is present at the Output pin.


