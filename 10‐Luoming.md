review

- [Week 01](https://app.notion.com/p/Week-1-3e535e463116800e8048fcca64cc48f4?source=copy_link)
- [Week 02](https://app.notion.com/p/Week-2-3e535e4631168014ba74c5b876c1a336?source=copy_link)
- [Week 03]
# Burrow — Mobile Final Project Proposal
<img width="355" height="379" alt="image" src="https://github.com/user-attachments/assets/c7018e85-c3ca-4f23-976d-c3dfd28600d9" />


## Project Description

I'm making an iPhone app for students and makers who collect little bits of inspiration before they know what to do with them. A photo of a material, a quick note, or a link to an interesting project can all go into Burrow. I want to explore what happens when those fragments are brought back together days later.

The interface is an illustrated underground burrow. Users can switch between **My Burrow**, a private collection, and **Shared Burrow**, a collection for invited friends or classmates. In either space, users can take a photo or choose one from their library, write a short note, or paste a link. Users can choose where to save a new entry and explicitly share an existing private entry with the group.

Each entry appears in a small chamber. After entries are saved, a backend can use AI to look for promising connections within the same space. The next time users open the app, they might discover a new tunnel between two chambers. Tapping it reveals the original entries, a possible idea, and one small experiment to try.

For example, I might save a photo of translucent silicone and a classmate might save a sketch of a clock without hands. Once both entries are in our Shared Burrow, the app might suggest using a moving patch of light behind silicone to show the time. The first experiment could be moving an LED behind a small sample to see whether the light's position is easy to follow.

## Week-by-Week Work Plan

### Week 09 — Build My Burrow and collect feedback

- Build a simple personal collection in SwiftUI. I’ll be able to take or select a photo, write a short note, and paste a link, then save and reopen those entries on my phone.
- Sketch how adding an entry and browsing the collection should feel. Ask friends what they already collect and what would make it easier to save something quickly.
- Exchange proposals with one classmate and give each other feedback. Use that feedback to revise the flow.

### Week 10 — Build Shared Burrow

- Connect two test users to one shared space. Use Firebase Authentication to identify users and Cloud Firestore to save and sync shared notes, links, and entry details.
- Test adding entries from two phones. Use Cloud Storage for Firebase for shared photo uploads if billing is set up. Start the two-device test with notes and links.
- Add a basic switcher between My Burrow and Shared Burrow. Check that private entries stay private when switching spaces and that both users can see entries intentionally shared with the group.

### Week 11 — Design the burrow and build the first AI connection

- Design the illustrated screens in Figma, including the space switcher, the add-entry flow, and the moment a new tunnel appears. Test whether people can tell which space they’re in and who can see what they save.
- Connect a small backend to the AI API. Start with two entries and generate a possible idea, an explanation of the connection, and a small experiment. Save the result so it can appear the next time the user opens the app.
- Build the tunnel detail screen in SwiftUI so users can open the idea and revisit the two original entries.

### Week 12 — Test, refine, and document

- Test the full flow with two people on separate phones. Have them save something privately, share an entry, and return to discover the same tunnel.
- Refine the layouts, illustrated chambers, and tunnel reveal based on where people hesitate. Check that users can find the original entries and explain why the tunnel connects them.
- Record the demo and update my Wiki with screenshots, feedback, and what changed during testing.

### Peer Feedback from Chuan

- **Make saving inspiration quick.** Chuan often saves references as they come across them. They found Pinterest cluttered, but valued how easily it surfaces related ideas. Burrow could make it just as easy to save something in the moment.
- **Focus on creative work.** Chuan saw Burrow as a tool for people collecting references for creative projects. A concrete example of when someone would use it could make the concept easier to understand.
- **Give the moment of inspiration a visual form.** Chuan described inspiration as a sudden spark and suggested an animation of the mole pulling a saved reference into its burrow.
- **Explore a browser extension for desktop.** Chuan questioned whether a standalone mobile app was the best fit for collecting web references. They suggested saving directly from the browser and revisiting saved items on the phone.
- **Support offline capture on mobile.** Chuan suggested letting people record an idea on their phone even when they don’t have an internet connection.

## Week 10 — Refine the Concept and Set Up Firebase

- Define the Christmas memory box concept: users open individual boxes to discover photos and short messages uploaded by their friends.
- Map out the main user flow: join a shared box → upload a memory → open a box → revisit revealed memories.
- Sketch three main screens: the Christmas box grid, the photo reveal screen, and the photo upload screen.
- Connect Firebase to the SwiftUI project and set up Firebase Authentication for two test users.
- Plan the Cloud Firestore structure for shared boxes, members, captions, and photo references. Set up Cloud Storage for photo uploads.
<img width="414" height="509" alt="image" src="https://github.com/user-attachments/assets/1c3b4963-dd02-439b-9284-464898a7e42b" />
<img width="315" height="642" alt="image" src="https://github.com/user-attachments/assets/2f1cf12c-bb74-4860-bd98-e38c653d1908" />



## Week 11 — Build Photo Sharing and the Memory Reveal

- Build a photo upload flow that lets users select a photo, add a short caption, and contribute it to a shared box.
- Upload photos to Cloud Storage and save the photo reference, caption, uploader, and shared box ID in Firestore.
- Build the box grid in SwiftUI, with different appearances for unopened and opened boxes.
- Add a simple opening animation that reveals a friend’s photo and message when the user taps a box.
- Save each user’s opened state so revealed memories remain available after restarting the app.
- Test with two accounts: upload a memory from one account and open it from the other. Check photo loading, saved progress, and access permissions for shared box members.


# Christmas Memory Houses — Prototype To-Do (1 week)

> **Goal:** a working prototype on iOS. No Apple ID sign-in: type your name, then a room code.
> **Test alone:** use the in-app Developer menu (switch identity) now; once Firebase is connected, run two simulators side by side.

---

## Scope

### In
- [ ] Enter your name on first launch (saved on the device)
- [ ] Create a room → get a 6-character room code (e.g. `SNOW42`)
- [ ] Join a room with a code (max 8 people)
- [ ] House with 20 doors of different sizes, hand-drawn style
- [ ] Upload photos — first come, first placed; extra photos wait in a queue
- [ ] Open doors — **only photos other people added**, never your own
- [ ] "My photos": which door each photo is behind, who opened it, queue position
- [ ] Swipe left/right between rooms
- [ ] Developer menu: switch identity, fill with test photos, clear room

### Out (for later)
- Sign in with Apple, security rules, Cloud Storage, Cloud Functions, push notifications, invite links

---

## Phase 1 — Run locally in Xcode (no Firebase)

### Day 1 — Project setup
- [ ] Create a new Xcode project: iOS → App, name `MemoryHouses`, interface SwiftUI, minimum iOS 17
- [ ] Add the starter Swift files to the project
- [ ] (Optional) Add Fraunces + Poppins fonts and register them under `UIAppFonts` in Info.plist
- [ ] Run on the iPhone 17 Pro simulator — the name screen appears
- **Done when:** you can enter a name, quit, relaunch, and land on the home screen

### Day 2 — House & doors (local data)
- [ ] Check the 6×8 door grid fits on one screen (iPhone SE → Pro Max)
- [ ] Check all four door states: empty / mine / closed / opened
- [ ] Check the flip animation and the polaroid photo card
- [ ] Tweak the house drawing, colours and door patterns to taste
- **Done when:** tapping doors feels right on the simulator

### Day 3 — Rooms
- [ ] Build a room → room code shown in the People sheet, with a Copy button
- [ ] Join a room with a code (errors: wrong code, room full)
- [ ] Swipe between rooms; the last page is "Build / Join"
- [ ] Leave a room
- **Done when:** you can make two rooms and swipe between them

### Day 4 — Photos & first-come doors
- [ ] Pick several photos with `PhotosPicker`
- [ ] Shrink to ~800px JPEG (keeps each photo well under 1 MB)
- [ ] Place each photo in a random empty door; if all 20 are full, it waits in the queue
- [ ] Delete a photo → the oldest waiting photo moves into the freed door
- **Done when:** 25 photos → 20 behind doors, 5 waiting; delete one → queue #1 moves in

### Day 5 — Test as several people (Developer menu)
- [ ] Settings → Developer → "Be Test Ana" / "Be Test Ben" / "Be me"
- [ ] People sheet → Developer → "Fill with test photos" (adds 8 photos from Ana and Ben)
- [ ] As yourself: open Ana's doors ✓, try your own door ✗ (shows who opened it instead)
- [ ] As Ana: your door shows "you · 1✓" after you open it as yourself
- **Done when:** the whole "only open other people's photos" loop works on one phone

---

## Phase 2 — Connect Firebase (Firestore only, free Spark plan)

### Day 6 — Firebase setup
- [ ] Create a Firebase project (Spark plan — no credit card)
- [ ] Add an iOS app with the same Bundle ID; put `GoogleService-Info.plist` in Xcode
- [ ] Add `firebase-ios-sdk` via Swift Package Manager → **FirebaseFirestore only**
- [ ] Call `FirebaseApp.configure()` in `MemoryHousesApp.init()`
- [ ] Create the Firestore database in **test mode** (extend the expiry date later if needed)
- **Done when:** the app launches with Firebase and no errors in the console

### Day 7 — Swap the local store for Firestore
- [ ] Data model:
  ```
  rooms/{roomCode}                 name, roof, members[{id,name}], doors[20], createdAt
  rooms/{roomCode}/photos/{id}     uploaderId, uploaderName, imageData (base64), takenAt, createdAt, door
  rooms/{roomCode}/opens/{openerId_photoId}   openerId, photoId, openedAt
  ```
- [ ] Replace every function marked `// FIREBASE:` in `RoomStore.swift`
- [ ] Create room: check the code isn't taken, then write it with `setData`
- [ ] Join room: `updateData(["members": FieldValue.arrayUnion([...])])`
- [ ] Add photo: **Firestore transaction** — read `doors`, pick an empty one, write room + photo together
- [ ] Upload one photo at a time (don't run transactions in parallel)
- [ ] Delete photo: query the oldest waiting photo first, then re-check it inside a transaction before moving it in
- [ ] Live updates: `addSnapshotListener` on the room doc, `photos`, and `opens`
- [ ] Now test with **two simulators side by side** (each one is a different person)
- **Done when:** Lily (simulator 1) and Ben (simulator 2) can join the same room, upload, and open each other's photos live

---

## Later (towards the real app)
- [ ] Firebase Anonymous Auth (invisible to users, gives real user ids)
- [ ] Security rules: members only; you can't open your own photo
- [ ] Move photos to Cloud Storage (needs the Blaze plan)
- [ ] Cloud Functions for door assignment
- [ ] Sign in with Apple, push notifications, invite links
- [ ] Apple Developer Program ($99/yr) → TestFlight for friends

---

## End-of-day checklist
- [ ] Commit to Git
- [ ] Run once on a real device or simulator
- [ ] Tick off finished items here
- [ ] Write down tomorrow's first task

# FIIIINAL Document - Memory House
 
## Overview
 
Memory House is an iOS app where a group of friends shares one hand-drawn house with 20 wrapped doors. Each door hides a photo that one friend uploaded, and only the *other* friends can tear it open.
 
The idea comes from Christmas blind boxes and advent calendars: the fun is not knowing what is behind the door. Once a door is torn open, a countdown starts. When it runs out, the photo leaves the house and stays in the shared album, so the house keeps making room for new memories.
 
Built with SwiftUI and Firebase Firestore for the molab course at NYU ITP (2026).
 
## How it works
 
1. **Open the app.** A gift box drops in, wiggles, loses its bow and tears in half with confetti. Then you type your name. There is no account or password.
2. **Build or join a house.** Building a house gives you a 6-character room code. Friends join by typing that code. A house holds up to 20 doors.
3. **Add photos.** Take a photo with the camera or pick several from your library. Photos fill empty doors first come, first served. Extra photos wait in a queue until a door frees up.
4. **Tear open a friend's door.** Tap a wrapped door, or shake the phone to tear a random one. Your own photos show as small thumbnails that only you can see.
5. **React.** Like the photo, save it to your Photos, or leave a short note. The friend who posted it gets a sticky-note pop-up in the app.
6. **Let it go.** A countdown starts at the first tear. When it ends, the photo leaves its door and lives on in Our album, with its notes.
 
## Key features
 
| Feature | What it does |
| --- | --- |
| Shared house | One house per friend group, 20 doors, synced live on every phone |
| Tear to open | Drag or tap to rip the wrapping in two; only friends' photos can be opened |
| Shake to open | Shaking the phone tears a random unopened door, with a burst of haptics |
| Countdown | After the first tear the photo stays on its door for a limited time (1 minute in test builds), then leaves |
| Photo queue | More photos than free doors? The extras wait and move in when a door empties |
| Likes, saves, notes | Like a photo, save it straight to Photos, or stick a note on it |
| Reaction pop-ups | A sticky note slides in when a friend likes or comments on your photo |
| Albums | Our album keeps every opened photo as a polaroid; My album filters your uploads by All, On the house, Waiting and Gone |
| Members | See who is in the house; the owner can remove people; "+" shares the room code |
| House settings | Pick the house's wrap colours, turn falling snow on or off, change your name, delete or leave the house |
 
## iPhone capabilities used
 
The app leans on the phone's hardware so that opening a memory feels physical, not just a tap on a screen.
 
| Capability | Where it shows up | API |
| --- | --- | --- |
| Camera | "Take a photo" when adding to the house | `UIImagePickerController` |
| Photo library (read) | Pick several photos at once | `PhotosPicker` (PhotosUI) |
| Photo library (write) | Download saves straight to Photos | `UIImageWriteToSavedPhotosAlbum` |
| Motion sensor | Shake to tear a random door | `UIWindow.motionEnded` (shake gesture) |
| Haptics | Tearing, shaking, the splash wiggle | `UIImpactFeedbackGenerator` |
| Pasteboard and share sheet | "+" copies the room code and opens sharing | `UIPasteboard`, `ShareLink` |
| Network (live sync) | Doors, likes and notes update on every phone at once | Firebase Firestore snapshot listeners |
| Device storage | Remembers your name, device ID and which reactions you've seen | `UserDefaults`, `@AppStorage` |
| Accessibility | The splash animation is skipped when Reduce Motion is on | `accessibilityReduceMotion` |
 
The app asks for camera and photo-saving permission with its own explanations, set in the project's Info.plist keys.
 
## How it is built
 
Memory House is a SwiftUI app (iOS 17+) with a single shared store that talks to Firebase Firestore. There is no custom server: every phone reads and writes the same database and listens for changes.
 
```mermaid
flowchart LR
    subgraph A["Your iPhone"]
        A1["SwiftUI screens<br/>House, doors, albums"]
        A2["RoomStore<br/>Live data, transactions"]
        A3["Phone hardware<br/>Camera, photo library, shake, haptics"]
        A1 <--> A2
        A3 --> A2
    end
    subgraph F["Firebase Firestore"]
        F1["rooms<br/>Name, members, 20 doors"]
        F2["photos<br/>Image, likes, notes"]
        F3["Transactions<br/>Place, remove, retire a photo in a door"]
    end
    subgraph B["Friend's iPhone"]
        B2["RoomStore<br/>Same live listeners"]
        B1["SwiftUI screens<br/>Doors redraw live"]
        B3["Reaction pop-up<br/>New likes and notes on your photos"]
        B2 --> B1
        B2 --> B3
    end
    A2 <--> F
    F <--> B2
```
 
When you tear a door or leave a note, your RoomStore writes to Firestore; your friend's RoomStore hears the change and redraws their house.
 
### Code structure
 
| File | What lives there |
| --- | --- |
| `MemoryHousesApp.swift` | App entry; registers fonts, starts Firebase, shows the splash, then the name page or home |
| `Models.swift` | `Room`, `Photo`, `Reaction`, `DoorState`, wrap colours and the countdown setting |
| `RoomStore.swift` | The `@Observable` store: live listeners, uploads, opening, likes, notes, expiry, members |
| `Profile.swift` | Your name and device ID, stored on the phone |
| `Screens.swift` | Name page, home with swipeable houses, the build/join page |
| `HouseViews.swift` | The hand-drawn house, snowfall, wrap patterns, doors, the photo card |
| `Sheets.swift` | Custom panels: albums, members, settings, upload confirm, camera |
| `Splash.swift` | The gift-box opening animation |
| `Theme.swift`, `Helpers.swift` | Fonts, colours, buttons, tear shapes, door layout, image cache and resizing |
 
### Data model
 
Each house is one Firestore document, `rooms/{code}`. It holds the house name, the owner, the members, the chosen wrap colours and a list of 20 door slots; an empty string means an empty door. Each photo is a document in that house's `photos` collection with the uploader, the image, likes, saves, notes, the door it sits in, when it was first opened and whether it has gone.
 
### Key methods
 
- **Live sync.** `RoomStore` attaches Firestore snapshot listeners to the user's houses and photos. Any change on one phone redraws the doors on every other phone within a second or two.
- **Fair door placement.** Placing, removing and retiring a photo each run inside a Firestore **transaction**. Two friends uploading at the same moment can't land in the same door.
- **Optimistic house creation.** A new house shows up at once and is kept as "pending" until the server confirms it, so the screen doesn't jump back.
- **Countdown and expiry.** The first tear writes `openedAt`. A timer checks every second; once `openedAt` plus the lifetime has passed, a transaction clears the door and marks the photo `gone`. It stays in Our album.
- **Reactions inbox.** The store compares likes and notes on your photos against the ones you've already seen (saved per user on the phone) and pops up anything new.
- **Photos as data.** Images are resized and compressed on the phone, then stored inside the photo document; an in-memory cache avoids decoding them again.
- **Identity without login.** A random device ID plus the name you type. It is simple, and it is enough for a class project with friends.
 
## Visual design
 
The look is flat, bright colour blocks with wobbly hand-drawn edges, like a paper craft, not a system app.
 
- **Everything is drawn in code.** The house, roof, chimney, puffy snow, wreath and falling snow are SwiftUI `Canvas` drawings. Each line is nudged by a seeded random generator, so it looks hand-drawn but is the same every time.
- **10 gift-wrap patterns.** Designed first in Figma as fine, small-scale patterns, then redrawn in code. Each door picks a pattern and one of the house's colours, and no two neighbours match.
- **Tearing.** The wrapping splits along a jagged line into two halves that fly apart.
- **Polaroids and tape.** Opened photos become polaroids with a soft shadow on two edges. Notes sit on torn-edge tape in the top-right corner, up to 4 lines, with a "more" link.
- **Custom type.** All handwriting uses Nanum Pen Script, bundled with the app and registered at launch. Labels and buttons use a heavy, wide sans-serif.
- **No system UI.** Pop-ups, switches, menus and confirmations are custom panels instead of iOS sheets and alerts, so nothing breaks the hand-made feel.
- **Buttons that change state.** Pills are fully rounded. A yellow button with red text fills with green from the right and the text turns white when you tap it.
- **Splash and icon.** A powder-blue gift box with a red ribbon is both the app icon and the opening animation.
 
## Challenges and what I learned
 
| Problem | Cause | Fix |
| --- | --- | --- |
| "Build a house" did nothing, then bounced back | The live listener replaced the list before the server had the new house | Keep new houses as pending until the server confirms them |
| Top bar hidden under the status bar | Measuring safe-area insets inside a view that ignores them returned zero | Measure the safe area once with `onGeometryChange` on an invisible layer |
| Doors spilled outside the house | The house drawing stretched the grid's frame | Draw the house as the grid's background instead |
| Camera showed "Picked 0" | Two pieces of state raced each other | One enum for pending photos: a camera shot or a library pick |
| Notes seemed to vanish | The pop-up was hidden under a full-screen album, and your own card didn't show notes | Album became an overlay; notes and a badge show on your own doors |
| Keyboard popped up over the splash | The name page sat under the animation and focused its text field | Show the name page only after the splash ends |
| Dozens of "Cannot find in scope" errors | iCloud moved project files to the cloud to save disk space | Keep the project out of iCloud-optimised folders |
 
The main lesson: in a live, shared app, the hard part is not the screens but keeping every phone's view of the data consistent.
 
<table>
<tr>
<td><img width="220" alt="IMG_7195" src="https://github.com/user-attachments/assets/21bd852d-8559-4c47-87a7-3d9a9dbc18e8" /></td>
<td><img width="220" alt="IMG_7196" src="https://github.com/user-attachments/assets/98a0cd2c-ffc9-4295-a0d3-fd6187e22a1f" /></td>
<td><img width="220" alt="IMG_7197" src="https://github.com/user-attachments/assets/b610c225-4137-4b7b-881d-6e4c892922d1" /></td>
<td><img width="220" alt="IMG_7198" src="https://github.com/user-attachments/assets/09dbe598-e66d-45e9-a780-8b941784438c" /></td>
<td><img width="220" alt="IMG_7200" src="https://github.com/user-attachments/assets/cfa79145-b20b-403b-83d4-74a9ee8418f9" /></td>
<td><img width="220" alt="IMG_7201" src="https://github.com/user-attachments/assets/22a3b3de-d6f7-4807-b664-0f56d82c7be1" /></td>
<td><img width="220" alt="IMG_7203" src="https://github.com/user-attachments/assets/51cc58f8-edf8-4673-947a-7678d6a66eef" /></td>
<td><img width="220" alt="IMG_7204" src="https://github.com/user-attachments/assets/f8484766-9298-47d8-9fcd-fa895e51c916" /></td>
<td><img width="220" alt="IMG_7205" src="https://github.com/user-attachments/assets/900e1b9e-d2af-4979-8da5-30b6d9084d57" /></td>
<td><img width="220" alt="IMG_7206" src="https://github.com/user-attachments/assets/a9baa5ca-fcd8-422e-9a95-9e97ffe4cd25" /></td>
</tr>
</table>

## Next steps
 
- Invite links that open the app and join the house directly, instead of copying a code
- Lock down the Firestore security rules (the database is in open test mode now)
- Move images to Firebase Storage so large photos don't hit document size limits
- Set the door lifetime back from 1 minute to a few hours
- Share with friends through TestFlight
 
## Working with Claude

Most of Memory House was built in conversation with Claude (Anthropic's AI assistant). I was the designer and product owner: I decided what the app should be, how it should look and feel, and when something was good enough. Claude wrote most of the Swift code, wrote it straight into my Xcode project, ran the builds, and helped me debug on my iPhone and iPad.

### How we worked

1. **Idea → HTML prototype → Xcode.** For bigger changes I first asked for a clickable HTML prototype. I reacted to it, and only once I was happy did we move the change into the real app.
2. **Design in Figma when code wasn't enough.** When the gift-wrap patterns drawn in code looked clumsy, I asked Claude to draw 10 patterns in Figma first. After I approved them, they were turned into code.
3. **Test on real devices.** I ran every build on my phone and iPad, then came back with screenshots of what was wrong.
4. **Debug together.** I described the symptom; Claude read the code, the build logs and the Firestore database to find the cause, explained it, and fixed it.

### How I communicated

- **Friendly and encouraging.** I treated Claude like a teammate. I said what I liked as well as what was wrong, for example "this is drawn really well" about the Figma patterns, or "this is good, build it in Xcode". A clear "yes, this works" told Claude what to keep, so the next round built on it instead of starting over.
- **Visual and specific.** I sent screenshots with the problem areas circled, plus reference images ("I like the wobbly outlines in image 1", "make it feel like a polaroid, like image 3"). Pointing at a picture worked much better than describing a style in words.
- **Numbered lists of changes.** After each test round I wrote one message with all my notes as "first… second… third…". That turned each round into a clear checklist.
- **Honest about what didn't work.** I said directly when something looked off: the snow was too stiff, the patterns too busy, the "+" crooked. When a fix didn't work, I said so, and we looked again.
- **Symptoms, not guesses.** For bugs I described what I saw on each device, for example "after taking a photo my phone says *Picked 0* but the iPad says *Picked 1*", and left the diagnosis to Claude.
- **I kept the scope.** I cut features that didn't fit, like lock-screen notifications and a login system, and chose test-friendly values, like a 1-minute countdown instead of hours.
- **Iterating until it felt right.** The handwriting font went through four rounds (Damion → Just Me Again Down Here → Covered By Your Grace → Nanum Pen Script). I asked Claude for name ideas and then chose "Memory House" myself.
- **In my own language.** I wrote in Chinese and kept the app itself in English.

### What I learned about working with an AI

- **Friendly, positive feedback works better.** Keeping the conversation friendly made the collaboration smoother and faster. Telling Claude what was working was as useful as telling it what was wrong: it kept the good parts safe while we fixed the rest.
- **Show, don't tell.** Screenshots and reference images got the right result in far fewer rounds than written descriptions.
- **Ask why, not only for a fix.** Asking "why does the keyboard pop up during the splash?" taught me how SwiftUI stacks views, not just how to patch it.
- **Some problems were outside the code.** A full disk, iCloud moving project files to the cloud, and an untrusted developer certificate all looked like code bugs at first.
- **The AI writes fast, but I still decide.** Claude could produce a lot of code quickly. The parts that make the app *mine*, the concept, the taste, what to cut, still had to come from me.