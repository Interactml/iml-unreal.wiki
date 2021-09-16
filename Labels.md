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

Composite label types are defined by creating and setting up a [[Label Type]] asset and selecting that in the node properties.

