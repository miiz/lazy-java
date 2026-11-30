# Lazy Java

Lazy Java aims to make Java easier to write without making the result vague. It uses a small, readable pseudocode language that can be converted into clear, valid Java code.

The goal is a simple and precise Java converter: pseudocode removes repetitive Java syntax, while explicit types, control flow, and behavior keep the generated code predictable. When context does not determine a detail—such as a generic type or error behavior—the converter should surface the ambiguity instead of guessing.

## Example

Pseudocode:

```text
class com.example.Greeting {
    + String message(String name) {
        return "Hello, " + name;
    }
}
```

Generated Java:

```java
package com.example;

class Greeting {
    public String message(String name) {
        return "Hello, " + name;
    }
}
```

## Syntax at a glance

- A qualified class name such as `class com.example.Greeting` supplies the package and Java class name.
- `+` means `public`; `-` means `private`.
- Fields are identified by their declaration shape, so no `field` keyword is needed.
- Methods are identified by their parameter list and body, so `method` is optional.
- Local variables use typed declarations such as `String name = "Ada";`; no `let` keyword is needed.
- Generic arguments such as `List<>` may be omitted when the surrounding code unambiguously determines the type.
- `main { ... }` denotes Java's `public static void main(String[] args)` entry point.

See [references/language.md](references/language.md) for the language rules and translation examples. The reusable Codex skill instructions are in [SKILL.md](SKILL.md).
