:))))

## Week 01

- Homework: [Generative Text Art Playground](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%201/MyPlayground.playground)
- Learning record: [Week 01 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%201/Part1_Learning_Record.md)

The Playground generates a TIFFANY text pattern using variables, arrays, loops, conditions, and functions. The learning record covers Swift basics, including types, collections, control flow, functions, and closures, with comparisons to p5.js and JavaScript.

Code notes: Swift checks types more strictly than JavaScript. Parameter labels, range syntax, and trailing closures need attention. The record includes the study hours and questions for each topic.

## Week 02

- Homework: [ASCII Pumpkin Playground](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%202/MyPlayground.playground)
- Learning record: [Week 02 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%202/Learning_Record.md)

The Playground combines multi-line strings into an ASCII pumpkin. It uses ***split***, ***map***, ***max***, and loops to measure the body width, center the stem, and print the completed image. The learning record also covers structs, computed properties, access control, and value types.

Code notes: multi-line strings preserve the layout of the text art. The record documents an invalid escape sequence and explains how escaping backslashes fixes it. It also compares Swift structs with JavaScript objects.

## Week 03

- Homework: [Pattern Try](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%203/Pattern%20Try)
- Learning record: [Week 03 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%203/Learning_Record.md)

The app draws a random arc pattern that grows from the center. ***Canvas*** and ***TimelineView*** draw and animate the pattern, while a ***@State*** value and a button switch between two views.

Code notes: a mismatched view name caused a build error because the app entry point still called ***ContentView()***. The learning record explains the fix and the difficulty of reading nested closures. The next step is to get more comfortable with SwiftUI syntax and navigation.

## Week 04

- Homework: [Study Timer](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%204)
- Learning record: [Week 04 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%204/Learning_Record.md)

The project is a two-page SwiftUI app with Home and Timer pages. It uses ***NavigationStack*** and ***NavigationLink*** for navigation, ***@State*** for the seconds and running flag, and ***Timer.publish*** with ***.onReceive*** to count seconds. The timer supports Start, Pause, Resume, and Reset.

Code notes: pausing changes the running flag so timer events no longer increase the count. Integer division and remainder format the count as minutes and seconds. The timer state is temporary and is not saved after the app closes.

## Week 05

- Homework: [Study Timer Storage](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%205)
- Learning record: [Week 05 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%205/Learning_Record.md)

The project adds a Settings page to the Week04 navigation app. ***@AppStorage*** saves a name locally, and Home displays a greeting using the same storage key. ***$userName*** binds the TextField to the saved value. The name persists between app launches, while the timer continues to use temporary ***@State*** values.

Code notes: the storage key and variable name have different roles. The two views access the same saved value through the shared key; they do not directly access each other's private variables.

### Final Project Direction

For my final project, I want to explore phone portability and sensor capabilities as two main differences from desktop experiences. One possible direction is a small everyday assistant app that uses phone sensors to provide practical tools for daily life.

## Week 06

- Homework: [Study Timer Records](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%206)
- Learning record: [Week 06 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%206/Learning_Record.md)

### Progress

The app adds Save Session and History to the Week05 timer. A ***StudyRecord*** stores an ID, a date, and a duration in seconds. ***Codable***, ***JSONEncoder***, and ***JSONDecoder*** save and restore the records through ***studyRecords.json*** in the app's Documents directory. The timer receives the shared records array through ***@Binding***, and History displays the newest saved sessions first.

### Code Notes

A missing file on the first launch means an empty history. An unreadable existing file disables saving to protect its contents. A failed save keeps the current timer value. The shared array is updated only after a successful write. The iOS target compiled successfully, and file-based checks verified saving and reloading multiple records and handling read/write failures.

### Next Steps

Continue connecting Swift fundamentals to app data models and explore which local records would be useful for a sensor-based everyday assistant. The main distinction is between temporary timer state, a simple name setting stored with ***@AppStorage***, and a saved array of sessions stored in JSON.

## Week 07

- Homework: [Photo Compare](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%207)
- Learning record: [Week 07 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%207/Learning_Record.md)

### Progress

The app follows [07-Instafilter](https://github.com/molab-itp/07-Instafilter): ***PhotosPicker*** selects an image, ***loadTransferable*** loads its data, and Core Image applies a filter. My variation keeps one sepia effect and adds a Show Original toggle, an intensity percentage, and a reset button. ***ShareLink*** shares the edited photo.

### Problems and Code Notes

The original and edited images need separate state so comparison does not overwrite either version. Every slider update processes the original input. Orientation metadata is applied before filtering, and an older photo download is ignored if a different selection is already active. The iOS target compiled successfully. Interactive selection, filtering, and sharing still need a device or Simulator check.

### Plans and Questions

Continue exploring the everyday-assistant idea. Apple's [device-motion guide](https://developer.apple.com/documentation/coremotion/getting-processed-device-motion-data) provides orientation and gravity data for a possible level tool. The [Photos picker sample](https://developer.apple.com/documentation/photokit/bringing-photos-picker-to-your-swiftui-app) suggests attaching a reference photo to a saved measurement. The next question is whether that photo would make the tool more useful.

## Week 08

- Homework: [Grid Camera](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%208)
- Learning record: [Week 08 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%208/Learning_Record.md)

### Progress

The project adapts [08-CameraRecorder](https://github.com/molab-itp/08-CameraRecorder) into a nine-region camera. One continuous scene uses nine shuffled effect choices, including Normal. The arrangement stays fixed until Shuffle Filters is pressed. The preview and silent MP4 recording use the same composed image. Finished recordings can be saved to Photos or shared.

### Problems and Code Notes

A nested loop calculates the regions. ***cropped(to:)*** and ***composited(over:)*** combine the filtered regions at their original positions. Integer boundaries avoid gaps when frame dimensions are not divisible by three. Camera and writer work run on one serial queue, while the visible properties update on the main queue. Running on an iPhone requires selecting a development team under Signing & Capabilities.

The iOS target compiled successfully. Checks cover random arrangements, region coverage without overlaps, and composed image dimensions. Visual camera behavior, recording performance, and saving to Photos still need device verification.

### Plans and Questions

Continue researching a portable everyday assistant using phone sensors. A simple level tool could use orientation and gravity data from [Core Motion](https://developer.apple.com/documentation/coremotion/getting-processed-device-motion-data). A camera reference could accompany a saved measurement. The next question is which everyday task would benefit from combining these features.

## Week 09

- Homework: [Peer Help Lobby](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%209)
- Learning record and proposal: [Week 09 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%209/Learning_Record.md)

### Progress

I customized the class MoLobby with Need Help, Can Help, and Share Status buttons. Each opens a text form, and categories display as 🙋, 🤝, or 💬 while names remain visible. Each submission now creates an independent post, so one person can keep several messages. Posts appear newest first with a time and date.

I asked ChatGPT how to keep several messages from the same person and learned to give each post its own ID. The new ***PostModel*** and posts collection extend the class example. ***addPost*** and ***observePostsStart*** adapt the teacher's dictionary-based ***setData*** and ***addSnapshotListener*** patterns.

### Problems

The updated iOS target compiled successfully. An isolated cloud test confirmed separate posts from one author and reads by a second client. Temporary test documents and accounts were deleted afterward. A full two-client UI synchronization check has not been completed.

The classroom repository disables forking and returned HTTP 403. The modified source remains on a local ***Tiffany*** branch; the public homework repository contains the documentation. The required personal fork submission still needs the instructor to enable forking.

### Plans and Questions

Test the independent-post feed on two clients and resolve the fork submission. For the final project, I plan to explore how environmental sounds, location, and personal feelings can form a sound mood map. I need to test whether AI descriptions of ambient recordings are useful and how to keep users' own feelings clear in the interface.

### Final Project Proposal — First Draft

**Working Title: Sound Mood Map**

#### Introduction

I want to create an iPhone app that combines environmental sound recordings, a map, and AI to help people record their emotional connections to different places.

We often use photographs to remember a place, but sound can also bring back memories. Subway announcements, conversations on campus, or wind in a park can become connected to how we felt at a particular moment. Users will collect these sounds, add their feelings, and gradually build a personal sound and mood map.

The same place can feel different at different times, and the same sound can mean different things to different people. AI will suggest descriptions of the sound's atmosphere, while users will describe or confirm their own emotions.

The project uses the phone's portability, microphone, and location capabilities so people can make a record while they are experiencing a place.

#### Main Features

1. **Record environmental sounds:** Users can record and preview a short sound clip from a street, studio, park, or another everyday setting.
2. **Save the place and time:** Each recording includes its location and time, connecting the sound to a particular moment.
3. **Generate an AI description:** AI will attempt to describe the sound elements and suggest a few atmosphere words and a short sentence. For example: “Wind and distant voices create an open, relaxed atmosphere.” Users can edit the result.
4. **Add personal feelings:** Users can choose mood tags and a color, or write a short note such as “It is noisy here, but I feel less alone.” These feelings come from the user.
5. **Browse and listen on a map:** Each record appears as a map marker. Tapping it opens the recording, time, description, and mood. Users can save several records at the same place to revisit different moments.

For example, someone could record machines and conversations in a school studio and label the moment “busy but comfortable.” Later, listening to that recording could bring back the feeling of being there.

#### Implementation Plan

I plan to build the interface with ***SwiftUI***. The main screens will be a map, a recording and editing screen, and a record detail screen.

- **Recording and playback:** I will use the class voice-recorder example as a starting point and Apple's audio tools to save recordings as audio files on the phone. [Audio recording reference](https://developer.apple.com/documentation/avfaudio/avaudiorecorder)
- **Location and map:** I plan to use ***Core Location*** to get the recording location and ***MapKit*** to display the map and record markers. [Map reference](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui)
- **Local storage:** I will follow the JSON saving approach from class. Each record will store an ID, time, coordinates, mood tags, color, description, and audio filename. Audio files will be saved separately from the JSON data.
- **AI integration:** I will explore an API that supports audio understanding. The app will send a recording and any text the user adds, then receive a description of the sounds and atmosphere. Gemini is one option I plan to test. [Audio understanding reference](https://ai.google.dev/gemini-api/docs/audio)

I will first build the recording, saving, map display, and playback flow. Then I will add AI descriptions and mood editing. The main questions to test are whether the AI descriptions are useful for environmental recordings and how to present the user's own feelings clearly.

The first version will focus on a personal sound map. If time allows, I would like to explore comparing earlier recordings from the same place or letting different users share their sound experiences of a location.
