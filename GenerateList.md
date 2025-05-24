# Using the `GenerateList` Attribute in AutoCollection

This document explains how to use the `GenerateList` attribute in AutoCollection to create mutable collection wrappers for your types.

## Overview

While the `GenerateReadOnlyList` attribute creates immutable collections, the `GenerateList` attribute generates fully-featured mutable collections that implement the `IList<T>` interface. This gives you all the functionality of a standard list, including adding, removing, and modifying elements.

## Basic Usage

The simplest way to use the `GenerateList` attribute is to apply it to a partial class:

```csharp
using AutoCollection;

// Create a mutable list of strings
[GenerateList(typeof(string))]
public partial class StringList { }

// Usage:
var list = new StringList(["one", "two"]);
list.Add("three");
list.Remove("one");
list[0] = "TWO";
Console.WriteLine(list.Count);       // 2
Console.WriteLine(list[0]);          // "TWO"
Console.WriteLine(list[1]);          // "three"
```


## Constructor Options

### Default Constructor

When you don't provide a constructor, AutoCollection generates one that accepts an `IEnumerable<T>`:

```csharp
using AutoCollection;

[GenerateList(typeof(int))]
public partial class NumberList { }

// The generated class has this constructor:
// public NumberList(IEnumerable<int> items)
// {
//     _items = items?.ToList() ?? throw new ArgumentNullException(nameof(items));
// }

var numbers = new NumberList([1, 2, 3]);
```


### Empty Constructor

You can also instantiate the list without any initial items:

```csharp
var emptyList = new NumberList([]);
// or
var emptyList = new NumberList(Array.Empty<int>());
```


## Custom Implementation with Named Backing Field

For more control, you can specify a custom backing field name and provide your own constructor:

```csharp
using AutoCollection;
using System.Collections.Generic;

[GenerateList(typeof(string), nameof(_data))]
public partial class CustomStringList
{
    // Custom constructor
    public CustomStringList(params string[] strings)
    {
        _data = new List<string>(strings);
    }

    // Define your backing field - must be List<T> (not IList<T>)
    private readonly List<string> _data;
}

// Usage:
var list = new CustomStringList("one", "two", "three");
list.Add("four");
```


## Working with Complex Types

The `GenerateList` attribute works with any type, including your own custom classes:

```csharp
using AutoCollection;

public class Product
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

[GenerateList(typeof(Product))]
public partial class ProductCatalog { }

// Usage:
var catalog = new ProductCatalog([]);
catalog.Add(new Product { Name = "Laptop", Price = 999.99m });
catalog.Add(new Product { Name = "Phone", Price = 599.99m });

// You can modify items
catalog[0].Price = 899.99m;

// Find and remove items
var phoneIndex = catalog.FindIndex(p => p.Name == "Phone");
if (phoneIndex >= 0)
    catalog.RemoveAt(phoneIndex);
```


## Generated Code

For a class using the `GenerateList` attribute:

```csharp
[GenerateList(typeof(string))]
public partial class StringList { }
```


AutoCollection generates code similar to:

```csharp
public partial class StringList : IList<string>
{
    public StringList(IEnumerable<string> items)
    {
        _items = items?.ToList() ?? throw new ArgumentNullException(nameof(items));
    }

    private readonly List<string> _items;

    public string this[int index] { get => _items[index]; set => _items[index] = value; }
    public int Count => _items.Count;
    public bool IsReadOnly => false;

    public void Add(string item) => _items.Add(item);
    public void Clear() => _items.Clear();
    public bool Contains(string item) => _items.Contains(item);
    public void CopyTo(string[] array, int arrayIndex) => _items.CopyTo(array, arrayIndex);
    public int IndexOf(string item) => _items.IndexOf(item);
    public void Insert(int index, string item) => _items.Insert(index,
```
