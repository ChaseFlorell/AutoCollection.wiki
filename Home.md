The welcome page is already in Markdown format. Here it is:

# AutoCollection

[![main](https://github.com/ChaseFlorell/AutoCollection/actions/workflows/main.yml/badge.svg)](https://github.com/ChaseFlorell/AutoCollection/actions/workflows/main.yml)[![continuous](https://github.com/ChaseFlorell/AutoCollection/actions/workflows/continuous.yml/badge.svg)](https://github.com/ChaseFlorell/AutoCollection/actions/workflows/continuous.yml) [![NuGet](https://img.shields.io/nuget/v/AutoCollection.svg)](https://www.nuget.org/packages/AutoCollection/)

## What is AutoCollection?

AutoCollection is a lightweight .NET source generator that eliminates boilerplate code by automatically creating type-safe collection wrappers for your classes. With a simple attribute, you can generate full `IReadOnlyList<T>` or `IList<T>` implementations without writing repetitive code.

## Key Features

- **Zero Runtime Dependencies** - AutoCollection runs at build time using C# source generators
- **Type Safety** - Get compile-time checking for your collections
- **Minimal Code** - Define collection types with just a single attribute
- **Customizable** - Use default implementation or provide your own backing field and constructor
- **Lightweight** - Generates only the code you need with no performance overhead

## Quick Start

### Installation

Install the AutoCollection package via NuGet:

```shell script
dotnet add package AutoCollection
```

## Documentation

Get started with AutoCollection by exploring our documentation:

- [Introduction to AutoCollection](Introduction.md) - Learn about the library and its basic concepts
- [Using GenerateReadOnlyList](GenerateReadOnlyList.md) - Create immutable collection wrappers
- [Using GenerateList](GenerateList.md) - Create mutable collection wrappers


### Basic Usage

Simply apply the `GenerateReadOnlyList` attribute to a partial class:

```csharp
using AutoCollection;

// Create a read-only collection of strings
[GenerateReadOnlyList(typeof(string))]
public partial class StringCollection { }

// Usage:
var strings = new StringCollection(["one", "two", "three"]);
Console.WriteLine(strings.Count);    // 3
Console.WriteLine(strings[0]);       // "one"
```


For a mutable collection, use the `GenerateList` attribute:

```csharp
using AutoCollection;

// Create a mutable collection of strings
[GenerateList(typeof(string))]
public partial class MutableStringCollection { }

// Usage:
var strings = new MutableStringCollection(["one", "two"]);
strings.Add("three");
Console.WriteLine(strings.Count);    // 3
```


## Requirements

- .NET 6.0 or higher
- C# 10.0 or higher

## Links

- [GitHub Repository](https://github.com/ChaseFlorell/AutoCollection)
- [NuGet Package](https://www.nuget.org/packages/AutoCollection/)
- [Documentation](https://github.com/ChaseFlorell/AutoCollection/blob/main/readme.md)

## License

AutoCollection is licensed under the MIT License.