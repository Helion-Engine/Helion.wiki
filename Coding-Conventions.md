# Coding standard

- Minimize comments, unless it is tricky code. There is rarely a case for this since we're not in C++. You can almost always avoid comments by naming things better.

```cs
// Really bad
int something() {
    // Get the weather.
    int temp = getWeatherTemp();
    
    // Convert to celsius.
    int celsius = toCelsius(temp);
}
```

This can be summarized by an introductory chapter in the book Clean Code. But for brevity: You should let your function names and variables do the talking. Comments that add nothing are at _best_ noise... at worst, misleading or wrong.

This does not mean you should not comment, but instead let your properly well thought out variable and function names be the comments instead, and reserve comments for places that you cannot express it right.

### New features

Use newer C# features if they clean up the code.

```cs
// Bad
if (a != null)
    if (a.b() != null)
        if (a.b().c() != null)
            if (a.b().c().getName() != null)
                handle(a.b().c().getName());
            else
                handle("Unknown");
            
// Good
handle(a?.b()?.c()?.getName() ?? "Unknown");
```

Our goal is to decrease our cognitive burden and keep our code as condensed and clean as possible. This however does not mean you should be naming variables with a few letters. The only times you can use single letter variables are if it is very clear. Examples of when it is okay are loop iteration values, and vector dimension references like `x`, `y`, `z`.

It is frowned upon to have two loops that use `i` and `j` though. You can use `i` when you clearly mean the index.

You should always use foreach loops unless you have a specific reason to use loop iteration.

```cs
// Bad
for (int i = 0; i < ids.Length; i++) {
    int id = ids[i];
    // ...
}

// Good
foreach (int id in ids) {
    // ...
}
```

### Getting rid of null

Never return null unless there is a very good reason _and_ it is heavily documented. They can bring down the entire program, and constantly writing null pointer checks at the beginning of each function adds a significant amount of noise. You should return a blank data structure like an empty list or a default version of an instance.

```cs
// Bad
List<int> squareElements(List<int> elements) {
    if (elements == null)
        return null;
    // ...
}

// Good
List<int> squareElements(List<int> elements) {
    if (elements == null)
        return new List<int>();
    // ...
}
```

Likewise, we will assume that all arguments are also not null unless the function _explicitly_ documents that it can accept nulls.

This also includes fields:

```cs
// Bad
public class World {
    List<object> myList; // This is null by default.
    
    // ...
}

// Good
public class World {
    List<object> myList = new List<object>();
    
    // ...
}
```

The only time you do not need to do this is if the constructor will be passed in a value to set the field.

### Use Optional<> or Expected<,> to return possible failure

This is a common design pattern used in modern languages now. I've created an Optional class which either has a value or it doesn't. It's overloaded to be able to be used in boolean contexts.

```cs
// Bad
void func()
{
    List<Player> players = GetEvilPlayers();
    
    if (players == null)
       foreach (Player player in players)
            // ...
}

// Good
void func()
{
    Optional<List<Player>> players = GetEvilPlayers();
    
    if (players)
        foreach (Player player in players.Value)
            // ...
}

// If you think it's worth logging an error message over, Expected<> is even better
void func()
{
    Expected<List<Player>, string> players = GetEvilPlayers();
    
    if (players)
        foreach (Player player in players.Value)
            // ...
    else
        log.Error($"Game mode does not support evil players for reason {players.Error}");
}
```

### Constructors should be ready to be used after construction

Your constructor should not need extra calls to be functional after instantiation.

```cs
// Bad
Obj myObj = new MyObj(123);
myObj.initialize(connection);
```

All the dependencies should be provided with the constructor such that it is operational upon creation of the object. If it requires multiple initialization steps, that means an object can exist in an invalid state. It also assumes the user knows to call the extra initialization method and this may not be always that obvious.

### Exceptions (and the one case where we use null)

Never throw exceptions unless it is a fatal error. Instead return an `Expected<,>` (or a boolean at worst). Because C# has unchecked exceptions, we can't enforce that code we call is exception free. This means if we accidentally forget to wrap in try/catch or the documentation is not up to date then a rogue exception will take down our whole program. The intent is to have a rock solid and stable application... especially because we don't want people losing their maps due to a developer error! In massive codebases it's impossible to remember what throws and doesn't throw except intuition about things that are likely volatile (such as IO).

If you have problems in your constructor and it feels like it should be handled by throwing an exception, refactor it into a static creator and make the constructor private. While we have no choice but to return null in this case, we at least force the user to handle the extra return type. This would stick out in a sore thumb in code review if someone ignores the second return type.

```cs
// Bad
public class World {
    public World(MapData mapData) {
        if (mapData.isCorrupt())
            throw new WorldException(":/");
        // ...
    }
}

// Good
public class World {
    private World() {
        // ...
    }
    
    public static Expected<World, string> create(MapData mapData) {
        if (mapData.isCorrupt())
            return "Oh no!";
        return new World(mapData);
    }
}
```

As per usual, if you call the standard library or some third party code then you are responsible for reading the documentation of the functions you're calling and make sure no exceptions bleed through.

The only case where it would be acceptable to throw an exception is if there is something far beyond your control and the program is better off crashing than continuing. An example of this would be running out of memory (albeit more of a C++ than C# example), or being unable to grab a device driver to render upon if the user wants to use the map editor.

### Strive to have each class be standalone and atomic

This is essentially the [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). Classes that do multiple things are usually harder test, more brittle, and can require more work when trying to change something simple.

It is absolutely critical to design classes with one responsibility. Not only is it easier to test, but fixing things or adding features is significantly easier. There's less invariants you have to worry about since you focus on exactly one thing. You also get less coupled code as a result. These becomes very important when the codebase grows in size. While it may feel like there is extra writing because you have to make more classes, software at large scale levels are significantly more manageable when everything is not an interconnected mess with 'god objects'.

However this also means you should follow the [YAGNI principle](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it). Creating a ton of redundant classes that aren't in use is also not good.

The goal is the minimum amount of code to do what we want correctly and cleanly, and no more.

### No performance optimizations unless you have proof of a bottleneck (profiling)

You are strictly disallowed from optimizing unless the profiler shows there is an issue. Premature optimization is bad, and the runtime optimizer is much better these days.

For example, if you are doing a modulus by 2^x, you do not need to use the bitwise and of 2^x - 1, as the runtime environment or the compiler should be smart enough to realize this. If the compiler cannot, it's likely a compiler not worth using! The only exception to this rule is if there is a provable loss of performance and the optimization fixes it up without being too messy.

_This is completely different from picking reasonable data structures!_ There is no excuse for picking an O(n^3) algorithm when O(n lg n) will suffice. The only exception to this rule is if it's sufficient for the program needs and is far from a bottleneck. For example, if a program can run some polygon splitter in O(n^3) in 20 lines, but some CS paper has an implementation that does it in O(n^2  lg n) in 1200 lines, it's not worth it unless a profiler proves it is a major bottleneck.

The ideal solution is to use the standard library to do what you want, or use a library so you have to write less code. Eventually we will hit cases where we need our own solutions, and that is the time that we will have to get our hands dirty.

However you may strongly underestimate how good C# is. For example, I thought calling a 'SetPixel' routine in a double for loop over each pixel would be horrific performance wise, but it barely made a dent. The JIT compiler must be extremely potent to be able to do that, since it sometimes even gets near C++ speeds. I highly recommend writing the unoptimized version first and then writing the optimized one after, and then seeing how much you gain because it likely will be much less than you think.

Finally, usually its one or two major things that end up being the real bottleneck. It's not worth optimizing something that doesn't even put a dent in the profiler results.

### No unsafe code except where performance clearly benefits from it

There should never be a reason to call unsafe code unless a massive performance bottleneck can be solved by it. While rare, some examples of using unsafe mode would be updating/editing pixel buffers, or communicating with something native that uses pointers. The profiler would need be prove such a case if it is not the 'native pointer communication' issue where your hand is forced.

# Coding style

- Use Allman style as per Microsoft documentation guides.

- Avoid underscores as per Microsoft documentation guides.

- The order of code is as follows:

```cs
using <namespaces>

namespace DoomBuilder3.Your.Stuff.Here

class ...
```

- All public methods that are not auto-generated should be documented.

- Use PascalCase for method names and public fields. Use camelCase for private fields and local variables. Don't use SNAKE_CASE anymore for constants, as Microsoft's coding guidelines no longer recommend underscores. There _may_ be some lingering snake case constants in the codebase, and if so they should be converted in a pull request.

- Static come before instance, and there is a public -> private ordering. Method ordering is constructor, static, then instance. You can put your methods in any order you want, but cluster them by access modifier. Finally, If a no-arg constructor is needed, it should come first. Any copy constructors come after. If a destructor is needed, that is the last "constructor".

```cs
public class Stuff {
    public static const MyStuff = 4;
    private static const Blocks = 42;
    
    public int Dimension { get; set; }
    protected int Width;
    private int size;
    
    public Stuff() {
    }
    
    public Stuff(Stuff s) {
    }
    
    public ~Stuff() {
    }
    
    private static int DimensionToWidth() {
    }
    
    private void CalculateStuff() {
    }
    
    public void ShrinkWidth() {
    }
}
```

- You may do single line `if`'s. This is okay if and only if each line is a new indent.

```cs
// Good
if (something)
    doSomethingElse();
    
// Also good
for (var heh : stuff)
    if (heh.SuperPower)
        UnlimitedPower();
```

- You may not do single line indentation if there's a mixture of 2+ if's and 1+ else's. Instead use brackets.

```cs
// Bad
if (something)
    if (somethingElse)
        Yes();
    else
        No();
```

- Logical operators are at the end of the line if the line is too long and needs to be broken up.

```cs
// Bad
if (SomethingLong().roflcopter().yikesThisIsLong()
        && ThereIsSomethingEvilHere().features()
        && ...) { ... }
        
// Good
if (SomethingLong().roflcopter().yikesThisIsLong() &&
        ThereIsSomethingEvilHere().features() &&
        ...) { ... }
```

- As seen above, when breaking up a conditional, indent twice

```cs
// Good
if (SomethingLong().roflcopter().yikesThisIsLong() &&
        ThereIsSomethingEvilHere().features() &&
        WatchOutForDumpstersOnFire.IsOnFire)
{
    SingleIndent();
}
```

- Never do hungarian notation.

```cs
// Bad
boolean bIsEvil = true;
```

- Comments and documentation should _try_ avoid going over 80 characters

```cs
// Good

/// <summary>
/// Calculates the amount of malformed lines in the map that are specific to
/// the current map and attempts to fix all of them. If it cannot fix them, it
/// will change their 'comment' tag to indicate the error in trying to fix them
/// and write those out to the file.
///
/// If none of the above can be performed, it will return false. The caller is
/// responsible for eating snow while being owned by a snowman. This summary is
/// not a summary anymore.
/// </summary>
```

- Never commit code that is commented out. We have version control, you can delete it and bring it back from the dead later if needed. This also includes not #ifdef'ing it away either.

- Use padding around binary operators, space keywords out, and don't pad parentheses.

```cs
// Bad
1+2
int x=5;
int y = ( really - big * ( padding ) );

// Good
int numThings = ((spawns * 2) + mapThingCount);
```

- Hoist all constants set in a constructor into a field assignment

```cs
// Bad
class C {
    int Things;
    Map Map;
    
    C(Map map) {
        Map = map;
        Things = 4;
    }
}

// Good
class C {
    int Things = 4;
    Map Map;
    
    C(Map map) {
        Map = map;
    }
}
```

- Only operator overload if it makes sense. Bracket access for example is best used for anything array or dictionary-like.

- Property getter/setters should be on one line

```cs
// Bad
int Something
{
    get;
}

// Good
int Something { get; }
```

- One statement per line. Preferably one declaration per line too.

```cs
// Bad
x++; y++;

// Prefer not but it won't block a code review
int something = 2, somethingElse = 42;

// Good
x++;
y++;
```

- Try to keep away from indentation as much as possible.

```cs
// Not ideal
int func()
{
    int x = getX();
    if (x > 0)
    {
        int rofl = 12;
        int y = 4 + rofl;
        int z = x * y;
        return z;
    }
    
    return 0;
}

// Nicer, less indentation
int func()
{
    int x = getX();
    if (x <= 0)
        return 0;
        
    int rofl = 12;
    int y = 4 + rofl;
    int z = x * y;
    return z;
}
```

- Switch statements do not indent cases, they are labels. If you allow one indent for the case label, and one indent for the code, it can become an indentation clusterfuck quickly.

```cs
// Bad
public class A {
    void method() {
        switch (x) {
            case 1:
                switch (y) {
                    case 2:
                        print("six indents!?");
                        break;
                }
                break;
        }
    }
}

// Good
public class A {
    void method() {
        switch (x) {
        case 1:
            switch (y) {
            case 2:
                print("not as much indenting now");
                break;
            }
            break;
        }
    }
}
```

- Do not use `var` unless the variable type is long (like `SomeLong<Generic<Nest, ClassHere>, Heh>`).

- Always use string interpolation instead of concatenation.

```cs
// Bad
return "You're " + age + " years old!";

// Good
return $"You're {age} years old!";
```

- Use signed types as much as you can. Do not use unsigned to stop negative numbers. You should convert unsigned shorts to signed ints unless you have a good reason (space requirements, or doing bit arithmetic), and if you need to write out an unsigned short then you can convert back at writing time.

- Avoid arrays unless you want something explicitly fixed in size. Use lists instead. Arrays are not as flexible as lists. 

```cs
// Bad
int[] myArray = new int[] { 1, 2, 3 };

// Good
List<int> myList = new List<int>() { 1, 2, 3 };
```

- Avoid capitalizing acronyms unless it's a two letter acronym.

```cs
HtmlHelper htmlHelper;
FtpTransfer ftpTransfer;
UIControl uiControl; // Okay because UI is two letters
```

- Names of variables must be meaningful.

```cs
var seattleCustomers = from cust in customers
                       where cust.City == "Seattle"
                       select cust.Name;
```

- No partial classes. If you need to split up a class over multiple files, that is a code smell: it is doing too much and should be broken into multiple classes.

- Enums should be proper names and follow pascal case.

```cs
// Bad (suffix of Enum is bad)
public enum ColorEnum { ... }

// Good
public enum Color
{
    Red,
    Green,
    Blue,
    ...
}
```

- Prefer enumerations to booleans. It is a lot clearer when reading functions.

```cs
// Not ideal
void drawText("Hello", 45, 22, true); // What does the true mean?

// Clearer
void drawText("Hello", 45, 22, Align.Top);
```

- Use a [builder design pattern](https://sourcemaking.com/design_patterns/builder) if a constructor has a lot of arguments. It also prevents the list of arguments leaking into the next line.

- Keep line lengths to less than 120 or 130 characters. It makes it very annoying when I review code things side by side. I personally try to keep mine <= 100.

- Avoid requiring code to "reach through" a class if possible. We don't want to expose our internals if we can avoid it. This is not always avoidable, however it's better to prevent a user from accessing private internals and holding references to them (and worse... mutating them and violating class invariants) than to risk it.

```cs
// Not ideal
int lineCount = world.GetMapGeometry().GetLines().Count;

// Better
int lineCount = world.GetLineCount();
```

- You can `#region` for autogenerated code (like winforms stuff), however it has some important drawbacks and should be used with great care, see this discussion for an in depth answer as to why: [Stack overflow: Are regions an antipattern or code smell](https://softwareengineering.stackexchange.com/questions/53086/are-regions-an-antipattern-or-code-smell). They can be a great tool when used right, but also can hide things and mask complexity. This means great care must be taken when using them and almost certainly not use them in every class.

The rule of thumb for `#region` is that it's fair game for

1. License headers

2. A bunch of very similar one line definitions (such as parser combinators like for text parsing Decorate and such)

3. Winforms autogenerated code

4. A lot of one-liner redundant functions that are needed, which are similar and repeated and close to being noise.

Regions do not play well with my Vim addon and require me to do extra clicking to inspect the code (which defeats one of the main reasons to using Vim). I like being able to see everything in the file by using pgup/pgdown without having to click to open up things. It also is a series of extra lines in code review I have to ignore. I like being able to do lots of things from the keyboard to get stuff done faster, and regions can slow things down if they're used without a good reason.

A rule of thumb that is good for regions is that hiding the information should not cause me to spend extra time having to click around everywhere. It's okay for license headers because they are legally unavoidable noise and no one will probably ever open them. It's okay for some parser combinatoric classes with lots of definitions since they'll be a long list of one liners, but even then if I did that I'd much rather refactor them than have 300+ definitions in one file.

For this reason, usage of regions should be limited to files where splitting up definitions over multiple files is not good (we do have `partial` classes though so that would solve this) and the file is at least 400 lines of code. Even then, that means we should be refactoring, and draws on the biggest danger of regions which is hiding information from us and making it much easier to have too much code in a class. If a class is big enough that scrolling becomes a giant pain, that is exactly what you want to see because it means the class is doing way too much and needs to be broken down.

Now if a file is very big due to auto-generated stuff (in particular, `tt` files), regions may have a very good use there and seem like a great application of the preprocessor.

- Try to avoid walls of code with no spacing. Cluster together code that makes sense. If you have a function that is 20 lines long, chances are you probably have 5 lines doing one thing, then 7 lines doing another, then maybe a few more doing a third task. If you write code in blocks like

```cs
// Step 1
stuff
stuff

// Step 2
stuff
more stuff

// Step 3
there
is
stuff
here
```

The spacing acts as a logical break. Otherwise things can end up looking dense if you have an entire wall of text and you're trying to decipher it.