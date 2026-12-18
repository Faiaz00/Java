<div align="center">

# ☕ Java Fundamentals

**Core Java, from primitive types to object-oriented design, as small runnable programs with explanations in the comments.**

![Java](https://img.shields.io/badge/Java%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Compile](https://github.com/Faiaz00/Java/actions/workflows/build.yml/badge.svg)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

This repository is my learning log for Java. Each file is a self-contained program that focuses on one concept, with comments explaining the reasoning behind it. These fundamentals are applied in my larger project, [Mini-IMDb](https://github.com/Faiaz00/Mini-IMDb), a JavaFX movie database built with a layered architecture.

## Contents

| # | Topic | File | What it covers |
| --- | --- | --- | --- |
| 01 | Basics | [`DataTypes.java`](01-basics/DataTypes.java) | Primitive types, literals (binary, hex, underscores), type conversion and casting, operators |
| 02 | Control flow | [`Conditionals.java`](02-control-flow/Conditionals.java) | `if` / `else if`, nested ternary operator, `switch` |
| 02 | Control flow | [`Loops.java`](02-control-flow/Loops.java) | `while`, `do-while` (runs at least once), `for` and nested loops |
| 03 | Methods | [`Methods.java`](03-methods/Methods.java) | Instance methods, return values, early return, method overloading |
| 04 | Arrays | [`ArrayBasics.java`](04-arrays/ArrayBasics.java) | 1D, 2D and jagged arrays, random fills, enhanced `for` |
| 04 | Arrays | [`ArrayOfObjects.java`](04-arrays/ArrayOfObjects.java) | Arrays of `Student` objects and iterating over them |
| 05 | Strings | [`Strings.java`](05-strings/Strings.java) | Immutable `String`, mutable `StringBuffer` (thread-safe) vs `StringBuilder` |
| 06 | OOP | [`ClassesAndObjects.java`](06-oop/ClassesAndObjects.java) | Defining classes, creating objects, calling methods |
| 06 | OOP | [`Encapsulation.java`](06-oop/Encapsulation.java) | `private` fields with getters and setters |
| 06 | OOP | [`StaticMembers.java`](06-oop/StaticMembers.java) | Static variables shared across objects, static methods, accessing instance data from a static method |
| ★ | Project | [`BMICalculator.java`](projects/BMICalculator.java) | Console BMI calculator: `Scanner` input, unit conversion, BMI categories |

## Running a Program

Requires JDK 17 or newer (CI uses JDK 21). Each file is a standalone program, so run it directly with the single-file source launcher:

```bash
git clone https://github.com/Faiaz00/Java.git
cd java
java 06-oop/Encapsulation.java
java projects/BMICalculator.java
```

Or compile first:

```bash
javac -d out 02-control-flow/Loops.java
java -cp out Loops
```

Every file is compiled on each push by [GitHub Actions](.github/workflows/build.yml).

## Next Topics

- Inheritance, polymorphism and abstract classes
- Interfaces and lambdas
- Exceptions
- Collections framework (`List`, `Map`, `Set`)
- Streams API

## License

Released under the [MIT License](LICENSE).
