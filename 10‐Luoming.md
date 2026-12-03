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