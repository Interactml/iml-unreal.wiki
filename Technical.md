# Overview

A guide to help you understand the design decisions, the structure, and the operation of the InteractML plugin within Unreal and continue its maintenance and modification in the future.

The InteractML plugin is implemented in C++ as a plugin for Unreal Engine. This is split into three modules, handling the run-time operation, the blueprint nodes, and the editor integration.

# Development

## Projects

## Building

## Packaging

# Design

## Overview

[[images/diagrams/Diagram_MachineLearningFlow.png]]

## Storage


## Context

[[images/diagrams/Diagram_StorageAndContext.png]]

## Labels

[[images/diagrams/Diagram_LabelPropagation.png]]

# C++ Classes

## Runtime

## Scripting

## Editor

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
