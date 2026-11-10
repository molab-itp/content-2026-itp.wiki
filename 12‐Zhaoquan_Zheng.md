# Swift Learning Progress

## Week 1

For Week 1, I started learning Swift fundamentals through the first part of *100 Days of SwiftUI*.

I focused on:

- Variables and constants
- Strings and numbers
- Booleans
- String interpolation
- Arrays, dictionaries, sets, and enums
- Type annotations
- `if` statements
- `switch`
- The ternary operator
- `for` loops
- Functions
- Parameters and return values

This week helped me become familiar with basic Swift syntax and how values are stored and changed.

I especially practiced using arrays, loops, random numbers, and functions in my Week 1 Playground assignment.

One concept that became clearer to me was how values can accumulate inside a loop. For example:

```swift
line += symbols[randomInt]
```


## Week 2

For Week 2, I continued learning Swift fundamentals through the next section of *100 Days of SwiftUI*.

I focused on:

- Default parameter values
- Throwing functions
- Error handling with `do`, `try`, and `catch`
- Closures
- Passing functions into functions
- Structs
- Stored and computed properties
- Property observers
- Access control
- Static properties and methods
- Classes
- Inheritance
- Protocols
- Extensions
- Optionals
- Nil coalescing

This week was more challenging because many of the concepts were more abstract than the topics from Week 1.

I spent more time understanding closures, computed properties, and optionals. I also started to understand how Swift handles errors and why functions can use `throw` instead of returning a normal value.


## Week 3

This week I started learning SwiftUI and began applying the Swift fundamentals from the previous two weeks to a real app interface.

I focused on:

- SwiftUI `View`
- `body`
- `VStack`
- `NavigationStack`
- `NavigationLink`
- Creating multiple views
- `@State`
- Arrays
- Random numbers
- `ForEach`
- `LazyVGrid`

The biggest change for me was moving from Playgrounds to SwiftUI.

In a Playground, I usually used `print()` to see the result of my code. In SwiftUI, I started learning how to describe what should appear on the screen using different Views.

For my Week 3 homework, I created a multi-view SwiftUI app called **Random Bunny App**.

The first screen contains a button that navigates to a second screen called `PatternView`.

In `PatternView`, I created an array of visual elements:

```swift
let symbols = ["🐰", "🌸", "✨", "🥕"]
```

I then used a random number to choose an element from the array:

let randomIndex = Int.random(in: 0..<symbols.count)

A loop generates 16 random elements, and LazyVGrid displays them in a 4 × 4 pattern.

For example:

🐰   🌸   🐰   ✨
✨   🥕   🌸   🐰
🥕   🐰   ✨   🌸
🌸   🥕   🐰   ✨

I also added a Generate Again button so the user can create a new random pattern.

This project helped me connect the Swift fundamentals I practiced in the first two weeks, especially arrays, loops, functions, and random numbers, with SwiftUI.

## Week 04

This week I continued working with SwiftUI and learned more about state, timers, navigation, and audio playback.

Some of the main things I practiced were:

- `@State`
- `NavigationView`
- `NavigationLink`
- Creating multiple views
- `Timer.publish()`
- `.onReceive()`
- `@Environment`
- `@Observable`
- `AVAudioPlayer`
- Playing and stopping audio

The biggest new thing for me this week was learning how SwiftUI can respond to time and audio.

For my Week 4 homework, I created a two-page SwiftUI app called **Focus Bunny**.

<img width="230" height="432" alt="截屏2026-09-30 晚上9 54 27" src="https://github.com/user-attachments/assets/12992a09-bf8d-477c-8f88-4233e8453f79" />

The first page is a simple focus timer. It starts at 30 seconds and has three buttons: **Start**, **Pause**, and **Reset**.

I used `@State` to store the remaining time and whether the timer is playing:

```swift
@State var secondsRemaining = 30
@State var isPlaying = false
```

I used a timer that updates every second:

```swift
let timer = Timer.publish(
    every: 1,
    on: .main,
    in: .common
).autoconnect()
```

Then I used `.onReceive()` to decrease the remaining time while the timer is running:

```swift
.onReceive(timer) { _ in
    if isPlaying {
        if secondsRemaining > 0 {
            secondsRemaining -= 1
        }
    }
}
```

The Start, Pause, and Reset buttons change the state of the timer:

```swift
Button("Start") {
    isPlaying = true
}

Button("Pause") {
    isPlaying = false
}

Button("Reset") {
    secondsRemaining = 30
    isPlaying = false
}
```

The app also has a second page called **Focus Sounds**.

<img width="233" height="431" alt="截屏2026-09-30 晚上9 54 35" src="https://github.com/user-attachments/assets/11c73469-fb54-4db7-a78f-92784e85bbac" />

I used `NavigationLink` to move from the timer page to the sound page:

```swift
NavigationLink(destination: SoundView()) {
    Text("Focus Sounds")
}
```

On the second page, the user can play or stop a rain sound.

I used `AVAudioPlayer` to load and play a local `.mp3` file:

```swift
func play() {
    player = loadBundleAudio("rain.mp3")
    player?.numberOfLoops = -1
    player?.play()
}

func stop() {
    player?.stop()
}
```

I also practiced sharing data between views using `@Environment`:

```swift
@Environment(AudioDJ.self) var audioDJ
```

The Play and Stop buttons call the audio functions:

```swift
Button("Play") {
    audioDJ.play()
}

Button("Stop") {
    audioDJ.stop()
}
```

This project helped me understand how SwiftUI state can control things that change over time instead of only displaying static content.

It also helped me understand how multiple views can share the same data and functions through the environment.

Compared with my Week 3 project, this app feels more interactive because it responds to both **time** and **audio**.

## Week 05

This week I continued developing my **Focus Bunny** navigation app from Week 04.

For this week's homework, I incorporated ideas from the class demos into my existing app instead of creating a completely new project.

<img width="255" height="425" alt="截屏2026-10-06 晚上7 11 02" src="https://github.com/user-attachments/assets/313a4fea-f6db-4e00-ab30-380cf54738e5" />


The main class demos I used were:

- `05-AppStorageDemo`
- `05-TimerDemo`

### AppStorage

The biggest new thing I learned this week was `@AppStorage`.

I used `@AppStorage` to save the number of focus sessions:

```swift
@AppStorage("focusSessions") var focusSessions: Int = 0
```

I display the saved number on the main page:

```swift
Text("Focus Sessions: \(focusSessions)")
    .font(.title2)
```

I also added two buttons so the user can increase or decrease the number of sessions:

```swift
HStack {
    Button("+ Session") {
        focusSessions += 1
    }
    .frame(width: 100, height: 40)
    .background(Color.gray)
    .foregroundColor(Color.white)
    .cornerRadius(20)

    Button("- Session") {
        focusSessions -= 1
    }
    .frame(width: 100, height: 40)
    .background(Color.gray)
    .foregroundColor(Color.white)
    .cornerRadius(20)
}
```

The important difference I noticed between `@State` and `@AppStorage` is that the value stored with `@AppStorage` remains after I stop and reopen the app.

For example, if the user changes:

```text
Focus Sessions: 0
```

to:

```text
Focus Sessions: 3
```

the app still shows `3` after it is closed and opened again.

### Timer Interaction

I also incorporated an interaction from the `05-TimerDemo`.

In the class example, tapping the timer increases the time. I added the same idea to my Focus Bunny timer.

```swift
Text("\(secondsRemaining)")
    .font(.system(size: 80))
    .onTapGesture {
        secondsRemaining += 10
    }

Text("Tap on time to increase")
    .foregroundColor(.gray)
```

Now the user can tap the displayed time to add 10 seconds.

For example:

```text
30 → 40 → 50 → 60
```

### Timer Buttons

I also adjusted the visual style of the existing Start, Pause, and Reset buttons using properties shown in the Timer demo.

```swift
HStack {
    Button("Start") {
        isPlaying = true
    }
    .frame(width: 80, height: 40)
    .background(Color.black)
    .foregroundColor(Color.white)
    .cornerRadius(20)

    Button("Pause") {
        isPlaying = false
    }
    .frame(width: 80, height: 40)
    .background(Color.black)
    .foregroundColor(Color.white)
    .cornerRadius(20)

    Button("Reset") {
        secondsRemaining = 30
        isPlaying = false
    }
    .frame(width: 80, height: 40)
    .background(Color.black)
    .foregroundColor(Color.white)
    .cornerRadius(20)
}
```

This helped make the timer controls more visually consistent while keeping the code simple.

### Current App Structure

The app now includes:

- A focus timer
- Start, Pause, and Reset controls
- Tap the timer to add 10 seconds
- Focus session tracking with `@AppStorage`
- Saved session data after reopening the app
- Navigation to a second page
- Rain sound playback
- Play and Stop audio controls

The basic navigation structure from Week 04 is still the same:

```text
Focus Bunny
    ↓
Focus Timer
    ↓
Focus Sessions
    ↓
Focus Sounds
```

### What I Learned

This week I practiced:

- `@AppStorage`
- Saving simple user data
- The difference between `@State` and `@AppStorage`
- `.onTapGesture`
- Updating a timer through user interaction
- Reusing ideas from class demos in an existing SwiftUI project
- Continuing to improve a navigation app instead of starting over
- Using `.frame()`
- Using `.background()`
- Using `.foregroundColor()`
- Using `.cornerRadius()`

The most useful thing I learned was that `@AppStorage` can save small pieces of user data very easily.

Before this week, most of the values in my app reset when the app restarted. Now the Focus Sessions value can persist between app launches.

I also learned that I can take a small interaction from a class demo, such as tapping the timer to add time, and adapt it to my own project without changing the overall app structure.

## Week 06

This week I continued developing my **Focus Bunny** app from previous weeks.

For Week 06, I focused on saving and restoring data using JSON. I also continued practicing Swift fundamentals and reused techniques from the class demos.

<img width="237" height="461" alt="截屏2026-10-11 下午2 21 53" src="https://github.com/user-attachments/assets/fe603335-a1a2-47ab-a5f9-dbf274551fc6" />



### Progress

I added a new feature called **Bunny Focus Log**.

Each time the user adds a focus session to the log, the app creates a `FocusRecord`:

```swift
struct FocusRecord: Identifiable, Codable {
    var id = UUID()
    var seconds: Int
}
```

For example:

```text
🥕 30 seconds
🥕 40 seconds
🥕 50 seconds
```

I used an array to store the focus records:

```swift
@State var focusRecords: [FocusRecord] = []
```

The user can add the current timer value to the log:

```swift
Button("Add to Focus Log") {
    focusRecords.append(
        FocusRecord(seconds: secondsRemaining)
    )
}
```

I used `ForEach` to display the saved focus records on the screen:

```swift
ForEach(focusRecords) { record in
    HStack {
        Text("🥕")
        Text("\(record.seconds) seconds")
    }
}
```

### JSON Saving and Loading

I used the JSON saving and loading approach from the Week 06 class demos.

The app can now:

- Save the Bunny Focus Log as JSON
- Clear the current log
- Restore the saved log from the JSON file

The saved file is:

```text
focusRecords.json
```

I used:

```swift
JSONEncoder()
```

to convert the Swift data into JSON.

I used:

```swift
JSONDecoder()
```

to convert the JSON file back into Swift data.

The app has three data controls:

```text
Save
Clear
Restore
```

This made it easy to test whether the saved data was actually being restored.

For example:

```text
1. Add several focus records
2. Save the log
3. Clear the log
4. Restore the log
5. The previous records appear again
```

### Current App

The app now includes:

- Focus timer
- Start, Pause, and Reset controls
- Tap the timer to add 10 seconds
- Focus Sessions using `@AppStorage`
- Bunny Focus Log
- JSON Save and Restore
- Rain sound playback
- Navigation between the timer and sound page

### Problems

One issue I encountered was a warning in Xcode when reading the JSON file:

```text
'init(contentsOfFile:)' was deprecated in iOS 18
```

The code still works, but Xcode recommends a newer version of this API.

For this assignment, I kept the same approach used in the class JSON demo so I could better understand the class example before changing it.

Another challenge was deciding what data would be meaningful to save.

Instead of only saving one number, I decided to save individual focus records so the saved data became part of the actual app experience.

### Plans

Next, I would like to continue improving Focus Bunny without making the project too complicated.

Possible next steps are:

- Improve the Focus Log
- Explore saving more information about each focus session
- Continue improving navigation
- Continue practicing Swift fundamentals
- Explore more SwiftUI examples from class


### What I Learned

This week I learned more about persistent data.

In Week 05, I used `@AppStorage` to save a simple value.

In Week 06, I learned how to save a collection of custom data using:

```text
Codable
JSONEncoder
JSONDecoder
FileManager
```

I also learned how `Identifiable` and `ForEach` can be used together to display a collection of saved records.

The Bunny Focus Log helped me understand how saved data can become part of an app feature instead of only being used as a technical exercise.

# Week 07 – Photo Media

## Project: Pet Mood Studio

This week I created a new SwiftUI app called **Pet Mood Studio**, based on the photo manipulation techniques from the class Instafilter example.

The app allows the user to select a pet photo from their photo library and apply different visual filters based on the pet's "mood."

<img width="293" height="577" alt="截屏2026-10-21 上午11 53 49" src="https://github.com/user-attachments/assets/e96ff686-2e6f-441d-99a1-ac8c1619fc10" />


### Features

- Select a photo using `PhotosPicker`
- Display the selected image in the app
- Apply Core Image filters to the photo
- Choose between five different pet moods:
  - 😇 Angel – Sepia Tone
  - 😈 Chaos – Pixellate
  - 😴 Sleepy – Gaussian Blur
  - 👑 Royal – Vignette
  - 🌀 Weird – Crystallize
- Adjust the filter strength using an Intensity slider
- Display the currently selected mood
- Share the processed image using `ShareLink`

## Progress

I started with a new SwiftUI project instead of continuing my previous Focus Bunny app.

First, I added `PhotosPicker` so the user could choose an image from the photo library.

Then I used Core Image to process the selected image. I experimented with several filters from the class example and connected each filter to a different pet mood.

I also added an Intensity slider so the user can change how strong the visual effect is.

Finally, I added `ShareLink` so the edited image can be shared from the app.


## What I Learned

I learned how to:

- Access photos using `PhotosPicker`
- Use Core Image filters
- Change filter parameters with a Slider
- Check which input settings a filter supports
- Update an image when the selected filter changes
- Share an edited image with `ShareLink`

I also learned more about the difference between `UIImage`, `CIImage`, and SwiftUI `Image`.




# Week08 — Video Media

### Progress

This week, I explored video media by building on the class `CameraRecorder` example.

I created **Pet Trailer Studio**, a small app that turns a pet video into a three-act mini movie trailer.

The app uses the live camera preview, Core Image filters, video recording, and saving to the Photo Library from the class example. I changed the interaction so that the user follows a guided story instead of manually choosing filters.

The trailer has three scenes:

- **Act 1 — Innocent**  
  “Everything seemed normal...”

- **Act 2 — Chaos**  
  “Then everything went wrong.”

- **Act 3 — The Escape**  
  “And somehow... they got away.”

When the user presses **Start Trailer**, the app starts recording and automatically applies the first visual effect.

The user can press **Next Scene** to continue the story while the same video is still recording. Each scene automatically changes to a different filter.

At the end, **Finish Trailer** stops the recording and saves the finished video to the Photo Library.

I also worked on the visual design of the app. I used **AI as a visual design assistant** to help me improve the layout, visual hierarchy, spacing, colors, and overall style.

I also created a separate `TrailerStyles.swift` file for some of the visual styling, so I could adjust the appearance without changing too much of the original camera and recording code.

---

### Problems / Challenges

One challenge was understanding which parts of the original `CameraRecorder` example were responsible for the camera, filters, and video recording.

The AVFoundation code is more complicated than the SwiftUI code I have worked with before, so I tried not to change the lower-level camera and recording code.

Instead, I focused more on changing the interaction and interface while keeping the original recording system working.

I also saw an Xcode warning related to the older `videoOrientation` API. Since the original class example still works correctly on my iPhone, I kept the existing code instead of changing the AVFoundation implementation.

Another challenge was making the project feel different from the original filter camera example.

At first, I only changed the filter names into different pet moods, but it still felt too similar to the original example. I then changed the interaction into a three-act storytelling experience, which made the project feel more like its own app.

---

### What I Learned

This week I learned more about how a live camera app can combine:

- live camera input
- real-time Core Image filters
- video recording
- saving videos to the Photo Library
- different SwiftUI interface states

I also learned that changing the **interaction structure** can make an app feel very different even when the underlying technical system stays mostly the same.

Separating some of the visual styling into another Swift file also helped me understand how UI design and app functionality can be organized separately.

---


# Week09 


<img width="343" height="680" alt="截屏2026-11-03 晚上7 50 06" src="https://github.com/user-attachments/assets/4dfa6fb4-6dc6-45e5-a140-feeff881bfa2" />

### Progress

This week, I worked on **Option 1** and built the class `MakeItSo` Firebase tutorial app.

I created my own Firebase project and connected the MakeItSo app to my own Cloud Firestore database.

I replaced the original `GoogleService-Info.plist` with the configuration file from my own Firebase project.

After setting up Firestore, I tested the app by adding a reminder and confirmed that the data appeared in my Firestore database.

I then customized the tutorial into a small app called **Pet Care Tasks**.

I kept the original Firebase and reminder logic from the class example, but changed the content and added a few small features.

My changes include:

- Changed the title from **Reminders** to **Pet Care Tasks**
- Changed **New Reminder** to **New Pet Task**
- Added quick-add buttons for:
  - 🍚 Feed
  - 💧 Water
  - 🐾 Walk
- Added a task counter
- Added a pet name using `@AppStorage`
- Added an empty state message when there are no tasks

The quick-add buttons use the existing `addReminder()` function from the tutorial, so I did not change the Firestore structure.

---

### Problems / Challenges

One challenge was setting up my own Firebase project and connecting it to the existing MakeItSo project.

The original project already included Firebase packages and Firebase initialization code, so I had to understand which setup steps were already completed and which parts I needed to replace.

I also had to replace the original `GoogleService-Info.plist` with the one from my own Firebase project.

Another issue was that Xcode Preview crashed because Xcode could not write to the DerivedData folder. The actual app still ran correctly in the simulator, so I continued testing with the simulator instead of relying on Preview.

I also tried to avoid changing the more complicated Firebase code. Most of my changes were made in the SwiftUI interface and reused the functions already provided by the tutorial.

---

### What I Learned

This week I learned more about the difference between saving data locally and saving data remotely in the cloud.

I learned that Firestore can store reminder data outside of the device, and the app can read and update that data through Firebase.

I also learned more about the role of:

- `GoogleService-Info.plist`
- `FirebaseApp.configure()`
- Cloud Firestore
- Firebase project configuration

I also learned that I can reuse existing app functions to create new interactions without changing the underlying database structure.

For example, my Quick Add buttons still use the original:

`viewModel.addReminder()`

function from the MakeItSo tutorial.


# Week 10: Project Proposal: Object Orchestra

## Concept

During this semester, I've been learning how to work with photos, audio, and interactive interfaces in SwiftUI. I started thinking about how I could combine these features to create something more playful.

I was interested in the idea that almost everything around us can make a sound, but we don't usually think of everyday objects as musical instruments.

My idea is to create an iOS app called **Object Orchestra**, where users can turn everyday objects into their own musical instruments by taking photos and recording sounds.

Instead of using traditional instruments, users can make music with things they find around them, like coffee cups, keys, books, or anything else that makes an interesting sound.

## How It Works

Users start by taking or selecting a photo of an object, then recording a short sound made by that object.

The app turns the photo into an interactive sound pad. Whenever users tap the photo, they hear the sound they recorded.

Users can add multiple objects to create their own little orchestra and experiment with different combinations of sounds.

I also want to explore a simple looping feature that allows users to arrange sounds into short rhythms and play them repeatedly.

Users will be able to save their collections and come back to play with them later.

## Problem & Opportunity

Music creation can feel intimidating for people who don't know how to play instruments or use music production software.

But making sounds is something everyone can do. Even simple objects around us can produce interesting rhythms and textures.

I think there's an opportunity to make music creation more accessible by connecting it to things people already have around them.

Instead of learning complicated music tools, users can start experimenting immediately with familiar objects.

## Design Goal

My goal is not to build a professional music production app, but to create a fun and intuitive experience that encourages people to experiment with sound.

I want the interaction to be simple enough that users can understand it without much explanation: take a photo, record a sound, and tap to play.

Through this project, I want to explore how SwiftUI, audio recording, and photography can work together to turn everyday objects into playful digital instruments.

If time allows, I would also like to experiment with simple rhythm loops and visual feedback that responds to the sounds.

## Plans

**Week 11:** Start coding the app. Test audio recording and playback on my iPhone, and build the basic interface for adding objects.

**Week 12:** Complete the main features, including photo selection, sound recording, and interactive sound pads. Test the first working version with users.

**Week 13:** Improve the app based on feedback. Add local saving and experiment with simple rhythm loops if time allows. Prepare the final presentation.

**Week 14:** Final Presentation.

```



