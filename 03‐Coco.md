## Weeks 1–4

- [Week1 Playground](https://github.com/CocoDai9/molab-2026-itp-Coco/blob/main/Week1/MyPlayground.playground/Contents.swift)
- [Week2 Playground](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/9fce626fecc82dee8f3a564a48840c356c0a5b42/Week2)
- [Week3 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/cb8a9614b8d147d67b4b34cab0cb8079e89c09c1/Week3)
- [Week4 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/c4230b1b5207b0e41bc2faf622fddf51d45e53ef/Week4)

## Photo App (Weeks 5–7)

- [Week5+Week6+Week7 Project](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/2ea86f61beac570ddda99700e4e9d620ae184e4a/Photo%20APP)
- A SwiftUI prototype for organizing photos into event-based collections.

App screenshots

|  |  |  |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/fd1a5762-a225-4aae-ac20-14a7b24c4903" width="220" /> | <img src="https://github.com/user-attachments/assets/b926201c-8389-4b99-9c96-8a4314e804b4" width="220" /> | <img src="https://github.com/user-attachments/assets/c14ba29c-2afc-4075-8fb8-25d4e36077d9" width="220" /> |
| <img src="https://github.com/user-attachments/assets/e8eae4cb-1338-44d8-a587-a2a0c9c3cc88" width="220" /> | <img src="https://github.com/user-attachments/assets/0408b0db-4a61-43e9-94bf-51077a20a571" width="220" /> | <img src="https://github.com/user-attachments/assets/07148de8-3a06-4f67-b793-00fdbc20c90b" width="220" /> |

Coding process

Step 1: Starting with a smaller prototype

I started with the idea of organizing photos by calendar event. For this prototype, I focused on the photo-library part first. The app has two example events, “Boston Trip” and “Birthday Dinner.” It does not connect to the calendar yet.

Step 2: Building the photo interface

I built the interface in SwiftUI. Each event card shows a preview of up to three photos. Tapping a card opens the event page, where users can select photos from the device’s library. Tapping a photo opens a full-screen view.

Step 3: Adding captions and saving photos

I added a caption field to the full-screen photo view. When the user taps **Save to Photos**, the app draws the caption onto a new copy of the image and saves that copy to the device’s Photos library. The original photo is not changed.

Step 4: Handling permissions and debugging

The app checks its Photos access status, requests permission when needed, and provides a link to Settings if access is denied.

During testing, I found that adding more photos after saving a captioned photo did not work as expected. The photo picker kept its previous selection, while the loading code replaced the event’s existing photos. I fixed this by appending newly selected photos and clearing the picker’s temporary selection after loading.

```swift
pickedImages.append(contentsOf: loaded)
selection.removeAll()
```

Current limitations and next steps

This is still a prototype. The two events are hard-coded, selected photos are kept in memory rather than saved between launches, and calendar-based organization remains future work.

## Week 8

- [Week 8](https://github.com/CocoDai9/molab-2026-itp-Coco/tree/aa5345b079ab60f64e4b7ef8215f55488a8aa698/Video%20APP)

## Sticker App
https://github.com/CocoDai9/Sticker.git

Sticker is an iPhone prototype for turning an everyday object into a background-free sticker.
outlined the basic idea: camera → object recognition → cutout → editing → export. I wanted the final object to feel like a flat cutout, while keeping the scanning steps easy to understand.

https://drive.google.com/file/d/1HR-BEzgWrA27egtCKij75scEI6sKwbyq/view?usp=sharing