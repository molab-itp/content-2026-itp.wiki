what programming languages have you used? how much?
- html/css/js (still beginner)

what is your favorite mobile app and why?
- dooo0t ! such a cute way to edit your pics~

if you have a concept for a final project write a short description
- not sure yet!

---

# Week 03 — SwiftUI 1, Images

**Homework:** [Week03/TenPrintTiles](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week03/TenPrintTiles)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week03/emoji-screenshot.png" width="280">

## How I approached learning Swift fundamentals

Coming from html/css/js, the thing I keep bumping into is that Swift wants to know the
*type* of everything up front. In JS I can put anything in an array and move on. In
Swift the array has one type and the compiler tells me about it immediately.

What has actually worked for me so far:

- **Reading the teacher's sample code before writing my own.** Weeks 01 and 02 I started
  by opening the sample playground pages, running them, and changing one value at a time
  to see what moved. The playground showing results in the right-hand column made this
  fast — I could see what a line did without a print statement.
- **Building up from a sample rather than a blank file.** My Week02 ascii image page
  started as the teacher's `inter weave` page and turned into my own thing a few edits
  at a time.
- **Getting the loop and the array right on paper first.** Especially for the grid stuff
  — working out `row` and `col` from a single index is easier drawn than typed.

Still shaky on: optionals and when to use `!` vs `?`, closures (`{ $0.count }` syntax
still reads as magic to me), and knowing which type a SwiftUI modifier expects.

## Week 03 progress

This is the first week the work is a real Xcode app project instead of a playground,
which was its own adjustment.

**What I built:** a **My Emojis** screen — a grid of my most used emojis
(🥹😂🙂‍↔️🫶😊🥰🥲✋⚽️👵🏻🙃⚾️) that reshuffles into a new random arrangement every time you
tap the Shuffle button.

It works the way the teacher's 10Print example does: build an array of random elements
first, then draw the array. Every cell calls `randomElement()` on my emoji array, so
40 cells get filled from a list of 12 and the repeats fall wherever they fall.

```swift
let myEmojis = ["🥹", "😂", "🙂‍↔️", "🫶", "😊", "🥰",
                "🥲", "✋", "⚽️", "👵🏻", "🙃", "⚾️"]

func makeEmojis() -> [String] {
  var result: [String] = []
  for _ in 0..<(emojiCols * emojiRows) {
    result.append(myEmojis.randomElement()!)
  }
  return result
}
```

The array lives in `@State`, which is what makes Shuffle actually work — I learned that
a plain `var` changes the value but nothing on screen moves.

The grid itself is a nested `ForEach` — rows in a `VStack`, cells in an `HStack` — and
the screen sits in a `TabView` with `.tabItem { Label(...) }`, the multi view pattern
from [03-About-Me](https://github.com/molab-itp/03-About-Me).

**What I learned the most from:** I started this screen by copying a version that drew
SF Symbols, expecting to just swap the names out for emoji. That did not work.
`Image(systemName:)` only takes SF Symbol names — emoji are **text**, so the screen
needs `Text(emoji)` with a big font instead.

Two follow-on differences I did not expect. Emoji carry their own color, so
`.foregroundStyle()` does nothing to them, which means there is no color to randomize —
the only random choice left is which emoji goes in each cell. That actually made my code
*shorter* than the symbol version, because I did not need a struct to pair an emoji with
a color. Just an array of strings.

## Issues and errors

- Spent a while stuck because I opened the whole `00-molab-2026-jht` **folder** in Xcode
  instead of opening a `.playground` file directly. In folder mode the playgrounds show
  up in the sidebar but clicking them does nothing — no editor, no run button. A
  `.playground` is a bundle, not a file, so the folder browser can't open it. Plain
  `.swift` files in the same folder opened fine, which is what made it confusing.
- The `Image(systemName:)` vs `Text()` mixup above — the copied screen compiled fine but
  showed nothing useful until I understood emoji are text, not symbols.
- The simulator remembers which tab was selected between launches, so my screenshots kept
  coming out on the wrong tab. Deleting the app from the simulator resets it.

## AI use

Per the course AI policy: I used Claude Code to scaffold the Xcode project and the view
files, working from the teacher's samples. It also diagnosed the Xcode
folder-vs-playground problem above, and explained why emoji need `Text()` rather than
`Image(systemName:)`. I did not use AI on the Part 0 `TRY:` exercises. Each source file
names the sample its technique came from so I can walk through the code in class.
