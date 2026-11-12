## Week 01 – Swift Fundamentals

### Notes
- Learned that `let` is used for constants, while `var` is used for values that can change.
- Practiced basic data types: `String`, `Int`, `Double`, and `Bool`.
- Learned that arrays store multiple values and use indexes starting from 0.
- Practiced `if` statements for checking conditions and choosing different actions.
- Learned that `1...5` includes 5, while `1..<5` stops before 5.
- Practiced `for` loops to repeat code several times.
- Learned how to create simple functions with `func` and call them later.
- Used `Int.random()` to randomly choose symbols in my text art Playground.

Still getting used to Swift syntax and Xcode Playground, especially ranges and function syntax.

## Week 02 – Swift Fundamentals

### Notes
- Learned how multiline strings `""" """` can store ASCII art across multiple lines.
- Practiced nested `for` loops to generate rows and columns of text.
- Learned how `randomElement()` can randomly select values from an array.
- Practiced using function parameters, such as `width` and `lines`, to control the output.
- Used functions to separate different parts of the program, such as generating the sky and showing the city.

### Issues
- Still getting used to nested loops and understanding how the inner and outer loops work together.
- Function parameters are becoming clearer, but I still need more practice writing them from scratch.

## Week 03 – SwiftUI

### Notes
- Started learning the basic structure of a SwiftUI app and how View works.
- Practiced using VStack, ZStack, Text, Image, and Button to build a simple interface.
- Learned how @State can update the UI when a value changes.
- Used NavigationStack and NavigationLink to create a simple multi-view app.
- Built a Random Animal app using arrays and random numbers to generate different animals, decorations, and colors.

## Week 04 – SwiftUI Audio

### Notes
- Built a two-page SwiftUI app called MoodSound.
- Used @State to store the selected mood and pass it to another view.
- Learned how to add local audio files to an Xcode project.
- Used AVFoundation and AVAudioPlayer to play and stop audio.
- Connected different moods with different sound files.
- Got more familiar with NavigationStack, NavigationLink, and passing data between views.

## Week 05 – Local Data and Sensors

### Notes
- Learned that @Binding allows two views to share and update the same value.
- Learned how @AppStorage can save simple data locally so it remains after restarting the app.
- Explored how iPhone sensors can detect device motion, orientation, and vibration.
- Looked at the Bubble Level and Seismometer examples to understand how sensor data can control a SwiftUI interface.
- Learned that some app data only exists in memory, while other data can be stored locally.
- Explored simple SwiftUI shapes and animations.

## Week 06 – Local Data and JSON

### Notes
- Learned how JSON can be used to save and restore data locally in an app.
- Used JSONEncoder to convert Swift data into JSON.
- Used JSONDecoder to load JSON data back into Swift.
- Learned the difference between temporary @State data and data saved to a local file.
- Added a mood history to MoodSound and saved the history as a JSON file.
- Practiced using arrays to store multiple mood values.
- Looked at how the class demo separates the View from the data model using Document and @Environment.

## Week 07 – Photo Media

### Notes
- Learned how to use PhotosPicker to access photos from the photo library.
- Built a Photo Blend app based on the Week 07 photo demos.
- Used ZStack, opacity, and blend modes to combine two photos.
- Added a slider to control the blend amount between the two images.

## Week 08 – Video Media

### Notes
- Learned how to use `AVPlayer` and `VideoPlayer` to play video in SwiftUI.
- Built a simple VideoLab app with playback speed controls.
- Added Normal, Warm, and Dark visual styles.
- Practiced showing the selected playback speed and visual style in the UI.
- Used a local test video to test video playback in the Simulator.

## Week 09 – Firebase and Cloud Data

### Notes
- Learned the difference between local data and cloud data.
- Used the `09-MakeItSo` class project as a reference.
- Created my own Firebase project and connected it to the iOS app.
- Set up Cloud Firestore and tested adding and updating reminders.
- Verified that reminders remained available after restarting the app.
- Learned how `GoogleService-Info.plist` connects the iOS app to Firebase.

# Final Project Proposal – Memory Map

## Concept

For my final project, I want to create a **Memory Map**, an iPhone app that allows users to record personal memories connected to specific places.

When the user visits a place, they can take or choose a photo, select a mood, and write a short note about how they felt or what they experienced there. The app will combine these elements into a small digital sticker or postcard and pin it to that location on a map.

Over time, the map will become a visual collection of places, emotions, and memories. Instead of only showing where the user has been, I want the map to show **how those places were experienced and remembered**.

My main question is:

**How can a map represent not only where we have been, but also how we felt and what we remember about those places?**

## Why Mobile?

I think this project makes sense as a mobile app because the phone is already with us when we move through different places.

The project can use several mobile-specific features:

- Location to identify where a memory was created
- Camera or photo library to add an image
- Touch interaction to create and explore memories
- MapKit to connect memories to physical locations
- Local or cloud storage to save memories over time

The idea is to make recording a memory feel connected to the actual moment and place where it happened.

## Main Features

### 1. Memory Map
The main screen will display a map with saved memories pinned to different locations.

### 2. Add a Memory
The user can create a new memory by adding:

- A photo
- A mood emoji
- A short written note
- Current location
- Date

### 3. Memory Sticker
Each memory will be displayed as a small visual sticker or postcard.

The sticker could include the photo, mood, and part of the written note. I want the memories to feel more personal and visual than normal map pins.

### 4. Memory Detail
Tapping a memory on the map will open a larger view showing the full photo, mood, note, location, and date.

## Technical Approach

I plan to build the project using SwiftUI and reuse concepts from previous class exercises.

Possible frameworks and techniques include:

- **SwiftUI** for the interface and navigation
- **MapKit** for the map and memory pins
- **CoreLocation** for the user's current location
- **PhotosPicker** or camera access for adding photos
- **JSON or Firebase** for saving memory data
- SwiftUI views and overlays for creating the sticker-style visual design

I want to first make the project work with basic local data before adding more complicated cloud or multi-user features.

## Possible Future Development

If the basic version works well, I am interested in exploring a shared or anonymous emotional map.

For example, users could see the moods that different people have associated with the same location without seeing usernames or personal profiles.

A place could gradually develop a collective emotional layer, such as:

- 😊 Happy
- 😌 Calm
- 😵 Stressed
- 🥲 Nostalgic

However, this would be an additional feature after the personal Memory Map is working.

## Week-by-Week Work Plan

### Week 10
- Finalize the project concept
- Research MapKit and CoreLocation examples
- Sketch the main user flow and interface
- Create the initial Xcode project

### Week 11
- Build the basic map interface
- Get the user's current location
- Test adding simple pins to the map

### Week 12
- Add the memory creation flow
- Add photo selection
- Add mood selection and short notes
- Connect a memory to a location

### Week 13
- Design the memory sticker / postcard view
- Save and reload memories
- Build the memory detail page
- Test the full interaction flow

### Week 14
- Refine the UI and visual design
- Fix bugs and edge cases
- Test the app with multiple memories and locations
- Prepare the final presentation and documentation

## Questions / Challenges

Some things I still need to explore are:

- The best way to display custom memory stickers on a MapKit map
- Whether to save images locally or use Firebase
- How much information should appear directly on the map without making it visually crowded
- How to make the sticker design feel personal while still keeping the map readable
- Whether the final version should remain a personal memory map or include a small multi-user feature

## Feedback & Possible Extensions

- Add multiple memories to the same place over time.
- Include short ambient sound recordings.
- Unlock some memories only when returning to the location.
- Explore an anonymous shared emotional map.
- Change sticker styles based on different moods.
