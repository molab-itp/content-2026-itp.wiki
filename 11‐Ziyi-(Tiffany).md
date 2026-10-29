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
