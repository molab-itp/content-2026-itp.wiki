## Week 01

### Part 1 — Swift fundamentals

**Resource:** Swift Playgrounds (Mac App Store) — "Get Started with Code".
Completed: Commands, For Loops, Conditional Code, Logical Operators, Variables, Types, Initialization, Functions, Parameters.

<img width="223" height="717" alt="Screenshot 2026-09-09 at 22 34 33" src="https://github.com/user-attachments/assets/c8843ecc-2675-4b6f-8e5c-d3a504f57a8b" />
<img width="220" height="739" alt="Screenshot 2026-09-09 at 22 35 30" src="https://github.com/user-attachments/assets/d231bfe4-d54b-4940-8876-e707d20319e1" />



**Hours:** 6

**What worked:** the puzzle format made control flow click fast. Loops,
conditionals, functions and parameters all felt natural coming from JavaScript.

**What was missing:** "Get Started with Code" teaches logic through the Byte
robot, but never covers three things this assignment needs — `print()`,
string indexing, and random numbers. The game gives feedback by moving a
character, so the console never appears. I filled those gaps with the course's
own `01-Javascript-to-Swift` playground.

### Part 2 — Text art playground

[Week01 playground](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week01)
— generates a 19×19 random block pattern.

**Issue 1 — unused loop variable**

    for i in 1...5 { print("🟥🟩🟨") }
    // warning: immutable value 'i' was never used

Fixed with `for _ in`. Swift wants you to say explicitly that you don't need
the counter.

**Issue 2 — cannot index a String with an integer**

    print(str[2])   // does not compile

Swift strings are accessed through `String.Index`:

    let idx = str.index(str.startIndex, offsetBy: 2)
    let char = str[idx]

**Issue 3 — cannot append a Character to a String**

    line += char
    // error: cannot convert value of type 'Character' to expected
    // argument type 'String'

`str[idx]` returns a `Character`, but `+=` on String only takes a `String`.
Two fixes: `line += String(char)`, or `line.append(char)` which takes a
Character directly. I used the first — same as the course's `charAt` example.

## AI use

Used Claude to explain Swift language mechanics (String.Index, type
conversion) and to break the assignment into smaller steps. All assignment
code was typed by hand; the AI was not asked to produce it.


## Week 02

### Part 1 — Swift fundamentals

**Resource:** Swift Playgrounds (Mac App Store) — "Get Started with Apps"
(Learn the Basics of Apps, Swift 5.8 Edition). Completed.

**Hours:** 6 hours

<img width="351" height="138" alt="Screenshot 2026-09-17 at 14 36 37" src="https://github.com/user-attachments/assets/20c4b80d-357f-4e0f-836d-581648a791db" />

### Part 2 — ASCII playground

[Week02 playground](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week02)
— prints my personal logo as ASCII art.

The logo comes from my portfolio site, kiabai.me. 

The playground follows `animals ascii` from 02-Ascii-Play: `load()` pulls the
text out of the playground bundle, `split(separator: "\n")` turns it into an
array of lines, and a `for` loop prints them.

## Week 03

### Part 1 — Swift fundamentals + SwiftUI

<img width="333" height="131" alt="Screenshot 2026-09-24 at 14 11 06" src="https://github.com/user-attachments/assets/43f1e46f-8fd6-4388-994a-8b127cf38449" />

**Hours:** 6 hours

### Part 2 — Random SwiftUI app

[Week03 project](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week03/RandomCanvas)
— two tabs, each a Canvas grid of random emoji:

- **Hearts:** random-colour heart emoji
- **Mahjong:** random mahjong tiles

## Week 04

### PGONE (audio app)

[Week04 project](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week04/PGONE)
— a SwiftUI version of my p5.js sketch.
Five stems of one song (bass, drums, guitar, violin, vocal) loop together.

- **Stage:** drag the 🎶 circle around; each track gets louder and its circle
  grows the closer you are to it
- **Mixer:** one slider per track

## Week 05

### PGONE + Album tab

[Week05 project](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week05/PGONE)
— builds on Week 04's PGONE, now with a new song (bass, drums, metronome,
other, vocals) and a third tab.

- **Album:** paste an image url and tap **Show**; `AsyncImage` loads the cover.
  The shown url is saved with `@AppStorage` (from 05-AppStorageDemo), so the
  cover is still there after the app is closed.

### Final project idea — menu photo lookup

When a menu is in a language you can't read, a translation alone still
doesn't show what the dish looks like. The idea: take a photo of a menu
in another language, and the app

1. reads the text on the menu (camera + text recognition)
2. translates each dish name
3. finds pictures of each dish and shows them next to the translation

Why a phone: the camera is already in your hand at the table, and it has
to work in the moment, while ordering.

## Week 06

### DishPeek AI — first version of my final project

[Week06 project](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week06/DishPeek)


- **Progress:** a menu list: Korean name, English translation, and a picture
  loaded from a url. Add, edit and delete a dish. Remixed from
  06-ImageEditDemoJSON, so every change is saved to `dishes.json` and the list
  is still there after the app is closed.

- **Problems:** the demo's `String(contentsOfFile:)` gave a deprecation
  warning in Xcode 27; adding `encoding: .utf8` fixed it. If every dish is
  deleted, the sample menu comes back on the next launch.
- **Plans:** Week 07: take or pick a photo of a real menu. Later: read the
  menu text (VisionKit Live Text), translate it (Translation framework), and
  find dish pictures automatically — the AI part.
- **Questions:** what's a good source for dish pictures in the final app?
  Wikipedia works for well-known dishes but misses many.

## Week 07

### DishPeek AI — read a menu photo

[Week07 project](https://github.com/Kiaaa-Bai/molab-2026-itp-kia/tree/main/Week07/DishPeek)

- **Progress:** new Scan Menu screen. Pick a menu photo with `PhotosPicker`
  (from 07-Instafilter), then read its text with Apple's Vision framework
  (`RecognizeTextRequest`, Korean + English). Prices are trimmed off, and
  tapping a dish name opens Add Dish with the name already filled in.
- **Problems:**
  - Tested on a real photo of a Korean course menu (Wikimedia Commons,
    소설한남에서의 점심식사 03.jpg by 밍돌, CC BY 2.0 KR): all 9 dish names
    were right, but the small ingredient lines under them had 2 errors
    (캐비어 read as 개비의) and 2 lines were missed. Ingredient lines also show
    up in the same list as the dishes.
- **Plans:** switch the reading step to an AI image-recognition API later,
  since it should be more accurate on real menus than on-device Vision, and
  it can tell dish names from ingredients and prices. Then translate each
  dish and find a picture for it.
- **Questions:** which AI vision API is a good fit for an iOS app, and how
  should the API key be kept out of the app?

## Week 09

### Final project proposal (first draft) — DishPeek AI

[DishPeek repo](https://github.com/Kiaaa-Bai/DishPeek)

**What it is:** point your phone at a menu in a language you can't read, and
DishPeek turns it into a menu you can order from. Each dish line on the photo
becomes tappable. Tapping one shows the translation, what the dish is, a photo
of it, and whether it has something you avoid.

**Who it's for:** someone at a restaurant abroad (or a Korean / Chinese / Japanese
place at home) who wants to order with confidence, not just read a translation.

**Why a phone:** the camera is already in your hand at the table, the app knows
where you are, and it has to work right there, while ordering.

**What works now:**
- Scan a menu with the camera or pick a photo (Vision reads the text)
- The translation is written over the printed line on the photo, like Google
  Translate's camera, or the whole menu can be redrawn by AI in your language
- Dish page: what it is, pronunciation, spice tip, a photo from Wikipedia with credit
- Food choices on first launch (allergens, spice level), with warnings on dishes
  that may contain them, plus a question to ask the server
- Order screen: big dish names in the menu's language to show the server,
  read out loud if needed
- Finds the restaurant from your location (Google Places) and what it's known for

**Multi-user part (Week 09 Option 1):** instead of a tutorial app, I used
Firebase in DishPeek itself.
- Cloud Functions (`scanMenu`, `explainDishes`, `recordOrder` …) keep the
  Gemini and Google Maps keys off the phone. This answers my Week 07 question
  about keeping API keys out of the app
- When someone shows their order to the server, `recordOrder` adds 1 to each
  dish in Firestore under `places/{restaurant}/dishes/{dish}`
- The next person who scans a menu at the same restaurant sees those counts,
  so each dish shows how often other DishPeek users ordered it
- Firestore rules block the app from reading or writing directly; only the
  functions can

**Work plan:**
- Week 10: test on 5+ real menus and write down every misread
- Week 11: dish photos beyond Wikipedia; better split of dish names vs.
  ingredients vs. prices
- Week 12 (Thanksgiving): show the "#1 on DishPeek" counts clearly; test with
  classmates ordering at the same place
- Week 13: polish, TestFlight to classmates, record a demo video
- Week 14 (Dec 10): final presentation

**Problems:** order counts have no sign-in, so one person could tap Order many
times and inflate them.

**Questions:** is anonymous counting OK for a class project, or should I add
sign-in (like MoLobby) so each person counts once per visit?

### AI use — DishPeek

**Tool:** Claude Code (Anthropic), run from the terminal / Claude desktop app.
(The app itself also calls Google Gemini through Cloud Functions; that is a feature
of DishPeek, not how it was built.)

**What was mine:** the product idea (Week 05), the Figma hi-fi screens (three
versions for my UX Design midterm), the colors and mood board, every product and
UX decision, testing on real menus, and setting up the Firebase / Google Cloud
accounts and API keys myself.

**What the AI did:** Claude Code built the DishPeek app in Week 06–08 from my
prompts: the SwiftUI app and its Firebase backend (Cloud Functions in TypeScript,
Firestore rules). After each week I asked it to explain the code to me piece by piece.

**Key prompt:**
> Build DishPeek, an iOS app that reads a menu photo in a language I can't read,
> based on my Figma hi-fi screens. Translate each dish and write the translation over
> the printed line so it looks like part of the menu, show a photo and a short
> description of each dish, warn about the things I don't eat, and let me show my
> order to the server. Use Gemini through Firebase for reading and translating, and
> keep the API keys off the phone. After each part, explain the code to me piece by piece.

**Why this was the right tool for me:** I'm a designer learning to code. Writing the
whole app by hand would have cut it down to a much smaller prototype. With AI writing
the code, I could test the real product idea (photo overlay, allergens, the shared
order counts) and then learn the code by having it explained part by part. The
part I'm still building is reading and changing this code on my own.

## Week 10

### DishPeek AI — progress on the final project

[DishPeek repo](https://github.com/Kiaaa-Bai/DishPeek) (public)

**How I track the project:** all final project work lives in the DishPeek repo,
not in a week folder. The proposal is in Week 09 above, and I add one section
here each week.

**Progress:**
- Tested the app on real menus. Reading, translating and the overlay on the
  photo all worked, and the app is usable end to end.
- Cleanup pass on the app: fixed the Swift 6 warnings, so the build now has
  zero warnings. Removed helper code nothing was using.
- Backend: menu reading and the "redraw the menu" feature now share one Gemini
  client (through Vertex AI) instead of each setting up its own.

**User research behind the proposal:** before building, I interviewed two people
about ordering abroad (one in Korea, one in Egypt, both avoid seafood or shellfish).
- My first idea was "an AI menu app you can trust." The interviews changed it to
  "understand the menu and choose fast."
- A translated dish name doesn't explain the dish. Both still didn't know what
  they were ordering.
- With the server waiting, people decide fast. One just pointed at the only
  photo in the shop and regretted it.
- Both wanted to know what other people order at this restaurant. That became
  the shared order counts in Firebase (Week 09).
- Neither asked the server to confirm allergens, so DishPeek gives them the
  question to show.
- The real competitor is ChatGPT, not other menu apps. Both used it.
- One of them trusted Google Maps diner photos more than AI, because they show
  this restaurant's dish, not a general one. So DishPeek shows where each photo
  comes from.

**Problems:**
- Order counts still have no sign-in, so one person could tap Order many times
  and inflate them.

**Plans:**
- Week 11: dish photos beyond Wikipedia; better split of dish names vs.
  ingredients vs. prices
- Week 12 (Thanksgiving): show the "#1 on DishPeek" counts clearly; test with
  classmates ordering at the same place
- Week 13: polish, TestFlight to classmates, record a demo video
- Week 14 (Dec 10): final presentation

**Questions:**
- Is anonymous counting OK for a class project, or should I add sign-in
  (like MoLobby) so each person counts once per visit?

**AI use:** same as Week 09. This week's cleanup was done by Claude Code from my
prompt, and I read through what it changed.

## Week 11

### DishPeek AI — final project progress

[DishPeek repo](https://github.com/Kiaaa-Bai/DishPeek) (public)

**How I track the project:** same as Week 10. All final project work lives in
the DishPeek repo; I add one section here each week.

**Progress:**
- No new code this week. I went back over the problems from a full tap-through
  of the app on the Simulator and re-planned the remaining weeks around them.

**Problems:** (from a full tap-through of the app on the Simulator)
- Dish photos: some dishes share the same photo, some have none. Wikipedia
  doesn't cover many local dishes.
- Shellfish flags are inconsistent: one squid dish is flagged, a clam noodle
  soup is not. This matters most, because the app promises to warn people.
- The order card shows the raw menu price ("떡국 7.0") instead of "₩7,000".
- "Point at this line on their menu" only lists the first dish of the order.
- In the photo view, prices and long names are cut off at the right edge.
- Order counts still have no sign-in, so one person could inflate them.

**Plans:**
- Week 12: fix the shellfish flags and the price format; find a second photo
  source beyond Wikipedia; test with classmates ordering at the same place
- Week 13: polish, TestFlight to classmates, record a demo video
- Week 14 (Dec 10): final presentation

**Questions:**
- Is anonymous counting OK for a class project, or should I add sign-in
  (like MoLobby) so each person counts once per visit?

## Week 12

### DishPeek AI — sign-in, limits and delete account

[DishPeek repo](https://github.com/Kiaaa-Bai/DishPeek) (public)

**How I track the project:** same as Week 10 and 11, all work is in the
DishPeek repo. On 11-22 I re-created the repo with a clean history (one commit
with the whole app), so its log starts there.

**Progress:**
- Sign-in is now required: after onboarding, before the first scan, you sign
  in with Apple or Google. This answers my question from Week 09–11: I chose
  sign-in over anonymous counting.
- Backend: every Cloud Function refuses callers who aren't signed in. Each
  account has a daily limit (20 menu scans by default), so no one can use up
  the AI quota. `recordOrder` counts each dish once per person, per restaurant,
  per day, so one person can't inflate the "#1 on DishPeek" counts.
- Delete account in Settings: removes the account and its data; the
  restaurant totals stay.
- 11 automated tests run against the Firebase emulator (a local copy of
  Firebase), e.g. "a call without sign-in is refused" and "one person's
  repeat order the same day counts each dish once". All pass.
- Deployed it, then tested on my iPhone: signed in and scanned a real menu
  (102 dishes in about 12 seconds).
- Redrawn menu: it often kept the original words next to the translation.
  I rewrote the prompt with wrong and right examples (11-22).
- From the Week 11 list: dish photos now come from Wikipedia first, then a
  Brave image search where Gemini picks the photo, always with its source;
  prices show in the menu's currency (₩11,000, not "7.0"); the order card
  shows every dish's own line cut from the photo, not only the first one;
  allergens follow the EU's 14, which split crustaceans from molluscs (squid,
  clams), and an unclear dish gets a "not sure" badge.

**Problems:**
- A long dish name makes the dish page wider than the screen, so it looks
  zoomed in. Fixing it now by wrapping the name.
- The popular dishes and the redrawn menu image arrive slowly; I'm reading the
  timing logs.
- Not re-tested yet: the clam noodle soup flag from Week 11, and prices cut
  off at the right edge of the photo view.
- Google's sign-in screen links to a privacy policy and terms that don't
  exist yet. I need them before TestFlight.

**Plans:**
- Week 13: fix the layout and speed problems, write the privacy policy, and
  send a TestFlight build to classmates
- Finish the documentation here: all sources, lessons learned, next steps
- Record a demo video; final presentation on Dec 10

**AI use:** same as Week 09. Claude Code wrote the sign-in code from my
prompts. I decided that sign-in is required and where it goes, set up the
Apple developer keys, and tested it on my phone.

## Week 13

### DishPeek AI — final project documentation

[DishPeek repo](https://github.com/Kiaaa-Bai/DishPeek) (public) ·
[TestFlight beta](https://testflight.apple.com/join/wZptD4RY)

**Test it on your phone:**
- Needs an iPhone on iOS 27. Install TestFlight from the App Store, open the
  TestFlight link above, and install DishPeek AI.
- Go through the short onboarding (menu language, diet, allergies, spice),
  sign in with Apple or Google, then point the camera at any menu.
- Each account can scan 20 menus a day.

**Build it:**
- Clone the repo, open `DishPeek.xcodeproj` in Xcode 27 and run it on an
  iPhone Simulator. With no setup, it runs on a built-in sample menu.
- Checked on 12-10: a fresh clone from GitHub builds and opens on the
  Simulator with no extra files.
- Scanning real menus needs your own Firebase project. The README lists the
  steps (GoogleService-Info.plist, sign-in providers, deploying `backend/`).

**Progress since Week 12:**
- Long dish names wrap now, so the dish page fits the screen (the Week 12
  problem).
- Faster: photos are looked up as soon as the menu is read, 30 dishes at a
  time, side by side. Dish details are asked 25 dishes at a time. A 92-dish
  menu is explained in 15 s instead of 25–27 s, and no dish is left out (one
  big request sometimes came back with only 59 of 92).
- When Gemini is busy, the server tries again after 1.5 s and 4 s.
- The redrawn menu is shown the way the model drew it. Warping it onto the
  photo came out skewed when the model changed the layout.
- Settings has a Questions section (6 answers, in all 10 languages).
- TestFlight: build 1.0 (1) was uploaded on 12-04 and passed Apple's Beta App
  Review. The public link is open.

**Sources:**
- Course: my first version (Week 06) was remixed from 06-ImageEditDemoJSON;
  picking a menu photo with `PhotosPicker` comes from 07-Instafilter (Week 07);
  the multi-user part uses Firebase, from Week 09–10.
- Apple frameworks: SwiftUI; Vision (`RecognizeTextRequest`) reads the menu
  lines on the phone; AVFoundation (camera, and `AVSpeechSynthesizer` reads
  the order aloud); PhotosUI; CoreLocation (which restaurant you're at);
  AuthenticationServices (Sign in with Apple).
- Swift packages: Firebase iOS SDK 13.1 (Core, Auth, Functions),
  GoogleSignIn-iOS 10.1.
- Backend: Firebase Cloud Functions (TypeScript, Node 22), Firestore and
  Firebase Authentication; Google's `@google/genai` SDK with Gemini on Vertex
  AI: `gemini-3.5-flash-lite` reads and explains the menu and plans meals,
  `gemini-3.1-flash-lite-image` redraws the menu (`gemini-3-pro-image` as the
  fallback); Google Places API and Gemini with Google Maps grounding (which
  restaurant, and what it's known for); the Wikipedia API and the Brave Search
  image API (dish photos).
- Images: five dish photos from Wikimedia Commons, credited in
  [credits.txt](https://github.com/Kiaaa-Bai/DishPeek/blob/main/credits.txt);
  the example menu (수목칼국수) is a photo from a Korean news site (link not
  recorded).
- Research and design: interviews with two people about ordering abroad
  (Week 10); my Figma hi-fi screens (UX Design midterm); Week 07's test menu
  (Wikimedia Commons, 소설한남에서의 점심식사 03.jpg by 밍돌, CC BY 2.0 KR).
- Tools: Xcode 27, Figma, Firebase CLI, App Store Connect / TestFlight, and
  Claude Code (Anthropic), which wrote most of the code from my prompts
  (see "AI use" in Week 09).

**Lessons learned:**
- Test on real menus early. On my first real menu, Vision read every dish
  name but mixed in the ingredient lines and prices. That is why reading the
  menu moved to Gemini.
- Talking to people changed the product. Two interviews turned "an AI menu
  app you can trust" into "understand the menu and choose fast", and gave me
  the shared order counts and the question to show the server.
- Anything that costs money per call needs sign-in and limits before other
  people use it. Keeping the API keys in Cloud Functions was the first step
  (Week 09); per-account daily limits came right before TestFlight.
- Words in a prompt have to be exact. "Shellfish" covered both shrimp and
  squid, so the warnings didn't agree with each other. Splitting crustaceans
  from molluscs fixed the rule.
- Account setup takes real time. My Apple Developer account was locked until
  I fixed a region setting, which held up Sign in with Apple and TestFlight.
- With AI writing most of the code, my job was deciding, testing, and reading
  what it wrote. What I still need to grow is changing the code myself.

**Next steps:**
- Get classmates to test it through TestFlight, and fix what they run into.
- Re-test the allergen warnings on more menus (like Week 11's clam noodle soup).
- A public privacy policy and terms page (the Google sign-in screen links to
  them), then the App Store.
- App Check, so only the real app can call the server.
- Put the Google Maps credit back under dishes picked from Maps.
- Paid features later. That's one reason the app has accounts now.

**AI use:** same as Week 09.
