This is my wiki page for this class!!

## Week 01

## Links

**My playground:** [`Garden.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week01/Garden.playground)
- [garden page](<https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week01/Garden.playground/Pages/garden.xcplaygroundpage/Contents.swift>): my random plant emoji garden
- [generative random page](<https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week01/Garden.playground/Pages/generative random.xcplaygroundpage/Contents.swift>): sample code copied from the class repo

**Week02:** [`NYCSkyline.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week02/NYCSkyline.playground): ascii New York skyline at night

**Class repos I cloned:**
- [01-Javascript-to-Swift](https://github.com/molab-itp/01-Javascript-to-Swift)
- [01-Playground](https://github.com/molab-itp/01-Playground)

**Course:** [content-2025-09](https://github.com/molab-itp/content-2025-09)

## What programming languages have you used? How much?

- **JavaScript / TypeScript** — a lot. Most of what I build is in JS/TS: React + Vite prototypes, my portfolio site, and creative-coding projects (hand tracking with MediaPipe, sound with Tone.js).
- **HTML / CSS** — a lot. Single-page interactive sites and UI prototypes.
- **Python** — some.
- **Swift** — brand new as of this week (see [`Garden.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week01/Garden.playground)).

## What is your favorite mobile app and why?

My favorite app is **Apple Notes**. It's not the flashiest app on my phone, but it's the one I open most often and rely on the most, and I think that says a lot about how well it's designed.

What I appreciate most is how well structured it is without feeling rigid. Opening a new note is fast and there's barely anything in the way, so it's easy to get a thought down before I lose it. At the same time, there's enough organization underneath (folders, checklists, headings) that my notes don't turn into a mess, even though I add to them constantly. It feels simple on the surface but has a lot of depth when I need it.

I also love that it syncs across my laptop and my phone. I can start a note on my phone while I'm out, then open it on my laptop later and keep working. Because of that it doesn't feel tied to one device. It's always there, wherever I am.

The range of things I use it for is probably the best proof that it works. I use it for to-do lists, random ideas, things I notice during the day, and a lot of half-formed thoughts I want to come back to. One tool handles all of those without making me decide ahead of time what kind of thing I'm writing. As a designer, I find that kind of flexible, low-friction experience really inspiring, and it's something I'd like to bring into the apps I make.

## Final project concept

I don't have a set concept yet, and I'd like to keep exploring before I commit. There are two directions I keep coming back to.

**A social app.** I'm interested in how apps shape the way people connect, share, and show up for each other. A lot of social platforms today are built around feeds and constant engagement, and I'm curious what a social experience could look like if it were designed around a more specific, intentional way of being together. I don't know yet what that would center on, but I'd like to find a small, focused interaction that feels meaningful rather than endless.

**Making niche health information more accessible.** I've become really interested in the smaller, more overlooked corners of health, where good information exists but is hard to find, hard to understand, or scattered across sources that aren't built for everyday people. I'd like to explore how a mobile app could make that information clearer and more approachable, so people feel more informed and in control of their own health instead of overwhelmed by it.

These two ideas might come together, for example as a health-focused experience with a social or community element. They might also stay separate. Either way, I'm open to letting the class, the tools, and what I learn about building for iOS shape where the project ends up.

## Week 02

## Links

**My playground:** [`NYCSkyline.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week02/NYCSkyline.playground), an ascii New York skyline at night ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week02/README.md))

**Class repo:** [02-Ascii-Play](https://github.com/molab-itp/02-Ascii-Play)

## Progress

- Built an ascii New York skyline at night, with stars, a crescent moon, and shooting stars, using the techniques from 02-Ascii-Play.
- Each piece of art is a text file in `Resources` (`sky`, `empire`, `chrysler`, `tall`, `short`).
- `load()` reads a file and splits it into lines, `combine()` glues two pieces side by side, line by line, and a for-loop glues all the buildings into one skyline.
- Open it in Xcode and press **Cmd-Shift-Y** to see the output in the console.

## Week 03

## Links

**My project:** [`MoodPrint`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week03/MoodPrint), a multi-view SwiftUI app that draws a 10print pattern based on your mood ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week03/README.md))

**Class repo:** [03-Canvas-Explore](https://github.com/molab-itp/03-Canvas-Explore)

## Progress

- Read through `CanvasAnimView.swift` in 03-Canvas-Explore to understand how 10print works in `Canvas`: each cell gets a diagonal line going one of two ways, chosen with `Bool.random()`.
- Wanted the randomness to *mean* something, so a mood controls the rules: color palette, line thickness, and how likely a slash is to lean forward.
- Built 3 views: a mood list, the pattern, and an about page, connected with `NavigationStack`.
- Stored the pattern in an array of `Tile`s inside `@State`, so it only changes when I tap **Shuffle** (not every time the view redraws).

## Questions

- The class example uses global variables and `TimelineView` to add one slash at a time. What's the best way to animate the drawing without globals?
- How would I save a pattern I like (as an image, or as a seed) to look at later?
- Could each mood also have a sound, like a soft tone for Calm and a sharp click for Anxious, as each tile is drawn?

## Week 04

## Links

**My project:** [`Breathe`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week04/Breathe), a two-page SwiftUI breathing guide that uses a timer and audio playback ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week04/README.md))

**Class repo:** [04-Audio-State-Demo](https://github.com/molab-itp/04-Audio-State-Demo)

## Weekly summary

- **Week 01:** [`Garden.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week01/Garden.playground), a random emoji garden. First Swift code.
- **Week 02:** [`NYCSkyline.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week02/NYCSkyline.playground), an ascii New York skyline built by loading text files and combining them line by line.
- **Week 03:** [`MoodPrint`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week03/MoodPrint), a multi-view SwiftUI 10print where your mood picks the colors, line thickness and slant.
- **Week 04:** [`Breathe`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week04/Breathe), a breathing guide where time and sound lead you through each breath.

## Progress

- Read through `CountDownTimerView` and `PlayAudioView` in 04-Audio-State-Demo to learn `Timer.publish` and `AVAudioPlayer`.
- Wanted sound to *guide* the user, not decorate. Each phase has its own tone: rising for in, falling for out, and a bell for hold. You can follow it with your eyes closed.
- Stored each pattern as an array of `Phase`s (name, seconds, sound, circle size). The timer counts down, then moves to the next phase and wraps back around.
- Animated the circle with `.animation(.easeInOut(duration: phase.seconds))`, so it takes the whole phase to grow or shrink.
- Generated my own `.wav` tones with a short Python script instead of downloading clips.

## Questions

- `Timer.publish` ticks every second. Would `TimelineView` give a smoother countdown, and when should I use one or the other?
- How do I keep the sound playing when the phone is on silent or the screen locks (`AVAudioSession`)?
- Could the app listen to your actual breathing with the microphone instead of only guiding it?

## Week 05

## Links

**My project:** [`BasicNav`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week05/BasicNav), one app with a navigation list that holds the class demos ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week05/README.md))

**Class repos:**
- [03-ImageUiDemo-1-symbols](https://github.com/molab-itp/03-ImageUiDemo-1-symbols) (Page1–Page9)
- [03-UIGraphics-View](https://github.com/molab-itp/03-UIGraphics-View)
- [04-Audio-State-Demo](https://github.com/molab-itp/04-Audio-State-Demo) (PlayAudioView)
- [05-AppStorageDemo](https://github.com/molab-itp/05-AppStorageDemo) (Check-in page)

## Weekly summary

- **Week 01:** [`Garden.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week01/Garden.playground), a random emoji garden. First Swift code.
- **Week 02:** [`NYCSkyline.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week02/NYCSkyline.playground), an ascii New York skyline from text files.
- **Week 03:** [`MoodPrint`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week03/MoodPrint), a multi-view SwiftUI 10print where your mood picks the colors, line thickness and slant.
- **Week 04:** [`Breathe`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week04/Breathe), a breathing guide that uses a timer and sound.
- **Week 05:** [`BasicNav`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week05/BasicNav), the class demos gathered behind one navigation list, plus a Check-in page saved with `@AppStorage`.

## Progress

- Copied Page1–Page9 from 03-ImageUiDemo-1-symbols and made `Page9` the app's first screen.
- Added the `UIGraphicsImageRenderer` demo and renamed its `ContentView` to `UIGraphicsView`, since an app can only have one struct with each name.
- Added `PlayAudioView` and its three `.m4a` files. The files have to be inside the app's folder or `loadBundleAudio` can't find them.
- Part 2: added a Check-in page from 05-AppStorageDemo. It remembers your name, your last feeling, and how many times you've visited, even after the app quits.
- `@AppStorage` only takes simple types (String, Int, Double, Bool...), so the last visit time is saved as a `Double` and turned back into a `Date` to show it.
- Noticed the "My Shapes" title never showed. `.navigationTitle` was outside the `NavigationView`, and moving it onto the `List` fixed it.

## Plans

- Week06: try the Router from 06-Router instead of `NavigationView`, and save a list of things (not just single values) as JSON.

## Questions

- `NavigationView` is deprecated. When should I switch to `NavigationStack`, and what changes?
- `PlayAudioView` uses `Bundle.main.path(...)!`, which crashes if a file is missing. What's a safer way to load sounds?
- `@AppStorage` keys are just strings. If two views spell the key differently, they quietly stop sharing. Is there a safer pattern?
- What's the difference between drawing with `UIGraphicsImageRenderer` (UIKit) and with SwiftUI's `Canvas` (Week03)?

## Week 06

## Links

**My project:** [`MoodJournal`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week06/MoodJournal), a mood log with Router navigation that saves as JSON ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week06/README.md))

**Class repos:**
- [06-Router](https://github.com/molab-itp/06-Router) (`@Observable` `PageModel` instead of `NavigationView`)
- [06-ImageEditDemoJSON](https://github.com/molab-itp/06-ImageEditDemoJSON) (`SaveLoadJSON.swift`)

## Weekly summary

- **Week 01:** [`Garden.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week01/Garden.playground), a random emoji garden. First Swift code.
- **Week 02:** [`NYCSkyline.playground`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week02/NYCSkyline.playground), an ascii New York skyline from text files.
- **Week 03:** [`MoodPrint`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week03/MoodPrint), a multi-view SwiftUI 10print where your mood picks the colors, line thickness and slant.
- **Week 04:** [`Breathe`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week04/Breathe), a breathing guide that uses a timer and sound.
- **Week 05:** [`BasicNav`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week05/BasicNav), the class demos behind one navigation list, plus a Check-in page saved with `@AppStorage`.
- **Week 06:** [`MoodJournal`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week06/MoodJournal), MoodPrint's moods kept over time: Router navigation, and every entry saved to a JSON file.

## Progress

- Built a three-page app (Today, Journal, Pattern) where a `switch` on `pageModel.pageTag` replaces `NavigationView`.
- The router isn't just for the bottom bar. Saving on Today sets `pageTag = .journal`, so the app moves you to where your entry appears.
- Saved a whole list (`[Entry]`) to `journal.json` with the generic `saveJSON` / `loadJSON` from class. Last week's `@AppStorage` was only good for single small values.
- Made dates save as ISO 8601 text, so the JSON file is readable when I open it in Terminal.

## Problems

- MoodPrint's `Mood` struct couldn't be saved, because `Color` isn't `Codable`. I rewrote it as an enum with a `String` raw value, and the emoji and color became computed properties.
- On first launch there's no `journal.json`, so `loadJSON` throws. `Journal.init` catches that and starts empty, instead of crashing like the class version's `fatalError`.

## Plans

- Use `PatternView` to draw MoodPrint's 10print from the saved entries, so the pattern is made from your real week.
- Add a soft sound per mood (like Breathe's tones) when you save.

## Questions

- Saving the whole file on every change is simple. When does it get too slow, and is that when SwiftData is worth it?
- With the router, the system back-swipe gesture is gone. How do apps that use this pattern handle going "back"?

## Week 07

## Links

**My project:** [`PhotoBooth`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week07/PhotoBooth), a one-screen SwiftUI photo booth: choose a photo and try three funny Core Image filters ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week07/README.md))

**Class repo:** [07-Instafilter](https://github.com/molab-itp/07-Instafilter) was a learning reference for PhotosUI and Core Image, not copied as an app.

## Progress

- `PhotosPicker` asks for one image; then a menu switches between Original, Comic, Pixelated, and Bulge. Original is the unfiltered (resized) preview; Bulge balloons the middle of the photo outward.
- Each filter starts from the same upright preview, drawn with `UIGraphicsImageRenderer` at most 1200 pixels on the longest side, so effects don't pile up. Changing photos cancels the previous load so the latest selection wins.
- Drafted with AI help (OpenAI Codex) and merged into `main` on Nov 6 ([PR #4](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/4)).

## Problems

- The app was assembled without Xcode, so it has not been compiled, run in the simulator, or tested on a device yet.
- The simulator Photos library starts empty, so the picker has nothing to show until you drag a photo into the simulator window.

## Plans

- Open `PhotoBooth/PhotoBooth.xcodeproj` on my Mac, press Cmd-R, and try a photo in the simulator and on my iPhone.

## AI prompts

**1. Friday, Nov 6, 2026 (morning).** Tool: **Codex** (via the Claude + Codex Connector). Brief written by the **molab assistant**.

- **Prompt (summary):** Build a beginner-friendly SwiftUI photo booth in a new branch and PR: PhotosUI to choose a photo, three funny Core Image filters plus Original, plain UI, comments, a Week07 README with idea / run instructions / walkthrough / limitations / attribution. Match Weeks 03–06 style. Use the [Week 07 spec](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/07_photo.md) and [07-Instafilter](https://github.com/molab-itp/07-Instafilter) as a learning reference, not a copy. Don't invent tests or merge the PR. A short follow-up told Codex to use the local CLI (not CloudAgent). Full text is in the repo [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).
- **Produced:** [`PhotoBooth`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week07/PhotoBooth) and [`Week07/README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week07/README.md), committed 9:57 AM ET, [PR #4](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/4) (later merged).

## Week 08

## Links

**My project:** [`VideoBooth`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week08/VideoBooth), pick a short video and play it on a loop with funny Core Image effects ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week08/README.md))

**Class repos:**
- [08-FilterTheWorld](https://github.com/molab-itp/08-FilterTheWorld) (Core Image filters; VideoBooth uses them on frames of a chosen clip instead of the live camera)
- [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) (playback with `AVPlayer` / `VideoPlayer`; recording skipped to keep it simple)

## Progress

- Built a one-screen video booth, the moving-picture companion to PhotoBooth. `PhotosPicker` with `matching: .videos` picks a clip (no photo-library permission).
- The clip plays on a loop, and an effect row switches between Original, Comic, Noir, Thermal, X-Ray, and Invert. An `AVVideoComposition` runs a `CIFilter` on every frame before it's shown, which is what makes the live effect switch work. It does not save or export a new file.
- Drafted with AI help (Claude) and merged into `main` on Nov 6 ([PR #5](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/5)).

## Problems

- Assembled without Xcode, so it has not been compiled, run in the simulator, or tested on a device yet.
- The simulator Photos library starts empty, so you have to drag a `.mov`/`.mp4` onto the simulator window before there's a clip to pick. On a real iPhone, your own videos are already there.

## Plans

- Open `VideoBooth/VideoBooth.xcodeproj` on my Mac, press Cmd-R, and try a short clip in the simulator and on my iPhone.

## AI prompts

**1. Friday, Nov 6, 2026 (morning).** Tool: **Claude** (Claude Code, via the Claude + Codex Connector). Brief written by the **molab assistant**.

- **Prompt (summary):** In parallel with Week 07, build a beginner-friendly video manipulation app on branch `week08-video-app-claude`: a video-booth companion (pick a short clip, funny visual effects), plain UI, comments, Week08 README with idea / honest run instructions / limitations / attribution. Learn from [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) and [08-FilterTheWorld](https://github.com/molab-itp/08-FilterTheWorld); don't copy them. Don't invent tests or merge. Full text is in the repo [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).
- **Produced:** [`VideoBooth`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week08/VideoBooth) and [`Week08/README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week08/README.md), committed 9:57 AM ET, [PR #5](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/5) (later merged).

## Week 09

## Links

**Proposal draft:** [`proposal.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week09/proposal.md) (main idea: **Date Dice**, plus other concepts)

**Firebase Option 1:** [`MakeItSo`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week09/MakeItSo), a reminders list synced with Cloud Firestore ([README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week09/README.md))

**References:** Peter Friese's [MakeItSo tutorial](https://peterfriese.github.io/MakeItSo/tutorials/makeitso/) chapters 1–4; class copy [09-MakeItSo](https://github.com/molab-itp/09-MakeItSo).

## Progress

- First draft of my final project proposal, assembled from my idea list. The pick for now is **Date Dice**: two people each roll dice on their own phone to plan a date *and* get a "go find" prompt, then each add a photo and a song (plus a short note), and it all builds a shared timeline of their dates. Music Timeline and my other ideas stay on the list.
- Firebase Option 1: a simplified MakeItSo reminders app. Data lives in Cloud Firestore; a snapshot listener updates the list when anything changes, which is the multi-user part. Written with AI assistance.

## Problems

- No `GoogleService-Info.plist` is committed (it's gitignored on purpose). I still need to add my own Firebase config before the app will show data; without it, MakeItSo only shows a "not set up" message.
- Assembled without Xcode, so MakeItSo has not been compiled, run, or connected to a Firebase project yet.

## Plans

- The Week 10 proposal and week-by-week plan are in [`Week10/README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week10/README.md). Week 11 starts with designs in Figma, then the offline dice and a local timeline. Week 12 adds the Firebase room and the shared photos and songs.

## Questions

- Is this for couples only, or for friends too?

## AI prompts

**1. Wednesday, Nov 11, 2026.** Tool: **molab assistant**. Triggered by Cathy's message (quoted under [AI prompt log — course planning](#ai-prompt-log--course-planning)): "i want u to do all the missing assignments that i have and push them to github to my molab repo when its done."

- **Prompt:** The assistant's plan, stated in this chat the same morning: Weeks 09–13 were still missing; Week 09 would be a proposal draft from Cathy's idea list plus a small Firebase app; Week 10 would be the final proposal and a week-by-week plan for Music Timeline; Weeks 11–13 would build the app in steps with docs; then push to her molab repo. Course spec: [Week 09 homework](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/09_multi.md#homework-week09). No separate brief file was found; the same wording is in the repo [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).
- **Produced:** [`proposal.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week09/proposal.md) (Music Timeline plus other ideas) and [`MakeItSo`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week09/MakeItSo), committed 9:54 AM ET.

## Week 10

## Links

**Proposal + week-by-week plan:** [`README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week10/README.md)

Earlier draft with other ideas: [`Week09/proposal.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week09/proposal.md).

## Progress

- Writing the final **Date Dice** proposal and a week-by-week plan. Two people each roll dice on their own phone to plan a date *and* get a "go find" prompt (like a color walk), then each add a photo, a song, and a short note. Those collect into a shared timeline of their dates.
- Multi-user: a shared Firebase room, rolls sync on both phones, and both people add photos and songs to the shared timeline. The must-have core stays on the phone as JSON, so it works with no account.

## Plans

- Week 11: start in Figma (dice screen, roll result, add photo/song, timeline), then build the offline core from those designs (dice + local timeline).
- Week 12: Firebase room sync and shared photos and songs.
- Week 13: polish and docs. Week 14: present on Dec 10.

## AI prompts

**1. Wednesday, Nov 11, 2026.** Tool: **molab assistant**. Same request and plan as Week 09.

- **Prompt:** Same as Week 09 — the Week 10 part was a final project proposal and week-by-week plan for Music Timeline. Course spec: [Week 10 homework](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/10_multi.md#homework-week10). No separate brief file was found; the same wording is in the repo [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).
- **Produced:** [`Week10/README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week10/README.md), committed 9:54 AM ET.

**2. Wednesday, Nov 11, 2026, about 10:21 PM ET.** Tool: **molab assistant**.

- **Prompt:** "For the project, can we just call it Date Dice? and then I think at one point he asked for a week by week plan, so obviously week 10 is like the proposal and plan. Week 11. Would be all that. I think at some point I want to say like start at Figma and like we can explain that. Basically I realize for aesthetics, vibe coding is easier when you design first and then push that to the agent to code. So that's probably like around the timeline. For all of that and stuff, but yeah, just add a Figma section and yeah. And then I guess like, because it's week 11, we can just do that assignment after. But once you make those edits, just push it and yeah, so that way it's submitted."
- **Produced:** Date Dice proposal + plan.

## Week 11

## Links

**How I track the project:** all iPhone code lives in [creative-tools / ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone) on the branch `claude/vibrant-pasteur-hbap0m`. The default `main` branch does not contain `ai-companion/` yet, so links target that branch.

**This week's write-up:** [`README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week11/README.md)

**Scope:** [`SCOPE.md`](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/SCOPE.md)

Homework: [Week 11](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/11_proposal.md#homework-week11).

## Progress

- I'm changing the final project. Weeks 09 and 10 stay as the **Date Dice** proposal, but the app I'm building now is **Derby for iPhone**, a view-only SwiftUI companion to Derby for Mac. I'm making Derby for two classes: Web Tools for Creative Work (Mac app, Tuesday, Dec 8) and MoLab (iPhone app, Thursday, Dec 10), so it stays one product.
- I'll track the work in the Derby repo on the branch above, and keep thin week folders in this MoLab repo that link to it.
- This write-up is a catch-up, written Thursday, Dec 3, 2026. Week 11 was due Nov 12 and was not turned in then.

## Problems

- One project for two classes, and this class wants a clear week-by-week record. The code stays in one repo so the two classes don't get two copies that drift apart.
- The iPhone app was not started in Week 11. The first SwiftUI mockup was committed on Dec 3; that's in [Week 12](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week12).

## Plans

- Week 12: first SwiftUI mockup (tracks, one track, receipt) with made-up data, demoed live from Xcode. See [`Week12`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week12).
- Week 13: pairing, relay, and ntfy buzz in the Swift app (planned for Dec 8–9, after the Mac final), plus docs and presentation prep for Dec 10.

## AI prompts

**1. Thursday, Dec 3, 2026.** Tool: **molab assistant**.

- **Prompt:**
> basically for this class were dropping date dice and doing derby as an app instead here is the link https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone but for this class specifically how shoudl we strucutre it to redo the assignemnts for each week since what weve missed (the last week we turned in shouldve been week 12) can u help me catch yp and start with week 12's repo. i find this complicated bc im working on this project for 2 classes and this class has a realyl clear way of doing assignment by week so wahts the most smooth way to do this posisbke. also do u know the context of switching to derby mobile app if not catch up with @Finals PM (agent id: 1bda3753-a2c8-47a2-91d7-0c67796c77a7) to get the context and @Claude + Codex Connector (agent id: e0f5bfb7-ad42-4bd2-b932-c7de2dcfda4a) can ask my claude agents who are working on the project to tell u about progess and things liek that and functionality and how the app on phone will work rather than desktop
- **Produced:** A plan to keep Weeks 09–10 as Date Dice, track the iPhone app in the Derby repo (branch path above), and catch up Weeks 11 and 12 with thin folders in the MoLab repo. This Week 11 write-up is the pivot and plan; Week 12 is the mockup, run live from Xcode.

**2. Thursday, Dec 3, 2026.** Cathy approved catching up both Week 11 and Week 12 together and pushing them.

- **Produced:** [Week 11 folder](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week11), plus [Week 12](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week12).

## Week 12

## Links

**Live demo (Xcode):** [Derby.xcodeproj](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone/Derby.xcodeproj) in [creative-tools / ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone) on branch `claude/vibrant-pasteur-hbap0m`, commit [ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72). The default `main` branch does not contain `ai-companion/` yet. How to clone, open, and run it in Xcode is in the [Week 12 README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week12/README.md#how-to-open-and-run-the-live-demo-in-xcode).

**This week's write-up:** [`README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week12/README.md)

Homework: [Week 12](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/12_workshop.md#homework-week12).

## Progress

- First SwiftUI mockup of **Derby for iPhone**, committed Thursday, Dec 3, 2026, 1:42 PM ET ([ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72)): three screens (Tracks, one track, receipt), made-up "gig poster" sample data, view-only. The horse drawing and fonts match the Mac app. Screenshots are in [`screenshots/`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week12/screenshots).
- For the class demo, I'll open that Xcode project and tap through Tracks → Track Detail → Receipt live. Run steps are in the [Week 12 README](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week12/README.md#how-to-open-and-run-the-live-demo-in-xcode).
- This write-up is a catch-up, written Thursday, Dec 3, 2026. Week 12 was due Nov 19 and was not turned in then. The mockup itself was also committed on Dec 3, not in November.

## Problems

- The SwiftUI mockup still uses hardcoded sample data. It is not paired to a Mac, and there is no live relay or ntfy buzz yet.
- This write-up was assembled without building the Xcode project here.
- The app still needs to be testable by another person by Dec 10 (Week 13 homework).

## Plans

- Week 13 / Dec 8–9, after the Mac final: pairing, the relay, and the ntfy buzz in the Swift app, plus docs and presentation prep for Dec 10.

## AI prompts

**1. Thursday, Dec 3, 2026.** Tool: **molab assistant**. Same request as Week 11 — drop Date Dice, use Derby as the MoLab final, and catch up the missed weekly assignments (the last week turned in should have been Week 12), starting with Week 12's repo. Full text is in [Week 11](#week-11) and the repo [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).

- **Produced:** The [Week 12 folder](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week12) (SwiftUI mockup write-up, screenshots, and links to the phone repo).

**2. Thursday, Dec 3, 2026.** Cathy approved catching up both Week 11 and Week 12 together and pushing them.

- **Produced:** The Week 11 and Week 12 catch-up folders.

**3. Thursday, Dec 3, 2026.** Tool: **molab assistant**.

- **Prompt:**
> can we just link the xcode link and how to open it and run it for the demo so i can live show them
- **Produced:** Removed the HTML web demo. The Week 12 README now links to [`Derby.xcodeproj`](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone/Derby.xcodeproj) and has steps to clone, open, and run it in Xcode.

## Week 13

## Links

**Derby for iPhone code (final version):** [creative-tools / ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/derby-phone-mac/ai-companion/phone) on branch `claude/derby-phone-mac`.

**Copy in this repo:** [`Week13/DerbyPhone`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week13/DerbyPhone)

**This week's write-up:** [`README.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week13/README.md)

**Design process and layouts:** [`PROCESS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week13/PROCESS.md), including [the three layouts compared](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week13/PROCESS.md#8--see-the-layouts-before-choosing) and [the mix of 2 and 3](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week13/PROCESS.md#9--a-mix-of-2-and-3). Pictures: [`process/`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/tree/main/Week13/process)

## AI prompt log — course planning

Cathy's own messages in this molab bot chat (verbatim). Tool for all of these: **molab assistant**. The full log, including the Week 07 and Week 08 coding briefs, is in the repo: [`AI-PROMPTS.md`](https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/AI-PROMPTS.md).

**1. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> now?
- **Produced:** Status check that [PR #5](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/5) (VideoBooth) had been merged.

**2. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> So those assignments are complete?
- **Produced:** Status that Weeks 01–08 were on GitHub, Weeks 07–08 had not been built in Xcode yet, and Weeks 09–10 were not written yet.

**3. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> Can it go into my photos and videos in the r device
- **Produced:** Explanation that PhotoBooth and VideoBooth use the system Photos picker on a real iPhone.

**4. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> i want u to do all the missing assignments that i have and push them to github to my molab repo when its done
- **Produced:** Started Weeks 09–10 (and later week folders) in the repo; see Week 09 and Week 10 above.

**5. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> Wait what week are we on rn
- **Produced:** Answer that it was Week 10 (class met Nov 5; Week 11 was Nov 12).

**6. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> So all the assignments up to this week are done? Can you check that they’ve been pushed to GitHub and then also that they work. Lastly can u check on my midterm checklist and see what’s missing
- **Produced:** Confirmed Weeks 01–08 were on `main`; Weeks 09–10 not yet; Xcode runs still needed; midterm checklist status from the README.

**7. On or before Wed Nov 11, 2026, 9:54 AM ET.**

- **Prompt:**
> Can we do these items on the checklist, I already uploaded a photo to that gallery, and dowsnloaded Xcode 27 update my read me, let’s do the weekly progress and also the video and reflection and pfp
- **Produced:** README midterm checklist updates (MoGallery photo, Xcode 27) and drafted weekly wiki notes / WWDC reflection template.

**8. Wed Nov 11, 2026, about 10:52 AM ET.**

- **Prompt:**
> so bascialyl, is the wiki should hav eall weeks not jsut week 05 the title says week 05 and hten also add each weeks wiki response to each weeks submisison if that makes sense like each weeks page if u ahvent already ask claude to figure out the ones from week 01-04 i think they should already be there, dont add random questions if theyre not needed
- **Produced:** Added missing `wiki.md` files (Weeks 02, 07–10) to the repo and a full class-wiki page draft; existing Week 01 and 03–06 notes were left as they were. Explained that `05` in `05‐Cathy-Doss` is her student wiki number, not Week 05.

**9. Wed Nov 11, 2026, about 10:57 AM ET.**

- **Prompt:**
> my professor wants me to start logging my ai prompts, is there a way to grab those and add them to a section in the wiki?
- **Produced:** This AI prompt log.

### Notes

- The Week 07 and Week 08 briefs say Cathy explicitly asked to use the Claude + Codex Connector and her cloud credits. Her exact wording of that first request was not in the transcript this log could read, so it is not quoted here.
- Earlier weeks in the repo also used AI (for example [PR #1](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/1) and a Claude session link on [PR #3](https://github.com/cvd9683-gif/molab-2026-itp-cathy/pull/3)). Those prompts are from before this molab chat started and are not reconstructed here.
