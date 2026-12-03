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

## Week 10

- Homework: [AI Job Application Assistant](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/week%2010)
- Learning record: [Week 10 Learning Record](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%2010/Learning_Record.md)
- Proposal copy: [Final Project Proposal](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%2010/Final_Project_Proposal.md)

### Progress

I developed a final project proposal for an iOS app that brings job application updates, deadlines, personal experience, and interview preparation into one place. This replaces my earlier Sound Mood Map direction. The proposal includes the main screens, a dashboard concept, and a week-by-week implementation plan. The planned core demonstration is an authorized email becoming an application update and a task, followed by a phone reminder and user-confirmed completion.

### Problems

The project combines several systems: Gmail authorization, server-side email checking, AI extraction, cloud storage, and phone notifications. These integrations still need to be implemented and tested. Unclear email dates and instructions need user confirmation. A task that has been acknowledged must remain unfinished until the user marks it completed.

### Plans

Start with navigation, application records, and manual task entry. Then test AI extraction using sample emails, connect authorized Gmail test accounts, and add reminders. Build a text-based experience library and an editable interview-answer flow, with voice and file input added as time allows. The full schedule is in the [proposal](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%2010/Final_Project_Proposal.md#week-by-week-work-plan).

### Questions

- How can an email be matched to an existing application without creating duplicates?
- How should an unclear deadline or application stage be shown for confirmation?
- How can follow-up reminders check completion and avoid unnecessary interruptions?
- How can interview-answer drafts make their source experiences clear?

### Final Project Proposal: AI Job Application Assistant

Source: [Notion proposal](https://app.notion.com/p/416a0e5b1afc801b9a92cd9b1ff014b6?pvs=204).

#### Idea

For my final project, I want to make an iOS app that helps people keep track of their job applications and prepare for interviews.

After applying for several jobs, it can be difficult to remember which companies have replied, which messages need an answer, and when the next deadline is. Information is often spread across email, recruiting websites, and personal notes.

My idea is to connect these pieces in one place. With permission to access the user's email, the app would automatically read job-related messages, update application records, and bring upcoming tasks to their attention. It would also keep their experience and preparation materials available on their phone.

I want the mobile experience to make it easy to check progress during the day, respond to something that needs attention, or review notes before an interview.

#### What I want to build

##### Email updates

After the user connects their email, the app would check for new messages in the background. AI would identify messages related to job applications and extract the company, role, application update, required action, and any relevant dates.

For example, an assessment invitation could update the application stage and create a task with a deadline. The user would not have to copy each email into the app or sort messages themselves. If the company, deadline, or meaning is unclear, the app would ask them to check.

Each summary would include a **View Original Email** link so the user can return to the full message.

##### Application records

Each application would have its own record, bringing together its current stage, past updates, related messages, tasks, and preparation materials. If there is no new information, the app would keep the last known status.

Users could also add applications manually. This matters because an interview invitation might arrive by phone or through a recruiting website's chat, and some applications never generate a confirmation email. The form would include the company, role, stage, source, dates, notes, links, and attachments.

Manually added tasks would use the same reminder and completion rules as tasks created from email. If a related email arrives later, the app would try to connect it to the existing record.

##### Home dashboard

I want to keep the Application Dashboard from my earlier design as the main overview. Urgent tasks would appear above it, with recent updates below.

The dashboard would show:

- Applications submitted.
- Responses received.
- Unfinished tasks.
- Items waiting for the user's input or confirmation.
- The next confirmed interview.
- Applications grouped by their current stage.

Tapping a number would open the relevant list. Individual applications would have a timeline of updates. Progress would be shown through stages and counts rather than a percentage that suggests the hiring process has a predictable endpoint.

<img src="https://raw.githubusercontent.com/Tiffany2603/molab-2026-itp-Tiffany/main/week%2010/assets/application-dashboard.png" alt="Earlier application dashboard concept" width="320">

*Earlier dashboard concept. The planned version keeps the overview and focuses on application updates and preparation. Automatic submission and batch-progress controls shown in this earlier design are outside the initial prototype.*

##### Messages and reminders

I want the app to distinguish between messages that simply update a record, messages worth reading closely, and tasks that need action before a deadline.

| Message or task | What the app would do |
| --- | --- |
| Routine confirmations, such as “We received your application” | Update the record without repeatedly interrupting the user |
| Recruiter replies about the user's experience, questions about their skills, or interview invitations | Highlight the actual response and make it easy to read or answer |
| Interview scheduling, assessments, document requests, or other actions with deadlines | Show the required action and deadline, move the task up as the deadline approaches, and send reminders |
| Rejection emails | Mark the application as rejected and send one standard notification, helping the user know they can stop waiting |
| Messages with unclear importance, timing, or instructions | Show what needs checking and link to the original message |

A recruiter reply would not automatically be treated as urgent. The need to act and the time remaining would determine how strongly it is emphasized.

Each task would explain what to do, when it is due, and why it appears near the top. Tapping a phone notification would open that task, with a link back to its source.

**Acknowledged and Completed would be separate states.** Reading a reminder, dismissing a notification, or tapping Acknowledged would not complete the task. Unfinished tasks would stay visible on the home screen and remain included in the dashboard count.

For a deadline-based task that has not been acknowledged, the app would send another reminder one day before the deadline. It would check the current completion status before sending follow-up reminders. Rejections would not become pinned tasks or trigger repeated reminders.

##### A personal experience library

Users could build a collection of their resume, education, work experience, projects, skills, and interview examples. They could add material by:

- Typing an experience or adding details to an existing one.
- Speaking about an experience and reviewing the transcription.
- Importing documents such as PDF, Word, Markdown, TXT, or Pages files.

For voice input, I imagine the user describing a project naturally, then seeing an editable transcript and an AI-organized entry covering the background, their role, actions, and results. File compatibility would be tested with sample documents, with a conversion option where needed.

Users could review extracted information, keep the original source, and edit or delete entries. Missing details would be marked for them to fill in.

##### Interview preparation

Each application would have a preparation space containing the job description, submitted materials, interview details, and notes.

Users could enter questions they think they might be asked. AI would find relevant experiences in their library and use them, together with the job description, to draft an answer. Users could change the language, length, and tone, edit the result, and save it for later.

The answer would show which experiences it used. If the library does not contain enough information, it would ask for details rather than invent responsibilities or results. Generated drafts would stay separate from confirmed personal information unless the user chooses to add them.

#### Main screens

| Screen | What happens there |
| --- | --- |
| Home | See urgent tasks, the dashboard, and recent updates |
| Applications | Search and filter applications, or add one manually |
| Application Details | View the current stage, timeline, messages, tasks, and preparation links |
| Task Details | Check the action, deadline, and source; mark Acknowledged or Completed |
| My Experience Library | Add, review, edit, or delete material using text, voice, or files |
| Interview Preparation | Review materials, enter questions, generate answers, and save notes |
| Settings | Connect or disconnect email, pause checking, and change notification preferences |

#### How I plan to build it

These are the main technologies I am considering. I will adjust the details as I test the prototype.

| Technology | What I would use it for |
| --- | --- |
| Swift and SwiftUI | Build the dashboard, lists, navigation, forms, and notes, with shared state keeping the screens up to date |
| OAuth 2.0 and Gmail API | Let users authorize email access and read messages and conversations; I plan to start with Gmail |
| Firebase Cloud Functions | Check email, call AI, update records, and check reminder conditions while the phone app is closed |
| An AI API, such as OpenAI Responses API | Analyze emails, return structured information, organize experience entries, and draft interview answers through HTTPS requests; keep the API key on the server |
| Firebase Authentication, Firestore, and Storage | Manage accounts and store each user's application records, tasks, experience entries, and files |
| Firebase Cloud Messaging, APNs, and UserNotifications | Deliver phone notifications and open the corresponding task when tapped |
| Apple's Speech framework | Turn spoken experiences into editable text |
| SwiftUI file import and document parsing | Import files and extract their contents, using visual recognition when needed |
| Retrieval from the experience library | Find relevant material and include it with the interview question and job information in the AI request |

For the first version, I plan to test the email-to-reminder flow with authorized test accounts. Email checking would run on the server so it does not depend on the iOS app staying open.

#### Focus for the final project

I want to focus on what happens after someone applies: keeping track of responses, making deadlines easier to handle, and having useful preparation material close at hand. Searching career websites and automatically submitting applications could be later additions.

Users would be able to correct the app's interpretation, pause email checking, disconnect their account, and control notifications. Decisions such as replying to a recruiter or booking an interview would stay with the user.

This project builds on my earlier [Job Application Automation Proposal](https://app.notion.com/p/410a0e5b1afc80c8bb9dd6030a9633c8), with the focus moved toward the parts I think are most useful on a phone.

#### Week-by-week work plan

- **Week 10:** Decide on the idea and write the proposal.
- **Week 11:** Build the main screens and add manual application records.
- **Week 12:** Connect the database and test AI with job emails.
- **Between Weeks 12 and 13:** Connect Gmail and add task reminders.
- **Week 13:** Add the experience library and interview answers, then test the app.
- **Week 14:** Fix bugs and prepare the final presentation.

## Weeks 11–13: Final Project Build

- Project: [AI Job Application Assistant](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/tree/main/Final%20Project)
- Proposal and design: [Final Project Proposal](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/week%2010/Final_Project_Proposal.md), [Design Language Spec](https://github.com/Tiffany2603/molab-2026-itp-Tiffany/blob/main/Final%20Project/Design_Language_Spec.md)

### Progress

The SwiftUI app now covers the Week 13 scope of the proposal. ***SwiftData*** stores applications, tasks, updates, experience entries, interview questions, and mail accounts on the phone.

- **Home:** urgent tasks appear above progress rings for replies, tasks, and interviews, followed by the next interview and recent updates.
- **Applications:** a searchable list, a detail timeline, and manual add and edit forms. Tasks keep Acknowledged and Completed as separate states.
- **Reminders:** ***UserNotifications*** schedules a reminder one day before a deadline, and tapping it opens the task.
- **Experience library:** entries can be typed, spoken with the ***Speech*** framework, or imported from PDF, TXT, or Markdown. Each project shows how many of its four parts (background, role, actions, result) are filled in.
- **Interview prep:** answer drafts use the most relevant library entries and the job description, and show which entries they used.
- **Mock interview:** practice questions come from the library. Answers can be typed or spoken, then checked with feedback, compared with a suggested answer, and saved to an application's prep.
- **163 Mail:** the app connects to ***imap.163.com*** over TLS with a client authorization code stored in the Keychain. It reads the inbox without changing it, decodes Chinese (GBK) messages, and turns job emails into application updates and tasks.

### Problems

163 Mail refuses mailbox access with "Unsafe Login" unless the client sends the IMAP ***ID*** command after logging in. I changed the proposal's server-based plan to read 163 Mail directly on the phone, so new mail is checked only when the app opens or refreshes.

AI is not connected yet. Email analysis, practice questions, and answer drafts use rule-based offline versions behind Swift protocols, so an AI API can replace them later. Gmail still needs an OAuth client ID.

The iOS target builds successfully. Tests confirmed Chinese MIME decoding and that 163 rejects an invalid authorization code. Reading a real inbox with a valid code still needs to be checked.

### Plans

Week 14: test 163 Mail with my own inbox, connect an AI API for email analysis and answer drafts, fix bugs, and prepare the final presentation.

### Questions

- How often will newsletters or job alerts be mistaken for application updates?
- Without a server, where should the AI API key be kept safely?
