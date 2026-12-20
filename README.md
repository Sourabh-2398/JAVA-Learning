# Java: Intermediate Topics

Examples of the Java features that come up in interviews: interfaces, functional interfaces, comparators, streams, annotations, reflection and bit manipulation.

## How to run

Open in IntelliJ (mark `src` as the sources root) and run any file with a `main` method, or:

```bash
javac -d out $(find src -name "*.java")
java -cp out ComparatorVsComparable.CarTest
```

## Topics

| Folder | Topic | Run this |
|---|---|---|
| `Interfaces/` | Interfaces, inheritance between interfaces | – |
| `Implement/` | Implementing your own `Predicate`, `Function`, `Consumer`, `Supplier` | `Implement.FlyingBird` |
| `ComparatorVsComparable/` | `Comparable` (natural order) vs `Comparator` (custom order) | `ComparatorVsComparable.CarTest` |
| `Streams/` | Stream API: filter, map, collect | `Streams.Streamlearnings` |
| `CustomAnnotation/` | Writing and reading your own annotations | `CustomAnnotation.Driver` |
| `Reflection/` | Inspecting classes, fields and methods at runtime | `Reflection.ReflectionTutorial` |
| `BitwiseOperators/` | `&`, `\|`, `^`, `~`, shifts | `BitwiseOperators.BitWiseOperators` |
| `Learning/` | `ConcurrentModificationException` and how to avoid it | `Learning.ConcurrentModificationExceptionExample` |
| `Thread/` | A first thread example | `Thread.ThreadDemo` |
| `Practice/`, `MockInterview1/` | Practice problems (max points from cards, string permutations) | `Practice.DriverClass` |
| `udemyExercise/` | Parsing an API response string | `udemyExercise.APIResponseParser` |

**Prerequisite:** the `javaLearning` repo (Java basics).
