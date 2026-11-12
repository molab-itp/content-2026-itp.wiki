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

For my final project, I want to create a **Memory Map**, an iPhone app that connects personal memories with specific places.

When the user visits a place, they can take or choose a photo, select a mood, and write a short note. The app will turn these elements into a small digital sticker or postcard and pin it to that location on a map.

Over time, the map becomes a visual collection of places, emotions, and memories — showing not only **where the user has been, but how those places were experienced and remembered**.

I think this works well as a mobile project because the phone is already part of the experience of moving through a place. It can use location, photos, touch interaction, and eventually cloud storage to record a memory in the moment.

## Main Experience

The basic interaction would be:

**Visit a place → Add a photo → Choose a mood → Write a short note → Create a memory sticker → Pin it on the map**

Main features:

- A map displaying saved memories
- Current location using MapKit / CoreLocation
- Photo selection or camera
- Mood emoji and short note
- A custom sticker or postcard for each memory
- A detail view with the full photo, mood, note, location, and date
- Local storage first, with Firebase as a possible extension
![alt](
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/3afdcaae-e0cf-4f47-9c87-b510f39b8b6c" />
)

## Work Plan

### Week 10
- Finalize the concept and user flow
- Research MapKit and CoreLocation
- Create the initial Xcode project

### Week 11
- Build the basic map
- Get current location
- Add and display simple memory pins

### Week 12
- Add photo, mood, and note input
- Connect each memory to a location

### Week 13
- Design the memory sticker
- Save and reload memories
- Build the memory detail view

### Week 14
- Refine the UI
- Test and fix bugs
- Prepare final documentation and presentation

## Feedback & Possible Extensions

After discussing the idea, I also started thinking about several possible extensions:

- Add multiple memories to the same place over time
- Include short ambient sound recordings
- Unlock some memories only when returning to the location
- Explore an anonymous shared emotional map
- Change sticker styles based on different moods

For the final project, I want to focus first on making the personal Memory Map work well before adding these extra features.