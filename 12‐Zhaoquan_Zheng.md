# Swift Learning Progress

## Week 1

For Week 1, I started learning Swift fundamentals through the first part of *100 Days of SwiftUI*.

I focused on:

- Variables and constants
- Strings and numbers
- Booleans
- String interpolation
- Arrays, dictionaries, sets, and enums
- Type annotations
- `if` statements
- `switch`
- The ternary operator
- `for` loops
- Functions
- Parameters and return values

This week helped me become familiar with basic Swift syntax and how values are stored and changed.

I especially practiced using arrays, loops, random numbers, and functions in my Week 1 Playground assignment.

One concept that became clearer to me was how values can accumulate inside a loop. For example:

```swift
line += symbols[randomInt]
````markdown


## Week 2

For Week 2, I continued learning Swift fundamentals through the next section of *100 Days of SwiftUI*.

I focused on:

- Default parameter values
- Throwing functions
- Error handling with `do`, `try`, and `catch`
- Closures
- Passing functions into functions
- Structs
- Stored and computed properties
- Property observers
- Access control
- Static properties and methods
- Classes
- Inheritance
- Protocols
- Extensions
- Optionals
- Nil coalescing

This week was more challenging because many of the concepts were more abstract than the topics from Week 1.

I spent more time understanding closures, computed properties, and optionals. I also started to understand how Swift handles errors and why functions can use `throw` instead of returning a normal value.


## Week 3

This week I started learning SwiftUI and began applying the Swift fundamentals from the previous two weeks to a real app interface.

I focused on:

- SwiftUI `View`
- `body`
- `VStack`
- `NavigationStack`
- `NavigationLink`
- Creating multiple views
- `@State`
- Arrays
- Random numbers
- `ForEach`
- `LazyVGrid`

The biggest change for me was moving from Playgrounds to SwiftUI.

In a Playground, I usually used `print()` to see the result of my code. In SwiftUI, I started learning how to describe what should appear on the screen using different Views.

For my Week 3 homework, I created a multi-view SwiftUI app called **Random Bunny App**.

The first screen contains a button that navigates to a second screen called `PatternView`.

In `PatternView`, I created an array of visual elements:

```swift
let symbols = ["🐰", "🌸", "✨", "🥕"]
I then used a random number to choose an element from the array:

let randomIndex = Int.random(in: 0..<symbols.count)

A loop generates 16 random elements, and LazyVGrid displays them in a 4 × 4 pattern.

For example:

🐰   🌸   🐰   ✨
✨   🥕   🌸   🐰
🥕   🐰   ✨   🌸
🌸   🥕   🐰   ✨

I also added a Generate Again button so the user can create a new random pattern.

This project helped me connect the Swift fundamentals I practiced in the first two weeks, especially arrays, loops, functions, and random numbers, with SwiftUI.
