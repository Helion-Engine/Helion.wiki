# C++ Coding Standards

A lot of the coding conventions here will follow from the [LLVM coding standards](https://llvm.org/docs/CodingStandards.html), the [C++ core guidelines](https://github.com/tvaneerd/CppCoreGuidelines), and what you'd find in mainstream languages like Java and C#. A lot of influence in the following coding standards comes from these two languages.

Further, a list of reasons will be provided with each rule and reasoning as to why it was chosen.

If any code exists that don't agree with the coding standard, it should fixed be in a pull request unless there's a good reason.

## Language standard

- **Use the latest C++ compilers**

As of writing, this is C++17. When C++20 (and later versions) come out, the codebase should be migrated to the newer version and any old code should be upgraded as needed.

- **Use the standard library instead of rolling your own implementation (with one exception)**

We want to use the standard library as much as possible because it is battle hardened code that will get the job done, and avoid us writing and testing extra code. We want to have as little code as possible, and what code we do need should be as clean as we can make it and tested to make sure it works.

The exception to this rule is our wrappers around the standard library data structures which is called the *Stream API*. This is documented in detail within the architecture document.

## Mechanical formatting

- Public functions should have java-style docs like /** ... */, private is not required; getters/setters/begin/end do not need documentation unless they do additional logic
- Headers should have a quick license at the top
- Classes and structs should have an overview documentation similar to functions.
- Should only use // for comments, don't use /* */ except for temporary debugging
- Never commit #if 0 #endif or commented out source code, we have source control
- Headers should follow this order: https://stackoverflow.com/questions/2762568/c-c-include-header-file-order
- Only whitespace, no tabs
- Indentation of 4
- Max column width of 120 characters for source code
- Max column width of 80 for comments
- functions should not span longer than a window height unless there is a good reason
- files should be <= 250 lines (give or take +/-50) unless there's a good reason
- k&r style braces

## Styling

- **Use `and`, `or`, `not` instead of the double symbol variants, leave `&`, `|`, ...etc for bitwise operations only**

It's easier to read and becomes less confusing when doing a bunch of bitwise tricks (which unfortunately have to come up sometimes).

- Avoid rvalue references in parameters unless you have a good reason
- Use auto only for template metaprogramming or extremely long types
- Do not pad template right angle brackets with spaces, this isn't C++03 anymore
- Always use nullptr, never use NULL
- Always use the stream API `each()`, `enumerate()`, or range-based for loops, only use index loops if a situation demands it
- Apply override to everything that overrides
- All constructors should be explicit except
- Lambdas should be intented like code
- Used braced initializers where needed if its clear
- Use structs for PODs, classes for everything else; if the member has no private components it should be a struct
- Pad initializer lists like Java/C#
- Use braceless if/else only if the indentation level is extremely clear
- Return early to avoid nested indentation
- Align switch/case labels
- Variables and functions are `camelCase`, template types and classes are `PascalCase`, static const are `SNAKE_CASE`, anything wrapping or emulating the C++ standard library should use `lower_snake_case`
- do not use `using namespace ...;` in headers, but do use them in `.cpp` files to reduce verbosity
- space after keywords, no padding around brackets, padding around operators/symbols
- trailing operators at the end of multiple lines
- do not use macros, unless you #undef them at the end of the header
- no exceptions unless they are fatal, handle it using `Expected<,>` or `Optional<>`
- use template metaprogramming to write less code, but you must static_assert() with very clear messages if you are doing something slightly complex (insanely complex TMP is highly discouraged)
- use references everywhere unless a pointer is specifically needed (such as storage in a container)
- const everything possible
- if there are too many parameters, make a struct for it and assign invariants to its constructor
- always assert with a reason, never a blank string
- use `[[fallthrough]]` annotation if a case statement doesn't have a break
- no `goto` unless there is a really good reason
- assign elements in the class definition if the constructor doesn't set them, then give priority to constructor initializers, then setting values in the class
- use signed integers instead of unsigned
- no unions, use Variant<> instead
- use #pragma once instead of include guards
- avoid forward declarations as much as possible
- all code should be in the Helion namespace unless there is a good reason
- initialize variable in the line it is declared
- references/pointers are closer to the type than the variable
- never use raw arrays, use std::array (aka, Array<,>)
- use the aliases in `util/aliases/...` instead of the standard library types
- constructors should do little to no work, and should enforce invariants strongly
- create a static creator and make the constructor private if invariants are tough to enforce
- operator overload if it makes sense
- only use raw pointers for storing values in a container that aren't null
- if a pointer is returned, it should never be null (should always return a reference or copy unless there's a good reason)
- avoid friends as much as possible unless really required
- use static_cast<Class> instead of (Class); using int(someArithmeticType) is okay and an exception
- postincrement is fine, the compilers are smart enough to turn them into preincrement as needed
- if the logic for some implementation is really small, it can all stay in a header file instead of making a bunch of very small cpp files
- files must have a `cpp` or `hpp` extension
- no hungarian notation ever
- double indent for constructor member initialization
- use TODO, NOTE, and OPTIMIZATION as needed
- class ordering: private, protected, public; types, static, constexpr, members; ctors/dtors, static, instance
- no spaces in template symbol types (ex: vector<char*>, not vector<char *>)
- dont do multiline commands (ex: if (a) b; ... case a: b; break;)
- avoid singletons
- RAII everything that can be
- avoid inout parameters
- use the *Stream API* as much as possible for code clarity, or augment it if it's missing something convenient
- never use `new` unless there is a good reason, always use `UniquePtr<>`
- return by name since C++17 has guaranteed copy elision
- use `= default` and `= delete` instead of writing them out manually.
- a destructor should never fail nor throw
- use brace constructing to avoid most vexing parse/accidental function declarations
- don't avoid negative values by using unsigned, only use for bit operations or for compatibility with resources
- do not use threading unless there is a clear bottleneck which is highly parallelizable and can be threaded without needing to lock (or lock minimally)

## Additional standards

- **Use as many asserts from `util/Assertions.hpp` as possible**

It was designed to be stripped out at compile time in release mode. It's best to assert as much as possible so we error out both early and fast. Assertions should *not* be used for handling input from modding files (like wads, or resources in the wads), but rather programmer mistakes (such as providing an out of range index or making sure we actually have the proper invariants).

In short, assert when a developer could write a mistake, use `Optional<>` or `Expected<,>` when it's beyond our control.

- **Never return booleans, use `Optional<>` or `Expected<,>`**

Using `Optional` is better for indicating potential failure without a reason (unless there is a performance reason for using booleans), however `Expected<..., String>` is even better since it allows us to log a message on what the failure was.

`Optional` should be reserved only for things where it's dead simple to understand what a missing value implies (ex: such as getting a value from a map, you clearly know what an empty optional means).

In an effort to make the code cleaner, an exposed `make_unexpected(...)` function is available so that code can be written in an easier way:

```cpp
if (list.empty())
    return make_unexpected("List has no elements");
    
myList.filter(greaterThanTwo);
return doStuff(list);
```

- **Don't call Optional::has_value(), use it in the branch condition directly**

Same goes for `Expected<,>`, this reduces verbosity.

```cpp
// Bad
if (myOptional.has_value()) {
}

// Good
if (myOptional) {
}
```

- **Use enumerations instead of booleans**

We have strong typed enumerations now. It's much clearer to read `obj.eat(FoodType::Vegetables)` than `obj.eat(true)`. After inspecting the assembly, I've seen that the compiler will turn enumerations with only two values into the respective booleans for us, so the code will be optimal.
