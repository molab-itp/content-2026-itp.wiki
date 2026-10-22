- [Week1 Playground](https://github.com/CocoDai9/molab-2026-itp-Coco/blob/main/Week1/MyPlayground.playground/Contents.swift)
- [Week2 Playground](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/9fce626fecc82dee8f3a564a48840c356c0a5b42/Week2)
- [Week3 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/cb8a9614b8d147d67b4b34cab0cb8079e89c09c1/Week3)
- [Week4 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/c4230b1b5207b0e41bc2faf622fddf51d45e53ef/Week4)
- [Week5+Week6+Week7 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/2ea86f61beac570ddda99700e4e9d620ae184e4a/Photo%20APP)

<img width="308" height="672" alt="image" src="https://github.com/user-attachments/assets/fd1a5762-a225-4aae-ac20-14a7b24c4903" />

Photo App: Coding Process
I started with the idea of organizing photos by calendar event. For this prototype, I narrowed the scope to the photo-library part first. The app has two example events, “Boston Trip” and “Birthday Dinner”; it does not connect to the calendar yet.

I built the interface in SwiftUI. Each event has a card showing a preview of up to three photos. Tapping the card opens an event page where the user can select photos from the device’s library. Tapping a photo opens a full-screen view.

Next, I added captions. The user can type a caption while viewing a photo and tap Save to Photos. The app draws the caption onto a new copy of the image and saves that copy to the device’s Photos library. The original photo is not changed.
I also worked through photo permissions. The app checks its current Photos access status, asks for access when needed, and provides a link to Settings if access was denied.

During testing, I found that adding more photos after saving a captioned photo did not work as expected. The photo picker kept its previous selection, and the loading code replaced the event’s existing photos. I changed the code to append newly selected photos and clear the picker’s temporary selection after loading. The project built successfully after that fix.
This is still a prototype. The two events are hard-coded, the event’s selected photos are kept in memory rather than saved between launches, and calendar-based organization remains future work.