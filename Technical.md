# Overview

A guide to help you understand the design, the structure, and the operation of the InteractML plugin within Unreal and continue its maintenance and modification in the future.

The InteractML plugin is implemented in C++ as a plugin for Unreal Engine. This is split into three modules, handling the run-time operation, the blueprint nodes, and the editor integration.

# Development

## Projects

## Building

## Packaging

# Design

## Overview

[[images/diagrams/Diagram_MachineLearningFlow.png]]

## Storage

Model and Training Set objects are backed by JSON data files, these are managed and stored in the same way so it made sense to have a common base for these asset types. This is the `InteractMLStorage` class. It handles the following:

* External storage file path
* Synchronisation upon datafile or asset changes
* Loading & Saving of JSON data
* 

## Context

[[images/diagrams/Diagram_StorageAndContext.png]]

## Labels

[[images/diagrams/Diagram_LabelPropagation.png]]

# Code

The following are brief descriptions of build and header files in the project, they all have equivalent `.cpp` files for their implementations.

## Runtime

The main operational part of the plugin is the Runtime Module. This is the heart of InteractML and handles integration into the engine, interoperating with the RapidLib library and providing all of the main ML plugin functions and asset types.

* `InteractML\InteractML.Build.cs` - how Unreal should go about building this module
* `InteractML\Public\InteractML.h` - the main module entry point, init/setup
* `InteractML\Public\InteractMLBlueprintLibrary.h` - interfacing functions for blueprint use
* `InteractML\Public\InteractMLContext.h` - manages per-node state e.g. ModelState.
* `InteractML\Public\InteractMLHelpers.h` - utility (action trigger handling)
* `InteractML\Public\InteractMLLabel.h` - composite label type (similar to enums)
* `InteractML\Public\InteractMLLabelCache.h` - mapping of specific label instance to an index
* `InteractML\Public\InteractMLLabelTable.h` - collections of label instances (like Data Tables)
* `InteractML\Public\InteractMLModel.h` - common code for asset of each ML model type
* `InteractML\Public\InteractMLModelState.h` - per-node state for parameter collection, recording to training sets, and running models.
* `InteractML\Public\InteractMLParameters.h` - collection of values to train/recognise against.
* `InteractML\Public\InteractMLStorage.h` - base for models and training set, handles file IO
* `InteractML\Public\InteractMLTask.h` - common handler for processing tasks, enables async
* `InteractML\Public\InteractMLTrainingSet.h` - asset type to store recorded examples
* `InteractML\Public\Models\InteractMLClassificationModel.h` - model specialisation
* `InteractML\Public\Models\InteractMLDynamicTimeWarpModel.h` - model specialisation
* `InteractML\Public\Models\InteractMLRegressionModel.h` - model specialisation

## Scripting

The scripting module lives in-between the Runtime and Editor modules. It is not needed at run-time, but is needed during the build process (compilation of blueprints). This happens both in-editor and during a build of the standalone game (which can be done outside the editor).

Most of the functionality here are Node classes that are responsible for assembling the custom Blueprint nodes into ‘wired up’ functional blocks, and managing how the nodes appear when in the editor.

* `InteractMLScripting\InteractMLScripting.Build.cs` - how Unreal should build this module
* `InteractMLScripting\Public\InteractMLScripting.h` - the main module entry point, init/setup
* `InteractMLScripting\Private\InteractMLConstants.h` - some shared constant config
* `InteractMLScripting\Public\InteractMLNode.h` - some common functionality shared between the different InteractML node types (e.g. appearance)
* `InteractMLScripting\Public\InteractMLExternalModelNode.h` - a custom node type
* `InteractMLScripting\Public\InteractMLExternalTrainingSetNode.h` - a custom node type
* `InteractMLScripting\Public\InteractMLParameterNode.h` - a custom node type
* `InteractMLScripting\Public\InteractMLRecordingNode.h` - a custom node type
* `InteractMLScripting\Public\InteractMLRunningNode.h` - a custom node type
* `InteractMLScripting\Public\InteractMLTrainingNode.h` - a custom node type

## Editor

Editing functionality and display is handled in a separate module and not used during standalone plugin operation. This provides object factories, menu hooks, UI customisations, custom editing UI, and central editing support.

* `InteractMLEditor\InteractMLEditor.Build.cs` - how Unreal should build this module
* `InteractMLEditor\Public\InteractMLEditor.h` - the main module entry point, init/setup
* `InteractMLEditor\Private\InteractMLLabelActions.h` - asset appearance and behaviour
* `InteractMLEditor\Private\InteractMLLabelTableActions.h` - asset appearance and behaviour
* `InteractMLEditor\Private\InteractMLModelActions.h` - asset appearance and behaviour
* `InteractMLEditor\Private\InteractMLTrainingSetActions.h` - asset appearance and behaviour
* `InteractMLEditor\Private\InteractMLTrainingSetEditor.h` - this has a custom asset editor panel
* `InteractMLEditor\Public\InteractMLLabelFactory.h` - creation of this asset type
* `InteractMLEditor\Public\InteractMLLabelTableFactory.h` - creation of this asset type
* `InteractMLEditor\Public\InteractMLModelFactory.h` - creation of this asset type
* `InteractMLEditor\Public\InteractMLTrainingSetFactory.h` - creation of this asset type

# Blueprint Nodes

## Parameter Node

[[images/diagrams/Diagram_ParameterCollectionNode.png]]

## Recording Node

[[images/diagrams/Diagram_RecordTrainingSetNode.png]]

## Training Node

[[images/diagrams/Diagram_TrainModelNode.png]]

## Running Node

[[images/diagrams/Diagram_RunModelNode.png]]

## External Training Set

[[images/diagrams/Diagram_ExternalTrainingSetNode.png]]

## External Model

[[images/diagrams/Diagram_ExternalModelNode.png]]
