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

---

# Week 04 — SwiftUI 2, Audio

**Homework:** [Week04/MinuteGarden](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week04/MinuteGarden)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week04/timer-screenshot.png" width="260"> <img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week04/sounds-screenshot.png" width="260">

Writing this up late, catching my wiki back up.

## Week 04 progress

**What I built:** **MinuteGarden**, a one minute timer. Press Start and a plant gets
added to the garden every 10 seconds while birds play underneath. At zero the birds stop
and a chime rings. Three tabs: Timer, Sounds, About.

It does both halves of the assignment — time (`Timer.publish` counting down, from
`CountDownTimerView`) and audio (`AVAudioPlayer`, from `PlayAudioView`). The Sounds tab
is honestly `PlayAudioView` with the names changed, which I would rather say out loud
than hide.

The garden is just one `String`. Adding a plant is:

```swift
garden = garden + plants.randomElement()!
```

and showing it is `Text(garden)`. No grid, no row and column arithmetic.

**What I learned the most from:** I built a bigger version first — `MinuteGardenPlus` —
with an `@Observable` class shared across pages with `.environment()`, a `Track` struct,
selectable ambience, and a `ProgressView` driven by `TimelineView(.animation)`. All
Week04 material, and it worked. I dropped it anyway, because it was much more machinery
than the assignment needed and I could not confidently explain every line of it. It is
still in git history at commit `5eed76a`.

The thing that decision taught me: `@State` only means each page owns its own stuff and
nothing is shared. So `TimerView` and `SoundsView` each have their own `player`, and if
you start the timer and then hit Play on the Sounds tab you get two sounds at once.
That bug *is* the explanation of what `@Observable` + `.environment` is for.

## Issues and errors

- `Bundle.main.path(...)!` force unwraps, so a **misspelled file name crashes the app**
  instead of printing an error. The sample does this too, but it was the first place I
  had to look when it died on Start.
- The timer ticks whether or not the countdown is running — `.onReceive` fires every
  second no matter what. Without `if isRunning && timeRemaining > 0` at the top of the
  block, the number goes negative.
- One `AVAudioPlayer` only holds one sound. Reassigning it for the chime drops the
  looping birds, so the birds have to be stopped **first** or it gets weird.
- `timeRemaining % 10 == 0` grows a plant at 50, 40, 30, 20, 10 **and** 0 — that is 6
  plants in a 60 second session, not 5. Zero counts.
- `#Preview` crashes with no explanation if a view reads something out of
  `@Environment` and the preview does not supply it. Not an issue in the version I kept,
  but it bit me repeatedly in `MinuteGardenPlus`.

**Hours:** `[fill in]`

## AI use

Used Claude Code to scaffold the project from the teacher's samples and to talk through
whether the `@Observable` version was worth keeping. Each file names the sample its
technique came from.

---

# Week 05 — Local Data 1, Sensors

**Homework:** [Week05/TurnBack](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week05/TurnBack)

`[screenshot - need to run it on my phone first]`

## Week 05 progress

**What I built:** **TurnBack**, a navigation app that runs on the gyroscope. Press Mark
while facing the way you came in, and the arrow keeps pointing back that way however you
turn. Three pages browsed from a list: **Heading**, **Level**, **About**.

The demo I incorporated is `@AppStorage`, from
[05-AppStorageDemo](https://github.com/molab-itp/05-AppStorageDemo). Four emoji buttons
📍 🏠 🚗 🥾 pick what the marked spot is called, and the pick survives relaunch.

**The thing I got wrong at the start:** I thought "gyroscope" meant I could build a
compass. It does not. The gyroscope only knows **how far the phone has spun since the
sensor started** — it has no idea where north is. North needs the magnetometer, which we
have not covered. So the arrow is relative to wherever I was standing when I pressed
Mark, and it has to be marked again every launch.

That turned into the most interesting decision in the app. I am saving the **label** with
`@AppStorage` but deliberately **not** saving the marked direction, even though saving a
`Double` would be one line. A bearing restored from yesterday would be meaningless,
because the sensor picks a brand new zero every time it starts. So: what *can* be saved
and what is *worth* saving are two different questions.

The maths is just subtraction. `detector.yaw` is how far the phone has spun, in radians;
subtract the yaw I saved when I pressed Mark, and turn the arrow by the difference with
`.rotationEffect` — the same trick the needle uses in `NeedleSeismometer`.

```swift
var turnAngle: Double {
  var diff = detector.yaw - markedYaw
  if diff > Double.pi { diff = diff - 2 * Double.pi }
  if diff < -Double.pi { diff = diff + 2 * Double.pi }
  return diff
}
```

Those two `if`s matter: yaw wraps around at `-pi` and `pi`, so without them the
difference can come out as more than half a turn and the arrow swings the wrong way
round.

**What I changed in the sample code.** `MotionDetector.swift`, `DoubleExtension.swift`,
`BubbleLevel.swift` and `OrientationDataView.swift` are copied from
[05-BubbleLevel](https://github.com/molab-itp/05-BubbleLevel). Two changes, both
commented in the files:

1. Added `yaw` to `MotionDetector` — the sample tracks roll, pitch and z acceleration,
   but not yaw, which is the one thing my app actually needs.
2. Took `start()` / `stop()` out of `LevelView`, because my page list starts and stops
   the detector for the whole app the way `SeismometerBrowser` does.

The bubble level earns its place rather than being decoration: yaw only reads true with
the phone held **flat**, face up. Tilt it upright and roll, pitch and yaw start mixing
into each other.

## Issues and errors

- **Nothing moves in the simulator.** There is no gyroscope in it, so `yaw` sits at 0 and
  the arrow never turns. Both class samples are listed under "Device Required" and now I
  know why. Layout can be checked in the simulator; behavior cannot.
- Leaving `start()` / `stop()` in `LevelView` as well as the page list killed the sensor
  every time I navigated back to the list. Start and stop belong in exactly one place.
- Tried to build straight to my phone and got **"The developer disk image could not be
  mounted on this device"** twice — I think because the phone was locked. Still to sort
  out: `[ ]` run it on the phone from Xcode.
- Still to verify on the phone: **which way the arrow turns.** I worked out the sign by
  reasoning about the phone lying face up, but that is the kind of thing you confirm by
  standing up and turning around, not on paper. If it tracks my turn instead of pointing
  back, it is a one character fix (flip the minus in `turnAngle`).

**Hours:** `[fill in]`

## Plans and questions

- Measure the **drift**. A gyroscope adds up rotation over time, so small errors
  accumulate. Mark a direction, walk a loop around the floor, come back to the same spot
  and see how far off the arrow is. That is a measurement, not a guess.
- Why does this app share one `MotionDetector` across pages when MinuteGarden
  deliberately gave each page its own player? I think two pages reading the same live
  sensor is exactly the case `@Observable` + `.environment` exists for — would like to
  check that reasoning in class.
- `MotionDetector` uses `Timer.scheduledTimer` and asks the sensor for its current value.
  Week04 used `Timer.publish(...).autoconnect()` with `.onReceive`. Both make something
  happen every so often — when is each the right one?

## AI use

Per the course AI policy: I used Claude Code to scaffold the Xcode project, copy in the
sample files, and write the Heading page. It is also what pushed back on my original
"compass" idea and explained that the gyroscope cannot find north, which changed the
whole concept. Every file names the sample its technique came from, and the sensor
reasoning is something I still need to confirm by walking around with the phone rather
than taking on faith.

---

# Week 06 — Local Data 2, Files

**Homework:** [Week06/TurnBack](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week06/TurnBack)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week06/mywalks-screenshot.png" width="260">

## Week 06 progress

**What I built:** TurnBack again, plus **My Walks**, a drift log saved as a **JSON file**
in the app's Documents folder. The saving option I picked is Codable + JSON, from
[06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON).

Last week I worked out that the marked direction is not worth saving, because the sensor
picks a new zero every launch. This week's answer to "so what *is* worth saving?" is
**how wrong the arrow gets**. Mark a direction, walk a loop, come back to the same spot,
face the way I marked, and tap **I'm back**. Whatever the arrow reads at that moment is
the gyroscope's drift. Each walk is saved with the place, the date, the minutes I was
gone and the degrees off.

The saving follows the sample's three pieces:

- `DriftEntry` — one walk, an `Identifiable, Codable` struct (the sample's `ItemModel`)
- `Model` — the list of entries; loads itself from the file and saves itself back
  (the sample's `Model` + `ModelJSON`, merged into one file)
- `Document` — an `@Observable` class shared with `.environment`, which saves after
  **every** change, so there is no Save button to forget

`SaveLoadJSON.swift` is copied from the sample unchanged. I use its generic
`saveJSON` / `loadJSON` without having written the `<T: Encodable>` part myself.

```swift
struct DriftEntry: Identifiable, Codable {
  var id = UUID()
  var emoji = ""
  var name = ""
  var date = Date()
  var minutes = 0.0
  var driftDegrees = 0.0
}
```

**UX pass.** I also redesigned both screens with a designer's eye:

- Renamed **Heading → Way Back** and **Drift Log → My Walks**: say what it's for, not
  which sensor it uses
- **One main action per step.** Before marking: pick the place, then one big *Mark this
  direction* button. While walking: the arrow and one big *I'm back - save walk*
  button. The place picker hides mid-walk
- **Touch targets:** every button is at least 44 pt tall (Apple's minimum), and the
  main buttons are 56 pt and full width in the thumb zone
- **Words, not raw numbers:** "12° to your right" instead of "+012°"
- **The answer first:** My Walks opens with the average drift in big type
- **Destructive actions are small and far away.** *Start over* sits well below
  *I'm back*, and *Clear all walks* needs two taps (done with just `@State`)

## Issues and errors

- **Every `#Preview` now needs `.environment(Document())`** as well as the
  detector — same crash-with-no-explanation as Weeks 04 and 05.
- The first launch prints `loadJSON NO file at filePath`. That's expected, not a bug:
  there is no file until the first save.
- **The simulator can test saving but not drift.** Every walk reads 0° because there's
  no gyroscope. The saving test is: save a walk, stop the app, run it again, and the walk
  should still be in the list. `[confirm I did this]`
- `[fill in anything else I hit]`

**Hours:** `[fill in]`

## Plans and questions

- **Run it on my phone and log real walks**, a short one and a long one. Does drift grow
  with **time** or with **how much I turn**?
  - Walk 1 (Oct 14, on my iPhone): **3° off** after a walk of under a minute. It works
    on the phone, saves, and shows up in My Walks.
  - Next: a longer walk to compare. `[fill in]`
- If I add a property to `DriftEntry` later, what happens to walks already saved in the
  old file? (I think they stop loading and the list comes up empty.)
- Why save after every change instead of when the app closes?
- **Final project direction:** turn TurnBack into a "find my car" app for underground
  garages, where GPS drops out. Save a photo of the level sign (Week 07 Photo), the level
  and a note, and later share the spot with someone (Weeks 09–10). Real GPS and compass
  would need Core Location, which we haven't covered.

## AI use

Per the course AI policy: I used Claude Code to brainstorm options for saving data, pick
the drift log idea (it came from my own Week 05 questions), scaffold the new files from
06-ImageEditDemoJSON, and do the UX review of both screens. Every file names the sample
its technique came from, and `Week06/CLAUDE.md` in my repo lists exactly what's new this
week so I can walk through it in class.

---

# Week 07 — Photo Media

**Homework:** [Week07/TurnBack](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week07/TurnBack)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week07/wayback-screenshot.png" width="260"> `[My Walks screenshot]`

## Week 07 progress

**Part 1:** the midterm checklist is at the top of my repo README.

**Part 2 - what I built:** TurnBack again, with a **photo of the spot** for each walk.

In Week 06 the weak step was "face the way you marked". By the time I got back I only
roughly remembered which way that was, so the drift number was partly my memory's fault.
Now I take a photo of the view before pressing Mark. It stays on screen while I walk,
and when I get back I line up with the photo before tapping *I'm back*. The photo is
saved with the walk and shows up in My Walks.

- **Choose** picks from the photo library with `PhotosPicker`, from
  [07-Instafilter](https://github.com/molab-itp/07-Instafilter) (just the picker, not
  the filters)
- **Take photo** opens the camera inside the app. `CameraPicker.swift` has the same shape
  as `PhotoPicker.swift` in [07-PhotoPickBlender](https://github.com/molab-itp/07-PhotoPickBlender)
  (`UIViewControllerRepresentable` + a `Coordinator`), with the camera swapped in for the
  library
- The photo is saved as a jpg in the Documents folder next to `driftlog.json`. The JSON
  only stores the file name

```swift
struct DriftEntry: Identifiable, Codable {
  var id = UUID()
  var emoji = ""
  var name = ""
  var date = Date()
  var minutes = 0.0
  var driftDegrees = 0.0
  var photoFile: String?
}
```

`photoFile` is **optional on purpose**. That answers my own Week 06 question: my old walks
have no `photoFile` in their JSON. A missing optional just loads as `nil`, but a missing
plain `String` would make the whole file fail to decode and the log would come up empty.

**UX pass, in four phases:**

1. **Polish:** a green accent color, an app icon, consistent corners, Level as a yes/no
   "Flat enough" check instead of raw radians, About rewritten left-aligned
2. **Way Back as steps:** **1 Photo · 2 Place · 3 Mark**, in the order you do them. While
   walking the arrow comes first, and tapping the photo opens it full screen to line up
   with. An orange "Hold the phone flat" warning shows when the phone tilts
3. **Tabs:** the app opens straight on Way Back, with tabs for Way Back / My Walks / About,
   instead of a menu where every page looked equally important
4. **My Walks:** tap a walk to see the big photo and which way the arrow was off, delete
   one walk, and compare average drift **with a photo vs without**

## Issues and errors

- **The camera needs a permission message** (`NSCameraUsageDescription`), or the app
  crashes the moment the camera opens. `PhotosPicker` doesn't need one
- `UIImagePickerController`'s delegate has to be an `NSObject`. The sample's PHPicker
  Coordinator doesn't, so copying the sample shape wasn't quite enough
- **Running the wrong project.** Week 06 and Week 07 are both called TurnBack with the same
  bundle id, so Xcode's recent list showed two "TurnBack"s and I ran the Week 06 one by
  mistake. It replaced the app on my phone with the old version. Fix: open
  `Week07/TurnBack/TurnBack.xcodeproj` directly
- `[fill in anything else I hit]`

**Hours:** `[fill in]`

## Plans and questions

- **Does a photo actually make the drift smaller?** My Walks now shows the two averages
  side by side. Results: `[fill in after a few walks with and without a photo]`
- Why save the photo as its own file instead of inside the JSON?
- **Part 3, final project research:** `[fill in - WWDC videos / sample code I looked at]`.
  My Week 06 idea was a "find my car" app for underground garages, where GPS drops out.
  Saving a photo of the level sign is now done. What's left is sharing the spot
  (Weeks 09–10) and real location, which would need Core Location
- Dream: what's possible only on the phone? `[fill in]`

## AI use

Per the course AI policy: I used Claude Code to read this week's samples, suggest using
the photo as the line-up reference, scaffold the photo and camera code from 07-Instafilter
and 07-PhotoPickBlender, and do a UX review that became the four-phase redesign. Every file
names the sample its technique came from, and `Week07/CLAUDE.md` in my repo lists what's
new this week. The one piece not from a sample is `@Environment(\.dismiss)`, which closes
the walk page after deleting.


---

# Week 08 — Video Media

**Homework:** [Week08/EmojiMirror](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week08/EmojiMirror)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week08/emojimirror-screenshot.png" width="260">

First run on my iPhone. It works: winking left gives blink L 0.92 and the 😉.

## Week 08 progress

**Part 1:** all my past assignments, Week01 to Week07, already have folders in my repo. The
midterm checklist now includes the HOS-Lobby profile photo, which is done.

**Part 2: what I built.** **EmojiMirror** shows the front camera live, with an emoji stuck
on my face that changes with my expression:

🙂 neutral · 😊 smile · 😉 wink · 😌 eyes closed · 😮 mouth open · 😂 smile with mouth open · 😛 tongue out

It's based on [07-FaceMeshUI](https://github.com/molab-itp/07-FaceMeshUI). That sample
runs ARKit face tracking, draws a cyan wireframe over the face and *tells* you in text
whether you're smiling or blinking. My twist is that the app *shows* it on the video
instead. I kept the wireframe and the panel, and put the emoji on the front of the face.

How it works:

- ARKit reports about 50 **blend shapes** for every frame, each a number from 0 to 1. The
  sample reads smile and blink. I added `jawOpen` and `tongueOut`
- `pickEmoji` is a plain chain of ifs where the first match wins, so **the order is the
  design**. Tongue out has to be checked before mouth open, because sticking your tongue
  out opens your mouth too

```swift
if tongueOut > 0.5 { return "😛" }
if smile > 0.5 && jawOpen > 0.3 { return "😂" }
if jawOpen > 0.3 { return "😮" }
if blinkLeft > 0.5 && blinkRight > 0.5 { return "😌" }
if blinkLeft > 0.5 || blinkRight > 0.5 { return "😉" }
if smile > 0.5 { return "😊" }
return "🙂"
```

- The emoji is drawn into a see-through picture with `UIGraphicsImageRenderer` and
  `NSAttributedString.draw(at:)`, the same as my Week02 ascii image page, minus the white
  fill
- The picture goes on a flat square (`SCNPlane`), which is added as a **child of the face
  node**. ARKit already moves and turns the face node with my head, so the emoji follows
  without any maths of my own
- The face updates 60 times a second, so the pictures are made once at the start and only
  swapped when the emoji actually changes
- The row of seven emoji at the bottom lights up the one showing, like the selected filter
  in [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder)

## Issues and errors

- **It only runs on an iPhone with Face ID.** In the simulator the screen is black and
  says "Face tracking not supported on this device"
- The sample code runs in two places at once. The `renderer` functions run on SceneKit's
  drawing thread (that's what `nonisolated` marks), and the screen updates on the main
  thread, which is why the sample wraps updates in `Task { @MainActor ... }`. My emoji
  choice is needed in both places, so `pickEmoji` is its own `nonisolated` function rather
  than living in `FaceTracker`
- The sample's project was made in **Xcode 27** and needs its build settings. I made my
  project from my Week07 one (I'm on Xcode 26) and copied over the two concurrency settings
  so the sample code compiles unchanged
- `[fill in anything I hit running it on my phone]`

**Hours:** `[fill in]`

## Plans and questions

- **Tune the thresholds on my phone.** 0.5 and 0.3 are guesses. Is 😂 easy to get, or does
  it need a huge laugh?
- **Is the 😉 the right way round?** From my first run, no. I winked my left eye (blink L 0.92),
  and on the mirrored camera view that eye is on the left of the screen. The emoji's closed eye
  is on the right. Fix idea: flip the emoji picture when only the left eye is closed
- **Record it.** 08-CameraRecorder saves filtered video to Photos, but it gets its frames
  from an `AVCaptureSession`. Here ARKit owns the front camera, so that code doesn't just
  drop in. How do you record an AR view?
- Could the emoji be my own pictures instead of system emoji, the way dooo0t does stickers?

## Final project research to date

- **Direction so far (Weeks 06–07):** turn TurnBack into a "find my car" app for underground
  garages, where GPS drops out. It would save a photo of the level sign (done in Week 07),
  the level and a note, then share the spot with someone (Weeks 09–10). Real location and a
  compass would need Core Location, which we haven't covered yet
- **What I learned from TurnBack so far:** the gyroscope drifts. First real walk: 3° off
  after under a minute. Whether a photo to line up with makes the drift smaller:
  `[fill in from My Walks]`
- **WWDC videos for a voice + AI direction:** record a voice note, turn it into text on the
  phone, then have AI pull out what matters. For the garage app: say "level 3, near the blue
  pillar by the elevator" instead of typing it
  - Record and store: [Enhance your app's audio recording capabilities](https://developer.apple.com/videos/play/wwdc2025/251/) (WWDC25).
    The class sample `06-Voice-Recorder` plus my Week06 Documents saving already covers the basics
  - Voice to text: [Bring advanced speech-to-text to your app with SpeechAnalyzer](https://developer.apple.com/videos/play/wwdc2025/277/) (WWDC25).
    What Notes and Voice Memos use. Works on saved recordings, stays on the phone. iOS 26
  - AI: [Meet the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/286/),
    [Code-along: Bring on-device AI to your app](https://developer.apple.com/videos/play/wwdc2025/259/) and
    [Deep dive into the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/301/) (WWDC25).
    Apple's on-device model, works offline. The deep dive shows getting an answer back as a struct
  - This year: [What's new in the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/241/) (WWDC26).
    Better model and image input, but **no audio input**, so it has to be record → SpeechAnalyzer → Foundation Models
  - Overview: [Discover machine learning & AI frameworks on Apple platforms](https://developer.apple.com/videos/play/wwdc2025/360/) (WWDC25)
  - To check: Foundation Models needs an Apple Intelligence phone (iPhone 15 Pro or newer). `[is mine?]`
  - Watched so far: `[fill in]`
- **Other direction from this week:** face tracking was a lot more fun than I expected.
  `[still the garage app, or something with faces?]`

## AI use

Per the course AI policy: I used Claude Code to read this week's samples, suggest the emoji
mask as my twist, and scaffold `EmojiMask.swift` and the changes to the sample files. Every
change is marked `Week08:` in the code so I can show what is the sample's and what is mine.
`Week08/CLAUDE.md` in my repo lists what's new this week.

---

# Week 09 — Multi User Experience 1

**Homework:** [Week09/SpotLobby](https://github.com/jackienamdesign/molab-2026-itp-jackie/tree/main/Week09/SpotLobby)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week09/spotlobby-match-screenshot.png" width="260"> <img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Week09/spotlobby-floor-screenshot.png" width="260">

In the simulator: Match with nothing checked sends me to the ER, and Floor counts my check in at the Shop.

## Final project proposal, first draft

**Concept: the phone app for my thesis.** My thesis is a small device you hold, press and talk
to when something happens with your health. It answers with light and asks one follow-up
question at a time. It never gives advice or a diagnosis. The goal is to help someone arrive at
a doctor's visit better prepared. My thesis notes already say that what people say goes to "a
separate app built later". For my final, I want to build the main functions and core screens of
that app, instead of waiting until spring.

Core screens:

1. **Talk:** hold to talk and save a note. The phone mic stands in for the device for now
2. **Sessions:** everything I've said, newest first
3. **Session detail:** what I said and the questions I was asked
4. **Visit prep:** what happened since my last visit, organized so I can go through it with my doctor
5. **Share:** a page I can show or print for the visit

Rules I'm keeping from the thesis:

- No advice and no diagnosis, only questions and organizing
- The fixed safety line stays: "If this feels like an emergency, please speak to a professional
  or someone nearby."
- Health notes stay on the phone. So this uses local saving from Weeks 05 to 06, **not** Firebase
- Mock content or my own voice only, no real patient information

Week by week:

| Week | Date | Goal |
| :--- | :--- | :--- |
| 11 | 11-12 | Talk, Sessions and Session detail with recording and local saving |
| 12 | 11-19 | Voice to text, so a session has a transcript |
| 13 | 12-03 | Visit prep and Share |
| 14 | 12-10 | Polish and present, showing the whole system one link at a time |

What I don't know yet:

- **How the device reaches the phone.** Wi-Fi or Bluetooth is still undecided in my thesis.
  Bluetooth needs Core Bluetooth, which isn't in this class. For the final I can start with the
  phone mic, the first step in the build order Tom Igoe suggested
- **Organizing the notes with AI.** My WWDC research points to SpeechAnalyzer and Foundation
  Models, which stay on the phone. That fits the privacy rule better than sending notes to
  Gemini, but Foundation Models needs an Apple Intelligence phone `[placeholder: assuming mine supports it, check in Settings]`
- **Who it's for.** Still open in my thesis. For now: adults with ongoing health issues who
  want to remember what happened between visits `[placeholder: my thesis audience isn't decided]`

Questions for class `[placeholder: swap in my own]`:

- Is it OK to start with the phone mic and connect the device later?
- What's the simplest way to save voice notes on the phone?
- Is five screens too many for four weeks?

## Week 09 progress

**What I built: SpotLobby.** I chose Option 2 and customized MoLobby for the ITP floor. You often get to the floor and every
good seat is taken, and you can't tell what's open until you walk it. Each area is good for
different things:

| Area | Good for | Tradeoff |
| :--- | :--- | :--- |
| Kitchen | Kitchen, close to the shop | Noisy, lots of foot traffic |
| Shop | 3D equipment, wood shop, soldering, soft lab | Often taken |
| ER | Open tables for working together, quieter | Separate from the shop, but you can walk over |
| Design Lab | Quiet, wide open seating | Very far from the shop |

**Match** asks four quick questions: are you in the mood to collaborate, do you need the shop,
do you have a group project, do you want solo time. **Floor** shows how many people are in each
area right now, and you tap I'm here or I left.

How it works:

- Checking in saves two new fields on my user document in Firestore: `zone` and `zoneDate`
- Saving uses the same `setData(values, merge: true)` as `updateUser` in the sample
- I didn't write any live update code. The sample's `addSnapshotListener` already sends every
  change to every phone, and the counts are worked out from that list
- `rankZones` is a chain of ifs where the first match wins, so **the order is the design**, like
  `pickEmoji` last week. It gives a list of areas, best first, and `pickZone` takes the first one
  with a free seat
- A check in expires after 3 hours, in case someone forgets to tap I left

Sign in and check in work in the simulator.

## Issues and errors

- **Sign In Anonymously did nothing at first.** The log showed `Code=17995`, "An error occurred
  when accessing the keychain". Firebase saves your sign in to the keychain, and my first build
  had code signing turned off to save disk space. Building with signing on fixed it
- `GoogleService-Info.plist` can't go in my public repo, so it's gitignored. To run this you
  need it from 98-MoGallery-Private
- Xcode needs several GB to build Firebase, and my disk filled up on the first build
- The seat numbers are guesses until I count them on the floor: Kitchen 12, Shop 10, ER 16,
  Design Lab 20 `[placeholder: count the real seats]`
- I haven't run it on my phone yet `[placeholder: add anything I hit when I do]`

**Hours:** `[fill in]`

## Plans and questions

- **"Good time to go" only means right now.** I want it to say when a good time is, but that
  needs check ins saved over days
- Only people who check in get counted, so it's only as accurate as how many people use it.
  Could something count people automatically?
- Should a check in expire after 3 hours, or should it end when you leave the floor?
  `[placeholder: swap in my own question]`

## AI use

Per the course AI policy: the floor concept and the questionnaire are mine. I used Claude Code
to read MoLobby and scaffold the changes, which are marked `Week09:` in the code so I can show
what is the sample's and what is mine. Claude also drafted this page from my notes and my thesis
documentation, and I `[placeholder: say what I reviewed and changed]`.

---

# Week 10 — Multi User Experience 2

**Homework:** [between-visits](https://github.com/jackienamdesign/between-visits) (private repo: the professor is invited, ask me for access)

## Final project proposal: Between Visits

**Pitch:** A voice notes app that collects the questions you think of between doctor visits and gives them back to you, in your own words, when the appointment starts.

People who see several doctors often forget the questions they had at home once they're in a short appointment. Between Visits lets you tap and say a question whenever it comes up. Gemini turns each note into a short question in your own words and files it under your next visit. Before the appointment you see your top three questions. In the room you go through them one at a time. Right after, you record a quick recap and get a list of next steps. The app marks words it isn't sure about and never adds advice.

This is the phone side of my thesis. The thesis device (a small object you press and talk to) comes later. For the final, the phone mic stands in for it.

**Who it's for:** an adult with a chronic illness who sees several specialists.

**What changed since my Week 09 draft**

- **The app is organized around the visit, not the recording.** A list of recordings is what Voice Memos already does. What matters is walking in with your questions ready and walking out knowing what's next
- **Gemini through Firebase instead of on-device AI.** My thesis uses Google tools, and Firebase is what we used in Weeks 09 to 10. For the final, everything sent is mock data. Whether real notes go to the cloud or stay on the phone is still a thesis question
- **The app starts from the class sample `06-Voice-Recorder`**, renamed to BetweenVisits

**Core screens**

1. **Next visit:** upcoming appointments with their question counts, and a big record button
2. **Capture:** tap to talk. Shows saved, sending, then which visit it was added to. You can change the visit with one tap
3. **Prep:** top three questions for a visit, which you can reorder. Each can play the original clip
4. **In the room:** one question at a time in large type. Tap "Asked" to move on
5. **Walk-out recap:** a 60 second recap in your own voice, turned into next steps. Questions you didn't get to carry over to the next visit

**Rules I'm keeping from the thesis**

- No advice and no diagnosis, only organizing what I said
- Medication names, doses and dates stay exactly as said and are marked "confirm"
- Words Gemini isn't sure about show as [?]
- The fixed safety line stays: "If this feels like an emergency, please speak to a professional or someone nearby."
- Mock scripts and classmates only, no real patient information. No recording of doctors

**Week by week**

| Week | Date | Goal | Test with 3 classmates |
| :--- | :--- | :--- | :--- |
| 11 | 11-12 | Data model, appointments, capture with status, first Gemini call returning structured notes. Paper wireframes, mock scripts | Paper prep slip vs. a raw list of notes in a 7 minute mock visit |
| 12 | 11-19 | Sort notes into visits, Prep, In the room, walk-out recap and next steps | Role play: one patient, one doctor, 7 minute timer. Do the [?] marks help trust? |
| 13 | 12-03 | Fixes from testing, onboarding, delete, accessibility pass, demo and backup video | First screen only: can someone new explain where their voice goes? |
| 14 | 12-10 | Present | |

**Out of scope for the final:** the thesis device, calendar sync, sharing, grouping notes by symptom, and chat with your notes.

## Feedback

Partner: `[fill in after pairing]`

Questions I asked:

1. Walk through the loop with me. Where would you stop using it?
2. If the app marked words it wasn't sure about with [?], would you trust it more or less?
3. Would you look for these notes by your next appointment or by date?

What I heard: `[fill in]`

## Progress

- Repo set up from the class sample `06-Voice-Recorder`, renamed to BetweenVisits. It builds in the simulator
- Picked the user, the scope and the week by week plan
- Thesis research so far: talks with a doctor, a hospital innovation team and two faculty members, plus ESP32 prototypes (not part of this final)

**Hours:** `[fill in]`

## Problems

- I haven't used Gemini through Firebase yet
- Speech to text may get medical words wrong. I'll test 10 mock scripts with real drug names and count the errors
- I can't test with real patients, so all testing is mock scripts and role play

## Plans and questions

- First Gemini call returning structured notes by the Nov 19 workshop
- Full loop working on one mock persona by the Dec 3 workshop
- Saving notes: a JSON file in Documents like Week 06, or something new? I'm starting with the Week 06 way
- Is a private repo with the professor and one classmate added OK for the final?
- Any advice on sending audio to Gemini with Firebase in Swift?

## AI use

Per the course AI policy: the concept, the user and the thesis research are mine. I used Claude Code as a design thinking partner to pressure test the scope, to set up the repo from the class sample, and to draft this page from my plan. `CLAUDE.md` in the repo lists what's new beyond class material so I can explain each part. I `[placeholder: say what I reviewed and changed]`.

# Weeks 11 to 14 · Final project: KinScribe

**Homework:** [KinScribe app](https://github.com/jackienamdesign/kinscribe-thesis/tree/claude/project-thread-1pyryq/app/ios) (private thesis repo: the professor is welcome to ask me for access) · [Final in my class repo](https://github.com/jackienamdesign/molab-2026-itp-jackie#final-weeks-11-to-14)

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/home.png" width="240"> <img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/visit.png" width="240">

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/notes.png" width="490">

Mockups of Home, Visit and Notes, with mock data. The SwiftUI screens follow them.

The SwiftUI app as it runs now (simulator, Dec 10):

<img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/app-home.png" width="200"> <img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/app-notes.png" width="200"> <img src="https://raw.githubusercontent.com/jackienamdesign/molab-2026-itp-jackie/main/Final/screens/app-visit.png" width="200">

## What changed since my Week 10 proposal

- **Between Visits became KinScribe, the phone app for my thesis.** In Week 10 I called it "the phone side of my thesis." Instead of a separate app, I built it as the thesis app itself. The `between-visits` repo stops at the class sample
- **Designed first, then built.** I tried three visual styles as HTML prototypes (a soft grey one, an e-ink one and a type-only one), picked the grey one, and then built it natively in SwiftUI
- **Who it's for got clearer:** an older adult who checks in with a small device at home, with family who want to know how they're doing. Big text, buttons 44 pt or bigger, and strong contrast
- **The AI only picks, it doesn't write questions.** Follow-ups come from a fixed question bank, so it can't make up questions or give advice
- **Apple speech first, Gemini as backup, Claude picks.** The phone writes down each answer with Apple's speech recognition. If that comes back empty, it tries Apple's server, then Gemini. Claude only reads the text to pick the next question
- **Recording the doctor.** In Week 10 I wrote "no recording of doctors." I changed this: the Visit page now has a Record button, but it asks you to check with the doctor first and the recording stays on the phone. I want feedback on this one

## What the app does

1. **Setup:** three steps. Text size, pair the pebble, then connect family by matching a 4-digit number the family member reads aloud
2. **Home:** what the pebble heard today comes first. "Pebble not nearby? Check in on your phone" is the backup. Then **Reminders today** (like a blood pressure pill at 8 AM) that you tap to check off, then the next visit
3. **Check in:** "How are you doing today?" and up to three follow-ups, one at a time in large type. Tap to start and stop each answer. A soft light rises from the bottom while you talk, and a round dot matrix shows while it writes the note. You can edit every answer before you save
4. **Notes:** a month calendar with a dot under each day that has notes, then what you said on the day you tap. A day with no notes shows the month at a glance instead (how many notes, how many days, what came up most). "Read by Mina" only shows inside a note
5. **Visit:** the summary laid out like the paper the doctor will read. An underlined Edit link leaves lines out. **Show Dr. Lee** opens it in big text with **Save as PDF**. **Record** records the visit and writes it down on the phone for you to check. While it records, your questions, notes and past visits stay on screen: tap a question to tick it off once you've asked it, and type your own notes in a box. Below the summary, **Past visits** opens what the doctor said last time
6. **Family and Settings:** two switches per person. Health numbers from apps are never shared with family

## What I used from class, and what's new

- From class: `TabView` (Weeks 03 to 04), remembering things with `UserDefaults` (Week 05), `Codable` JSON for saved notes (Week 06), `AVAudioRecorder` like the `06-Voice-Recorder` sample
- New to me: one `@Observable` store for the whole app, Apple's `Speech` framework, `URLSession` calls to an AI API with the key in a gitignored file, `ImageRenderer` + `ShareLink` to make and save a PDF, and XcodeGen to generate the Xcode project

## Progress

- Dec 6 to 8: HTML prototypes, three styles, then a design review of the whole flow
- Dec 9: native SwiftUI build, first on the simulator, then on my iPhone
- Dec 9 to 10: real check-in with the microphone and AI, then a redesign after using it myself (tap to start and stop, no live transcript, editable answers)
- Dec 10: new Home, a Notes calendar, and a new Visit page with Record
- Dec 10: check-in polish (a light that rises while you talk, the dot matrix while it writes). I tried a grey 3D star for the writing screen and went back to the dot matrix because I didn't like it
- Dec 10: mocked up six Home directions and picked the "Today card" one. Added a month overview to Notes
- Dec 10: mocked up four Visit directions (before/during/after, in the room, a summary to hand the doctor, since your last visit), all with a record button. I like the summary I can hand to Dr. Lee, with an underlined Edit
- Dec 10: built the recording screen around my own notes. While recording I can see my questions and tick them off, type my own notes, and look back at past visits. Added medication reminders to Home

**Hours:** `[fill in]`

## Problems

- My Gemini key returned errors for a while, then started working again with the same key. Now Gemini is a backup for writing answers down, and Claude picks the questions
- Xcode errors along the way: "developer disk image could not be mounted" (my phone's iOS is newer than my Xcode) and "CodeSign failed" (Xcode lost my signing team each time the project was regenerated; it's now saved in `project.yml`)
- A visit recording stops if the phone locks or you leave the app
- The newest Visit recording screen and reminders haven't been tested on my phone yet
- Reminders and past visits are mock data. There's no way to add your own reminders yet
- The API key sits on my phone. That's fine for me, but not for anyone else testing it

## Plans and questions

- Test Notes and Visit on my phone, then do a short test with classmates using mock scripts
- Move the AI calls behind a server (Firebase AI Logic) before anyone else uses it
- Is recording the doctor OK if the app asks first and keeps it on the phone?
- What's the simplest way to keep recording when the screen locks?
- Which Visit direction works best in the room: a question list to tick off, or a summary I hand to the doctor?
- Who should set the reminders: the person, their family, or what the doctor said in a recorded visit? And should family see if a pill was checked off, or is that too close to monitoring?

## AI use

Per the course AI policy: the concept, the audience, the design and every design decision are mine (the screens above went through several rounds of mockups before I picked one). I used Claude Code to write most of the SwiftUI from my designs and to explain errors when the build failed. I built and ran it on my own phone to try each round. `[placeholder: say what I reviewed and changed by hand]`
