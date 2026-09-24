what programming languages have you used? how much?
- html/css/js (still beginner)

what is your favorite mobile app and why?
- dooo0t ! such a cute way to edit your pics~

if you have a concept for a final project write a short description
- not sure yet!

---

# Week 03 — SwiftUI 1, Images

**Homework:** [Week03/TenPrintTiles](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week03/TenPrintTiles)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week03/tenprint-screenshot.png" width="280">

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

**What I built:** `TenPrintTiles`, a three tab SwiftUI app.

- **10 Print** — a grid of diagonal lines based on the teacher's `CanvasAnimView` in
  [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore). Each cell picks
  its direction with `Bool.random()` and its color with `randomElement()` on an array of
  colors. The whole picture is built into an array of tiles first, then drawn.
- **Symbols** — the same idea, but the random elements are SF Symbols instead of lines,
  using `Image(systemName:)` from
  [03-ImageUiDemo-1-symbols](https://github.com/molab-itp/03-ImageUiDemo-1-symbols).
- **My Emojis** — my own version. I copied the Symbols screen and filled it with my most
  used emojis (🥹😂🙂‍↔️🫶😊🥰🥲✋⚽️👵🏻🙃⚾️) shuffling randomly.
- **About** — a plain text tab explaining the others.

Making the emoji version is where I learned the most, because the copy did not just work.
`Image(systemName:)` only takes SF Symbol names — emoji are **text**, so that screen
needs `Text(emoji)` with a big font instead. Two follow-on differences I did not expect:
emoji carry their own color, so `.foregroundStyle()` does nothing to them and there is no
color to randomize — the only random choice left is which emoji goes in each cell. That
actually made the code shorter than the Symbols version, since I did not need the
`SymbolTile` struct at all, just an array of strings.

The multi view part is a `TabView` with `.tabItem { Label(...) }`, which I took from
[03-About-Me](https://github.com/molab-itp/03-About-Me).

**The main thing I changed from the sample:** the teacher's version animates, adding one
slash every tenth of a second with `TimelineView`, and keeps the paths in a global
`var paths: [PathData] = []` outside the struct. Mine builds the whole array at once and
keeps it in `@State` instead, so the Shuffle button can rebuild it and the view actually
redraws. That was the thing that made `@State` click for me — a plain `var` changes the
value but nothing on screen moves.

## Issues and errors

- Spent a while stuck because I opened the whole `00-molab-2026-jht` **folder** in Xcode
  instead of opening a `.playground` file directly. In folder mode the playgrounds show
  up in the sidebar but clicking them does nothing — no editor, no run button. A
  `.playground` is a bundle, not a file, so the folder browser can't open it. Plain
  `.swift` files in the same folder opened fine, which is what made it confusing.
- The simulator remembers which tab was selected between launches, so my screenshots kept
  coming out on the About tab. Deleting the app from the simulator resets it.
- [placeholder — add any build errors or SwiftUI compiler messages you hit]

**Hours spent:** [placeholder — roughly how long?]

## Questions

- When should state live in `@State` vs just a `let` constant outside the view? The
  teacher's sample uses globals for `loc` and `paths` — is that only okay because
  `TimelineView` is driving the redraw anyway?
- `Canvas` vs `UIGraphicsImageRenderer` — both came up this week. Is the rule just
  "Canvas if it's on screen, renderer if you need a saveable image file"?
- [placeholder — anything you want to ask in class]

## AI use

Per the course AI policy: I used Claude Code to scaffold the Xcode project and the three
view files, working from the teacher's samples. It also diagnosed the Xcode folder-vs-
playground problem above. I did not use AI on the Part 0 `TRY:` exercises. Each source
file names the sample its technique came from so I can walk through the code in class.
