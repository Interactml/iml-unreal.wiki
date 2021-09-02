
# What are parameters?

Parameters are the inputs that a machine learning model operates, learning to associate different sets of these values with each output that is desired to be recognised.  Parameters are just a list of numbers, but form information stream that the machine learning algorithms are trained to recognise patterns in.

>See [[Machine Learning]] for more on this 👉

# Where do parameters come from?

Parameters can come from a variety of sources, including; player position and orientation, controller values, key presses, mouse positions, orientation and velocity information, external serial ports, processed audio and video, and many other input devices.

## Pre-processing

Parameters can be pre-processed before passing into the ML systems to be better presentable for training and recognition purposes. Examples of this might be:

* Normalisation - Although most of the algorithms are scale and range agnostic you may need to remap different sources into a comparable range.
* Re-framing - Removal of absolute values is useful to give better objectivity to the recognition (e.g. VR controller position should be relative to the head and not in world space).
* Projection - Some values that have wrapping issues (such as angles, particularly direction) don't work well due to discontinuities and are better projected into another form (e.g. cartesian direction vector) and then projected back after the ML system.
* Filtering - Some sources are too noisy for direct training and better filtered to remove high frequency components (e.g. head or joystick position).
* Reduction - Some sources are too high bandwidth and should be reduced by some method to distil fundamental properties out to match against (e.g. representing an audio waveform as its frequency spectrum).

# Parameter Data Types

Input parameters are handled internally as an array of numerical values (floats), but for convenience this is hidden and parameters can be provided as a wider variety of data types. The following types are supported:



# Collect All The Things!

# Collection Functions
