## Overview

`State` is an abstract Unity C# class designed to handle state transitions within a game. It provides functionalities for state entry, exit, loading scenes, and moving to the next state.

## Installation

To use the `State` class in your Unity project, follow these steps:

1. Copy the `State.cs` file into your Unity project's scripts directory.

## Usage

### Properties

| Property                 | Description                                                          |
| ------------------------ | -------------------------------------------------------------------- |
| `OwningGameStateMachine` | Reference to the owning game state machine behaviour.                 |
| `OnStateEnter`           | Action triggered upon entering the state.                             |
| `OnStateExit`            | Action triggered upon exiting the state.                              |

### Methods

| Method                          | Description                                                             |
| ------------------------------- | ----------------------------------------------------------------------- |
| `InitState()`                   | Initializes the state and subscribes it to the state machine.            |
| `SetNextState<TState>()`        | Sets the next state to transition to based on the provided state type.  |
| `LoadScene(string sceneName)`   | Loads the specified scene if it's not already active.                   |
| `EnterState()`                  | Executes code related to entering the state.                             |
| `ExitState()`                   | Executes code related to leaving the state.                              |
| `MoveToNextState()`             | Triggers the owning state machine to move to the next state.             |

This abstract class serves as a foundation for implementing specific states in a game. It manages state transitions, scene loading, and provides hooks for executing custom code upon entering or exiting states.
