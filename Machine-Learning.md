# Overview
 
Machine learning is the application of computers to learning and recognition tasks that are normally considered human activities and referred to as "Supervised Learning". The computer can learn what something looks like from examples and then be able to recognise the same things at a later date. Instead of vision and other human senses however, the computer is given sets of numerical values to learn and recognise, and identifies them via a simple value (or set of values) later. It is up to the implementer how the real-world 'things' are mapped to values and later indicated.

# What Are Models?

A machine learning model is the embodyment of a particular algorithm or process for performing a recognition operation. This usually means a system that can learn to associate a set of inputs with an expected output such that it can later recognise inputs and predict a suitable output in response.

🔨ADD: symbolic diagrams of learn and recognition process

**Training** : Input Values + Expected Outputs + Untrained Model = Trained Model

**Running** : Input Values + Trained Model = Predicted Outputs

# Training Set

A corpus of examples are needed to train a model, this will effectively be a table of input parameters and the desired output values that are to be associated with them.

🔨ADD: Table of Input/Output examples, e.g. room locations -> light switches

These need to be recorded into a training set ready for training, and can be added to later for retraining on more information.  Generally, the more examples, the better the results (but this *may* incur performance cost).

# The Training Process

Once the example set has been prepared the model is trained. This is only required once and can be done outside of the application if a fixed model behaviour is acceptable, or in-application if a more dynamic or user trainable model is desired.

The time to train may be very short, but for some example/model combinations may take longer.

Once trained, the model stores all the information it needs to perform the recognition task it has learned and can run independantely of the training set data.

🔨ADD: Data flow style diagram of training

# Using The Trained Model

A trained model can be loaded and fed input values as either a continuous process or as needed (depending on the type of inputs).  As long as it is running it will produce predictions of what the input values best represent via the output values it has been taught.

🔨ADD: Data flow style diagram of running



----
👈 [[Setup]] | 🏠 [[Home]] | [[Model Types]] 👉 
