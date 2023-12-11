## Overview

`TagManagerExtensions` is a collection of extension methods for managing tags associated with game objects in Unity. It provides functionalities to find, add, and remove tags from objects efficiently.

## Installation

To use `TagManagerExtensions` in your Unity project, follow these steps:

1. Copy the `TagManagerExtensions.cs` file into your Unity project's scripts directory.

## Usage

### Public Methods

| Method                  | Description                                           |
| ----------------------- | ----------------------------------------------------- |
| `FindAllWithTag(string tag)` | Returns a list of all `TagManager` instances associated with the specified tag. |
| `FindAllWithTags(List<string> tags)` | Returns a list of all `TagManager` instances associated with the provided collection of tags. |
| `Add(TagManager tagManager)` | Adds a `TagManager` instance to the internal list of managed tag managers. |
| `Remove(TagManager tagManager)` | Removes a specified `TagManager` instance from the internal list of managed tag managers. |
| `AddTag(GameObject gameObject, string tag)` | Adds a tag to the specified `GameObject`. If the `TagManager` component doesn't exist, it is added automatically. |
| `RemoveTag(GameObject gameObject, string tag)` | Removes a tag from the specified `GameObject` if it exists. |
| `RemoveTag(GameObject gameObject, int index)` | Removes a tag at the specified index from the `GameObject` if the `TagManager` component exists. |
| `HasTag(GameObject gameObject, string tag)` | Checks if the specified `GameObject` has the provided tag. |
| `HasTag(GameObject gameObject, List<string> tagList)` | Checks if the specified `GameObject` has any of the tags from the provided list. |
| `HasTags(GameObject gameObject, List<string> tagList)` | Checks if the specified `GameObject` has all the tags from the provided list. |

### Private Methods

| Method                  | Description                                           |
| ----------------------- | ----------------------------------------------------- |
| `HasTagManager(GameObject gameObject)` | Checks if the specified `GameObject` has a `TagManager` component attached to it. |
| `AddTagManager(GameObject gameObject)` | Adds a `TagManager` component to the specified `GameObject` if it doesn't exist. |

## Usage Example

```csharp
using UnityEngine;
using System.Collections.Generic;

public class TagManagerExample : MonoBehaviour
{
    void Start()
    {
        // Creating GameObjects
        GameObject player = new GameObject("Player");
        GameObject enemy = new GameObject("Enemy");
        GameObject obstacle = new GameObject("Obstacle");

        // Adding TagManager component and tags
        player.AddTag("PlayerTag");
        enemy.AddTag("EnemyTag");
        obstacle.AddTag("ObstacleTag");

        // Finding objects with specific tags
        List<string> tagsToFind = new List<string> { "EnemyTag", "ObstacleTag" };
        List<TagManager> taggedObjects = TagManagerExtentions.FindAllWithTags(tagsToFind);

        // Outputting found objects
        foreach (var obj in taggedObjects)
        {
            Debug.Log("Object with tags: " + string.Join(", ", obj.Tags));
        }

        // Removing tags from objects
        obstacle.RemoveTag("ObstacleTag");

        // Checking if an object has a specific tag
        bool isPlayer = player.HasTag("PlayerTag");
        Debug.Log("Is player: " + isPlayer);
    }
}
```
## Repository
### [TagMangerExtensions.cs](https://github.com/BNS-MarkUlrich/MarksMagicToolbox/blob/develop/Assets/Scripts/Utils/Extensions/TagManagerExtentions.cs) - [TagManager.cs](https://github.com/BNS-MarkUlrich/MarksMagicToolbox/blob/develop/Assets/Scripts/TagManager/TagManager.cs)
Explore utilities for managing tags associated with game objects.