## Repository
### File Link: [WaveSystem.cs](https://github.com/BNS-MarkUlrich/MarksMagicToolbox/blob/develop/Assets/Scripts/WaveSystem/WaveSystem.cs)
Discover a script facilitating wave-based creature spawning and progression within Unity games.

## Overview

`WaveSystem` is a Unity C# script designed to manage wave-based spawning of creatures within a game. It facilitates wave configuration, spawning intervals, and tracks the status of creatures during gameplay.

## Installation

To use the `WaveSystem` script in your Unity project, follow these steps:

1. Copy the `WaveSystem.cs` file into your Unity project's scripts directory.

## Usage

### Properties

| Property               | Description                                                       |
| ---------------------- | ----------------------------------------------------------------- |
| `GetWave`              | Retrieves the current wave number.                                 |
| `onStartWave`          | Unity Event triggered at the start of a wave.                      |
| `onWaveEnd`            | Unity Event triggered at the end of a wave.                        |
| `waveConfigurations`   | List of configured waves containing creatures and spawn settings. |

### Methods

| Method                  | Description                                                           |
| ----------------------- | --------------------------------------------------------------------- |
| `StartWave(int wave)`   | Initiates spawning for the specified wave number.                     |
| `CheckCreatures()`      | Checks the status of spawned creatures during a wave.                 |
| `WaveReset()`           | Resets wave-related variables and prepares for the next wave.         |

### Events

| Event Name      | Description                                              |
| --------------- | -------------------------------------------------------- |
| `onStartWave`   | Triggered at the start of a wave.                         |
| `onWaveEnd`     | Triggered at the end of a wave.                           |

This script manages wave-based creature spawning and wave progression within a game. It provides functionality to start, monitor, and reset waves based on predefined configurations, allowing for flexible wave management during gameplay.

## Usage Example:
```csharp
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public WaveSystem waveSystem;

    private void Start()
    {
        // Accessing the WaveSystem component
        waveSystem = GetComponent<WaveSystem>();
        if (waveSystem != null)
        {
            // Starting the first wave
            waveSystem.StartWave(0);

            // Subscribing to wave events
            waveSystem.onStartWave.AddListener(OnStartWave);
            waveSystem.onWaveEnd.AddListener(OnWaveEnd);
        }
        else
        {
            Debug.LogError("WaveSystem component not found!");
        }
    }

    private void OnStartWave()
    {
        Debug.Log("Wave started! Wave Number: " + waveSystem.GetWave);
    }

    private void OnWaveEnd()
    {
        Debug.Log("Wave ended! Wave Number: " + waveSystem.GetWave);

        // Check for game completion or start the next wave
        if (waveSystem.GetWave >= waveSystem.waveConfigurations.Count - 1)
        {
            Debug.Log("Game Completed!");
        }
        else
        {
            // Start the next wave
            waveSystem.StartWave(waveSystem.GetWave + 1);
        }
    }
}
```
