## Overview

`ListExtensions` is a collection of extension methods designed to enhance the functionality of lists in C#. These methods enable checking for inclusion relationships between lists.

## Installation

To use `ListExtensions` in your C# project, follow these steps:

1. Copy the `ListExtensions.cs` file into your project's scripts directory.
2. Ensure the `System.Collections.Generic` and `UnityEngine` namespaces are included.

## Usage

### Methods

### Methods

### Methods

| Method                                      | Description                                       |
| --------------------------------------------| ------------------------------------------------- |
| `Contains<T>(this IList<T> target, IList<T> compareTarget)` | Checks if the `compareTarget` list includes all elements present in the `target` list. |
| `ContainsAny<T>(this IList<T> target, IList<T> compareTarget)` | Checks if the `compareTarget` list includes any element present in the `target` list. |



### Parameters

- `target`: The source list to be checked.
- `compareTarget`: The list being compared against the source list.

### Example

```csharp
using System.Collections.Generic;
using UnityEngine;

public class ListExtensionsExample : MonoBehaviour
{
    void Start()
    {
        List<int> listA = new List<int> { 1, 2, 3, 4, 5 };
        List<int> listB = new List<int> { 2, 4 };

        bool containsAll = listA.Contains(listB); // Check if listA contains all elements in listB
        Debug.Log("Contains all: " + containsAll); // Output: Contains all: True

        bool containsAny = listA.ContainsAny(listB); // Check if listA contains any element in listB
        Debug.Log("Contains any: " + containsAny); // Output: Contains any: True
    }
}
```
## Repository
### [ListExtensions.cs](https://github.com/BNS-MarkUlrich/MarksMagicToolbox/blob/develop/Assets/Scripts/Utils/Extensions/ListExtensions.cs)
Explore extensions for working with lists, checking inclusion relationships, and more.