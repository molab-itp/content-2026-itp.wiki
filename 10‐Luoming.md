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

<head></head><h1 data-lfile-container="33a18eb5-9b02-4822-9786-3b26166f84aa" data-lfile-clip="af29c895b32157f706912a1a2f6b9fdf" data-pm-slice="0 0 []" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Memory House</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><time data-ts="&quot;2026-12-10&quot;" data-chip="date" class="ldoc-chip" data-atom="date" datetime="2026-12-10">Dec 10, 2026</time><span class="Apple-converted-space"> </span>·<span class="Apple-converted-space"> </span><span data-atom="mention" data-principal="u_w3UwycjYFelOMoBr7DQ9pw" data-mention-id="u_w3UwycjYFelOMoBr7DQ9pw" class="ldoc-mention">@Emily</span></p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Memory House is an iOS app where a group of friends shares one hand-drawn house with 20 wrapped doors. Each door hides a photo that one friend uploaded, and only the<span class="Apple-converted-space"> </span><em>other</em><span class="Apple-converted-space"> </span>friends can tear it open.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The idea comes from Christmas blind boxes and advent calendars: the fun is not knowing what is behind the door. Once a door is torn open, a countdown starts. When it runs out, the photo leaves the house and stays in the shared album, so the house keeps making room for new memories.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Built with SwiftUI and Firebase Firestore for the molab course at NYU ITP (2026).</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">How it works</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Open the app.</strong><span class="Apple-converted-space"> </span>A gift box drops in, wiggles, loses its bow and tears in half with confetti. Then you type your name. There is no account or password.</li><li><strong>Build or join a house.</strong><span class="Apple-converted-space"> </span>Building a house gives you a 6-character room code. Friends join by typing that code. A house holds up to 20 doors.</li><li><strong>Add photos.</strong><span class="Apple-converted-space"> </span>Take a photo with the camera or pick several from your library. Photos fill empty doors first come, first served. Extra photos wait in a queue until a door frees up.</li><li><strong>Tear open a friend's door.</strong><span class="Apple-converted-space"> </span>Tap a wrapped door, or shake the phone to tear a random one. Your own photos show as small thumbnails that only you can see.</li><li><strong>React.</strong><span class="Apple-converted-space"> </span>Like the photo, save it to your Photos, or leave a short note. The friend who posted it gets a sticky-note pop-up in the app.</li><li><strong>Let it go.</strong><span class="Apple-converted-space"> </span>A countdown starts at the first tear. When it ends, the photo leaves its door and lives on in Our album, with its notes.</li></ol><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Key features</h2>
Feature | What it does
-- | --
Shared house | One house per friend group, 20 doors, synced live on every phone
Tear to open | Drag or tap to rip the wrapping in two; only friends' photos can be opened
Shake to open | Shaking the phone tears a random unopened door, with a burst of haptics
Countdown | After the first tear the photo stays on its door for a limited time (1 minute in test builds), then leaves
Photo queue | More photos than free doors? The extras wait and move in when a door empties
Likes, saves, notes | Like a photo, save it straight to Photos, or stick a note on it
Reaction pop-ups | A sticky note slides in when a friend likes or comments on your photo
Albums | Our album keeps every opened photo as a polaroid; My album filters your uploads by All, On the house, Waiting and Gone
Members | See who is in the house; the owner can remove people; "+" shares the room code
House settings | Pick the house's wrap colours, turn falling snow on or off, change your name, delete or leave the house

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The main lesson: in a live, shared app, the hard part is not the screens but keeping every phone's view of the data consistent.</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Next steps</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Invite links that open the app and join the house directly, instead of copying a code</li><li>Lock down the Firestore security rules (the database is in open test mode now)</li><li>Move images to Firebase Storage so large photos don't hit document size limits</li><li>Set the door lifetime back from 1 minute to a few hours</li><li>Share with friends through TestFlight</li></ul>
