# Coding standard

The main goal of the coding rules is **code consistency** _(i.e. regardless of who writes the code)_.  
To achieve this, the rules should be written so that **it minimizes the number of ways to write the code**.  
<b>However, these rules are not absolute. <u>Exceptions can be made if justified.</u></b>  
A justified exception **must be recorded in a comment at the exception site**.

This is a personal standard for **tools / CLIs**, **desktop applications**, and **reusable libraries**.  
The required dialect is **C++20**. Code is assumed to be **single-threaded**; threading is out of scope.

Many checks are performed by clang-tidy. Identifier case and other tidy-enforced naming rules live in [.clang-tidy](.clang-tidy), not in this document.  
Format rules, including include order, live in [.clang-format](.clang-format).  
Compiler warning flags live in [.clangd](.clangd) and [compile_flags.txt](compile_flags.txt).  
[.clang-tidy.snake](.clang-tidy.snake) is an unofficial alternate tidy config and is not the official style.

<details open><summary><font size="5" id="coding-rules">Coding rules</font></summary>

Rules that describe the way to implement.

- General
  - Friendship: **only when declaring operators** (i.e. `<`, `==`, `<<`, ...)
  - Shared pointers: **only for instances of interfaces**. Everything else is held **by value**
  - Dynamic allocation: **do not use raw `new` / `delete`**. Smart pointers and containers are allowed
  - Exceptions: **do not use**
  - Errors: **prefer computing and returning a result**. If an error can occur, **return `bool`** and optionally update in-out parameters
  - Cast: **use `static_cast` first**, then `const_cast` when needed. Use `reinterpret_cast` **only for representation changes**. **Do not use `dynamic_cast` or `C style cast`**
  - Comments: **every public API**, plus **non-obvious internals**
  - Asserts: use the **custom `ASSERT` macro** from [libs/assert/assert.h](libs/assert/assert.h) for contract / programmer errors. The assert **logs and aborts in debug and release**. Recoverable runtime failures **return `bool`**
  - Aliases: **use the `using` keyword instead of the `typedef` keyword**
  - Lambda: **use `std::function` as the stored / passed type**, and declare the callable with a **lambda function**
  - Inheritance: **do not use inheritance** except for interfaces. Prefer composition over inheritance
  - Dead code: **do not use** (no what-if code)
  - Files: **only one class per file**, including header-only libraries
  - Libraries:
    - Implementation: **should expose only the public interface**
    - Publication: **should be published as a header-only library**. Declaration and implementation live in the **same `.hpp`**, with the implementation in a **marked region**
    - PIMPL: **do not use**
- Headers
  - Header inclusion: **use 'absolute' path** (relative path to src folder)
  - Forward declaration: **do not use**
  - Header guard: `#pragma once`
  - Helpers: **place helpers in `namespace detail`**
    - Declaration order
      - Accessibility order:
        1. public
        2. protected
        3. private
      - Categories order:
        1. Sub-classes
        2. Static methods
        3. Static members
        4. Non-static methods
        5. Non-static members
- Sources
  - Header inclusion: **use 'absolute' path except for corresponding header**
  - Definition order: **same order as declared**
  - Helpers: **place helpers in `namespace detail`**
  - Include order: **defined by [.clang-format](.clang-format)**
- Variables
  - Declaration
    - Instruction: **only one declaration per line**. This rule also applies for class members
    - Initialization: **if possible, initialize variable on declaration**. This rule also applies for class members
  - Scope: **declare the variable inside a method, a class, or a namespace**
  - Inline variables: **only for constant** or singleton (should be avoided)
  - Pointer/Reference: **use references instead of pointers when the value is not optional**, unless the object is contained in a data structure
  - Constness: **maximize the constness of variables**
  - Primitive type: **use only strong primitive types** _(e.g. `uint32_t`, `size_t`)_
  - Type: **use the most accurate types** _(e.g. `istringstream` instead of `stringstream`)_
  - `auto` keyword: **use `auto` for locals**. **Spell the type** in public signatures and class members
- Functions
  - Inline functions: **only for template specialization**. Other inline functions should be avoided
  - Inline methods: **only for setters and getters**
  - Result: **prefer computing and returning a result**. **Avoid mutating variables in a function**
  - `return` instruction: **immediately exit a function when a required condition is not fulfilled**
  - Overloading: **allowed**, and **preferred for a fixed set of types**. Use templates **only for truly generic code**
  - Parameters
    - Default value: **allowed, but should be avoided**
    - Passing: **pass primitive types by value**, **pass any other types by `const` reference unless mutated**
  - Global scope functions: **do not use**, functions should be placed within a namespace or a class
  - Static functions: **do not use**. Place helpers in `namespace detail`
- Structs
  - Usage: use structs for **mainly public attributes and methods**  
    Other rules in `Classes`
- Classes
  - Constructor: **do not use implicit conversions**, use the `explicit` keyword
  - Virtual: **declare the destructor as a virtual for classes that contain virtual methods**
  - Concept: **prefer concepts over interfaces**
  - Interface:
    - Usage: use interfaces **when polymorphism is required within a collection** (like array, set, map, ...)
    - Implementation: **should be implemented as a class with only virtual methods**
  - Accessibility: **minimize the accessibility of the class members**
  - Constness: **maximize the constness of the member functions**
  - Static: **only for utility functions with private implementation**, use namespaces if no private implementation
- Namespaces
  - Usage: use namespaces **for utility functions, for libraries, for converters of enumerators, for enumerators as flag, and for `detail` helpers**
  - `using` instruction: **`using namespace` instruction should be avoided** or used in a function scope or namespace scope (not in global scope)
- Enumerators
  - Declaration: should be declared with `enum class` except for flags where it should be declared with `namespace E<enum_name> { enum Type { ... } }`
  - Flags: all values should be defined with `1 << N`, where `N` is the index of the value
  - Converters: **all functions should be defined in the namespace corresponding to the enumerator** as `static constexpr` functions with `switch case` statements
- Unions: **use variants instead of unions**
- Macros:
  - Usage: use macros **when using `__FUNCTION__` or `__LINE__`**
  - Implementation:
    - public macros should be surrounded by `do { ... } while (0)`
    - macros with parentheses should be called with `;` (i.e. no `;` at the end of the macro)
    </details>

<details open><summary><font size="5" id="naming-rules">Naming rules</font></summary>

Rules that describe the way to name.  
Case conventions enforced by clang-tidy are omitted here.

- General
  - Language: **English** only
  - Word `number`: **do not use `number`. Use `count`, `id` or `index`** _(e.g. carId instead of carNumber)_
  - Plural: **no plural, describe as a container** _(e.g. carList instead of cars)_
  - File name: **same as declared/defined class**, PascalCase for class, PascalCase without leading `E` for enumerator, snake_case for namespace
  - Folder name: **snake_case**
- Headers
  - Extension: `.h` only if c compatible, else `.hpp`
  - Content: declarations, and the **implementation region** of a header-only class
- Sources
  - Extension: `.cpp`
- Variables
  - Iteration index: **`i, j, k...` are reserved name for iteration index**
  - Naming: **same name as type by default** _(e.g. FileWatcher fileWatcher)_. Use a **role name** only when several objects of the same type exist
  - Boolean: **boolean variables must start with `is`** _(e.g. isToPrint, isWithWheel)_
  - Container: **container variables must end with the type of the container** _(e.g. std::map<string, int> nameAgeMap)_
  - Modifiers _(as class member)_
    - Private/Protected/Public: **do not use any marker**
    - Static: **do not use any marker**
- Functions
  - Boolean: **boolean functions must start with `is`** _(e.g. isAbleToWalk, isReadable)_
  - Modifiers _(as method member)_
    - Private/Protected/Public: **do not use any marker**
    - Static: **do not use any marker**
- Enumerators
  - Flag declaration: **namespace E\<enum_name\> { enum Type { ... } }**
  - Namespace: **same name as enum without leading `E`**
- Classes
  - Naming
    - Modifiers
      - Interface _(only virtual pure methods)_: **PascalCase with leading `I` and trailing `able`** _(e.g. IPlayable)_
      - Static _(only static methods)_: **do not use any marker**
      - Templated: **do not use any marker**
    - Order:
      1. Data involved _(e.g. Car, Shoe, Key)_ _(still no plural)_
      2. Data processing method _(e.g. Watcher, Cleaner, Filter)_
    - Extension: **the implementation class name must end with its interface / parent class name**  
       Abbreviate the parent name if its length is greater than `15`  
       Add a comment just above the parent class to define the used abbreviation
      Other rules in `Types`
- Methods
  - Should start with `get` only if no computation is involved, should return a reference or a pointer.
- Macros
  - Private macros: **leading `P_`**
  </details>

<details open><summary><font size="5" id="format-rules">Format rules</font></summary>

All of the format rules to apply are defined in the [clang-format file](.clang-format).

</details>
<br>

# License

MIT License. See [LICENSE file](LICENSE).
Please refer me with:

    Copyright (c) Nicolas VENTER All rights reserved.
