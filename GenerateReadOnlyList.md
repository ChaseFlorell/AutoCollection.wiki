# Using the `GenerateReadOnlyList` Attribute in AutoCollection

This document explains how to use the `GenerateReadOnlyList` attribute in AutoCollection to create immutable collection wrappers for your types.

## Overview

The `GenerateReadOnlyList` attribute is the core feature of AutoCollection, allowing you to automatically generate immutable collection implementations that implement the `IReadOnlyList<T>` interface. This gives you type-safe access to collection elements without allowing modifications after creation.

## Basic Usage

The simplest way to use the `GenerateReadOnlyList` attribute is to apply it to a partial class:

```csharp
using AutoCollection;

// Create a read-only collection of strings
[GenerateReadOnlyList(typeof(string))]
public partial class StringCollection { }

// Usage:
var collection = new StringCollection(["one", "two", "three"]);
Console.WriteLine(collection.Count);    // 3
Console.WriteLine(collection[0]);       // "one"

// Accessing elements
foreach (var item in collection)
{
    Console.WriteLine(item);
}
```


## Constructor Options

### Default Constructor

When you don't provide a constructor, AutoCollection generates one that accepts an `IEnumerable<T>`:

```csharp
using AutoCollection;

[GenerateReadOnlyList(typeof(int))]
public partial class NumberCollection { }

// The generated class has this constructor:
// public NumberCollection(IEnumerable<int> items)
// {
//     _items = items?.ToArray() ?? throw new ArgumentNullException(nameof(items));
// }

var numbers = new NumberCollection([1, 2, 3]);
```


### Empty Collections

You can also instantiate the collection without any initial items:

```csharp
var emptyCollection = new NumberCollection([]);
// or
var emptyCollection = new NumberCollection(Array.Empty<int>());
```


## Custom Implementation with Named Backing Field

For more control, you can specify a custom backing field name and provide your own constructor:

```csharp
using AutoCollection;
using System.Collections.Generic;
using System.Linq;

[GenerateReadOnlyList(typeof(string), nameof(_data))]
public partial class CustomStringCollection
{
    // Custom constructor
    public CustomStringCollection(IEnumerable<string> strings)
    {
        _data = strings?.ToArray() ?? throw new ArgumentNullException(nameof(strings));
    }

    // Define your backing field
    private readonly string[] _data;
}

// Usage:
var collection = new CustomStringCollection(["one", "two", "three"]);
Console.WriteLine(collection[1]); // "two"
```


## Working with Complex Types

The `GenerateReadOnlyList` attribute works with any type, including your own custom classes:

```csharp
using AutoCollection;

public class Person
{
    public string FirstName { get; set; } = "John";
    public string LastName { get; set; } = "Doe";
    public string FullName => $"{FirstName} {LastName}";
}

[GenerateReadOnlyList(typeof(Person))]
public partial class PeopleCollection { }

// Usage:
var people = new PeopleCollection([
    new Person { FirstName = "Jane", LastName = "Smith" },
    new Person { FirstName = "Bob", LastName = "Johnson" }
]);

Console.WriteLine(people.Count);              // 2
Console.WriteLine(people[0].FullName);        // "Jane Smith"
```


## Immutability Benefits

Using `GenerateReadOnlyList` provides several advantages:

1. **Predictable Behavior**: Once created, collections cannot be modified, preventing unexpected changes
2. **Thread Safety**: Read-only collections are safer in multi-threaded scenarios
3. **API Design**: Clearly communicates intent that the collection should not be modified
4. **Performance**: Optimized for read-only access patterns

## Generated Code

For a class using the `GenerateReadOnlyList` attribute:

```csharp
[GenerateReadOnlyList(typeof(string))]
public partial class StringCollection { }
```


AutoCollection generates code similar to:

```csharp
public partial class StringCollection : IReadOnlyList<string>
{
    public StringCollection(IEnumerable<string> items)
    {
        _items = items?.ToArray() ?? throw new ArgumentNullException(nameof(items));
    }

    private readonly string[] _items;

    public string this[int index] => _items[index];
    public int Count => _items.Length;

    public IEnumerator<string> GetEnumerator() => ((IEnumerable<string>)_items).GetEnumerator();
    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator() => _items.GetEnumerator();
}
```


## Available Collection Methods

When using `GenerateReadOnlyList`, your class gets all the standard `IReadOnlyList<T>` functionality:

- **Properties**: `Count` to get the number of elements
- **Item Access**: Indexer (`this[int]`) for direct element access
- **Enumeration**: Full support for `foreach` loops and LINQ operations
- **Interface Inheritance**: `IReadOnlyList<T>` extends `IReadOnlyCollection<T>` and `IEnumerable<T>`

## Differences from `GenerateList`

| Feature | `GenerateReadOnlyList` | `GenerateList` |
|---------|------------------------|---------------|
| Interface | `IReadOnlyList<T>` | `IList<T>` |
| Mutability | Immutable (read-only) | Mutable (can add/remove) |
| Backing Field | `T[]` or `IReadOnlyList<T>` | `List<T>` |
| Item Access | Read-only | Read/Write |

## Advanced Usage

### Adding Extra Functionality

You can extend your generated collection with additional methods:

```csharp
[GenerateReadOnlyList(typeof(double))]
public partial class MeasurementCollection
{
    // Add custom methods to your collection
    public double Average() => _items.Average();

    public double Max() => _items.Max();

    public double Min() => _items.Min();
}
```


### Type Constraints

The collection type can be any valid C# type, including generics:

```csharp
[GenerateReadOnlyList(typeof(KeyValuePair<string, int>))]
public partial class DictionaryEntryCollection { }
```


## Best Practices

1. **Use for Immutable Collections**: Choose `GenerateReadOnlyList` when you want to prevent modifications after creation

2. **Consider Performance**: For very large collections that rarely change, read-only collections can be more memory-efficient

3. **API Design**: Use `GenerateReadOnlyList` when returning collections from public methods to prevent callers from modifying internal state

4. **Naming Conventions**: Consider naming your collections with meaningful names like `UserCollection` rather than generic names like `UserList`

## Conclusion

The `GenerateReadOnlyList` attribute provides a powerful way to create immutable, type-safe collections without writing boilerplate code. It's perfect for scenarios where you need read-only access to collections while maintaining strong typing and clean code.