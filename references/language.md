# Lazy Java language

This reference defines a compact authoring format, not a new runtime or compiler. It is intentionally Java-adjacent so each statement has a predictable Java counterpart. Users may write ordinary Java pseudocode when a construct is not covered; preserve its stated semantics and call out uncertainty.

## Core form

```text
class com.example.TypeName {
    - final String name;

    + int count(List<> names) {
        int total = 0;
        for each String name in names {
            if name != null {
                total = total + 1;
            }
        }
        return total;
    }
}
```

Declare a class with `class Qualified.Name` or `class Name`. For a qualified name, the final segment is the Java class name and all preceding segments form the package. Thus `class com.example.TypeName` generates `package com.example;` and `class TypeName`. A simple name has no package unless the surrounding project supplies one. Do not ask the user to write a separate `package` command. Imports may be written as `import java.util.List;`. A class contains field and method declarations. Fields and methods use Java types. Method bodies use the statements below; Java expressions and operators retain Java meaning and precedence.

## Members and visibility

Write fields without a `field` keyword. A leading `+` means `public`; `-` means `private`. The marker is optional when the visibility is clear from surrounding context; if omitted, use the project's convention or choose the narrowest visibility needed. Other Java modifiers such as `static` and `final` may be written after the visibility marker or as Java keywords.

```text
- String name;
+ static final int LIMIT = 10;
```

The `method` keyword is optional. A member declaration with a type, a name, a parameter list immediately after the name, and a body is a method. A declaration with a type and name followed by `;` or `= expression;` is a field. A method call inside a field initializer does not make the field a method. Use `method` before a declaration only when it improves readability or disambiguates an unusual form. Methods use the same optional visibility markers:

```text
+ int count(List<> names) { ... }
- void reset() { ... }
method + void reset() { ... }  // optional keyword
```

`+` and `-` are visibility markers only in the modifier position before a member's type. Translate them to Java `public` and `private` respectively.

Each class declaration determines its own package. When generating multiple top-level classes, place classes in separate Java files when their qualified names differ; do not emit multiple package declarations in one file. If the project layout imposes a different placement, follow it while keeping each class's declared package.

## Statements

```text
Type name = expression;         // local declaration; type is required
name = expression;

if condition { ... }
else if condition { ... }
else { ... }

for each Type item in expression { ... }
while condition { ... }

return expression;
return;                          // void method only
throw expression;
break;
continue;
```

`for each` preserves the iteration order of the source expression. Use explicit `for (init; condition; update)` when index, update order, or mutation during iteration matters. Blocks use braces. Local declarations omit Java's `let`-like pseudocode keyword; they still include an explicit type.

## Types and contracts

Use Java types, including generic types, arrays, and primitives. A generic argument may be left blank when the surrounding code determines it unambiguously: `List<> names` means `List<String>` if, for example, the body iterates with `for each String name in names`. Infer only when constraints from declarations, assignments, method calls with known signatures, or the surrounding Java project leave one valid type. Do not guess from a variable name or domain convention. If more than one type fits or no usage determines it, expose the unresolved type and ask for clarification or preserve a Java-compatible placeholder with a clear note. The output Java must use fully specified generic arguments or valid Java diamond inference at an expression construction site; never emit a declaration such as `List<>` that Java rejects.

Supported concise aliases are:

- `text` → `String`
- `whole` → `int`
- `long whole` → `long`
- `decimal` → `double`
- `truth` → `boolean`
- `nothing` → `void` (return type only)
- `List<T>`, `Set<T>`, `Map<K, V>` → corresponding `java.util` interfaces
- `Optional<T>` → `java.util.Optional<T>`

Prefer Java spellings where ambiguity is possible. `null` is allowed only where the declared type and contract allow it. Java reference types are nullable unless the pseudocode says `non-null`; do not infer nullability from a type name.

Optional contracts can appear before a method body:

```text
+ User find(UserId id) {
    requires id != null;
    ensures result == null || result.id == id;
    ...
}
```

`requires` describes a precondition. `ensures` describes a postcondition; `result` refers to the returned value. They do not automatically become runtime checks. Implement a check only if the request says contracts must be enforced at runtime or the repository has an established contract mechanism. Otherwise retain them as documentation or state that the contract is not mechanically enforced.

## Program entry point

`main` marks the Java application entry point. A bare `main { ... }` block translates to `public static void main(String[] args) { ... }`. The argument name is `args` unless the pseudocode or project convention specifies another name. The Java entry-point method is always named `main`; do not emit extra identifiers in its declaration. If `main` is followed by a label or routine name, determine whether it identifies a routine to call or is only descriptive before translating it.

## Error behavior

Use Java `throws` declarations and `throw` statements for exceptions. A phrase like “fails if missing” is underspecified unless it names the exception, return behavior, or contract. Ask or expose the choice. Do not silently choose between exception, `null`, `Optional.empty()`, sentinel value, or logging.

## Translation notes and precision

Translate declarations and statements literally, while adapting syntax to the project's Java version. Use parentheses when needed to preserve expression grouping. Preserve short-circuit operators (`&&`, `||`) and the order of side effects. Do not rewrite loops as streams or introduce clever abstractions unless requested.

The language improves precision by making types, contracts, and control flow explicit. It cannot resolve missing requirements by itself. If behavior depends on unspecified input limits, equality rules, ordering, time zones, concurrency, persistence, or failure semantics, surface that gap instead of inventing a rule.

## Worked example

Pseudocode:

```text
class example.NameFilter {
    + List<String> nonBlank(List<> names) {
        List<String> result = new ArrayList<>();
        for each String name in names {
            if name != null && !name.isBlank() {
                result.add(name);
            }
        }
        return result;
    }
}
```

Java:

```java
package example;

import java.util.ArrayList;
import java.util.List;

class NameFilter {
    public List<String> nonBlank(List<String> names) {
        List<String> result = new ArrayList<>();
        for (String name : names) {
            if (name != null && !name.isBlank()) {
                result.add(name);
            }
        }
        return result;
    }
}
```

This example preserves encounter order and excludes both null and blank strings because those conditions are explicit. It does not define behavior for a null `names` argument; add a contract or handling rule if that case matters.
