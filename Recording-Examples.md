# What are Examples?

Examples serve as the teaching material a model uses to learn to associate inputs with outputs. A Training Set is built up by recording a number of examples, each associating one or more sets of input parameters with an expected output value (or values).

## Training Set Node

To record examples into a training set asset you use the Example Recorder node with the target Training Set asset plugged into it (or selected in the pin drop-down UI).

🔨TODO: screenshot of example recorder node with training set wired up

>See [[Asset Types]] for how to set up Training Set assets 👉

## Parameters

The input parameters are provided in the form of a structure type (called "InteractMLParameters") and can be built using the "Collect All The Things!" Blueprint node from a variety of input data types (int, float, bool, vector, etc.).

🔨TODO: screenshot of parameters feeding into recording node

>See [[Collecting Parameters]] to learn about sourcing parameter values 👉

## Expected Output

When recording an example parameter set you need to also specify the expected output of the model. This can be either a simple number or a more richly defined structured value. The type of a parameter structure is referred to as a 'label'.

>See [[Labels]] for more on defining Labels and how to build a Label Table 👉

### Simple Number

If you only have the simple numeric output then selecting which to record for is fairly easy and can be as simple as a constant you keep setting, or a counter you can tick up and down with a button press.

🔨TODO: screenshot of simple index up/down control

### Composite Type

Composite types are a bit more fiddly to arrange as having several values to manually adjust for each recording is probably a pain to do and fraught with chance for mistakes.  However, you can use Label Tables to define preset output values that can be hooked up by indexing the table, then you are only adjusting the table index (e.g. with a couple of buttons) for each recording.

🔨TODO: screenshot of label table lookup

# Triggering Record

# Deleting Examples

# Results

## Outputs

## Data

>Data
