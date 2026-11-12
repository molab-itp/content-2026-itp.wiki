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

Sticker is an iPhone prototype for turning an everyday object into a background-free sticker.(https://app.notion.com/p/40f10f80b19c8098a873e668f95fe3a7) outlined the basic idea: camera → object recognition → cutout → editing → export. I wanted the final object to feel like a flat cutout, while keeping the scanning steps easy to understand.

Design process

The first camera mockup felt too much like taking a regular photo. I revised it to behave more like a document scanner: the object is detected in the live camera view, then the user checks and corrects the result. I iterated the four screens in [Figma](https://www.figma.com/design/7mcoW1UUKFmAHc3SmMk4cu/sticker?node-id=84-1968):

1. **Scan / 01 — Find an object.** The camera shows detection corners around a possible subject. The user can change zoom, flip the camera, or import an image.
2. **Scan / 02 — Adjust the area.** The view freezes and the user can drag the corners of the selection box to focus on the intended object.
3. **Scan / 03 — Refine the cutout.** An orange overlay shows what the app thinks belongs to the sticker. Add and Erase brushes, brush size, and Undo let the user fix mistakes. I added this step after seeing that the automatic cutout was not always accurate.
4. **Scan / 04 — Review.** A checkerboard preview makes the transparent background visible. The user can edit again, retake the scan, or save a PNG.
<img width="852" height="443" alt="image" src="https://github.com/user-attachments/assets/529acec2-a188-45c2-8589-2b5eca7c10bb" />


How the prototype works

I built the app in SwiftUI. AVFoundation provides the live camera preview and video frames. The app runs Apple's Vision foreground-instance request to identify an object, then creates a mask for that object. Brush strokes change the mask by painting areas in or out. Core Image combines the edited mask with the original image over a transparent background. PhotoKit saves the resulting PNG to Photos.

The current code includes camera permission handling, photo import, zoom switching, selection adjustment, mask editing, Undo, and PNG export. The project builds for an iOS device and simulator. The first scan screen was inspected in the simulator, but the complete scanning and brush interaction still needs testing on a physical iPhone. Busy backgrounds and thin or reflective edges are the main cases I want to test next.

Prompts I gave AI

These are selected prompts from my design and implementation iterations. I am keeping the original wording so the changes I requested are visible:

- “Use Frame 1 as the key visual element. Don’t use the apple.”
- “Recognize the object while the camera is open, like scanning a document, rather than taking a photo first.”
- “Add a final screen showing a flat cutout with no background.”
- “Before Scan / 03, highlight the detected object and let me erase or add areas, because the scan is not always accurate.”
- “Implement the scanning and background removal, not just the interface.”
- “I updated Scan / 01 through Scan / 04 in Figma. Sync those designs to the Xcode app.”

AI assistance

I used ChatGPT/Codex to help translate my Figma iterations into SwiftUI, implement and debug the Vision/Core Image pipeline, and check Xcode builds. I directed the flow and visual changes through the prompts above, reviewed the results, and asked for revisions when the camera or cutout interaction did not feel right. The prototype includes AI-assisted code; I am still responsible for evaluating how well it works on a real device.

References

- [My Figma scan flow](https://www.figma.com/design/7mcoW1UUKFmAHc3SmMk4cu/sticker?node-id=84-1968) and [early concept notes](https://app.notion.com/p/40f10f80b19c8098a873e668f95fe3a7)
- Apple Developer Documentation: [AVCaptureVideoDataOutput](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput), [foreground instance mask request](https://developer.apple.com/documentation/vision/vngenerateforegroundinstancemaskrequest), [VNInstanceMaskObservation](https://developer.apple.com/documentation/vision/vninstancemaskobservation), [CIBlendWithMask](https://developer.apple.com/documentation/coreimage/ciblendwithmask), and [saving a photo resource](https://developer.apple.com/documentation/photos/phassetcreationrequest/addresource%28with%3Adata%3Aoptions%3A%29)
