# Sticker App — Object Scan and Cutout

Sticker is an iPhone prototype for turning an everyday object into a background-free sticker. My early [TOTO concept notes](https://app.notion.com/p/40f10f80b19c8098a873e668f95fe3a7) outlined the basic idea: camera → object recognition → cutout → editing → export. I wanted the final object to feel like a flat cutout, while keeping the scanning steps easy to understand.

## Design process

The first camera mockup felt too much like taking a regular photo. I revised it to behave more like a document scanner: the object is detected in the live camera view, then the user checks and corrects the result. I iterated the four screens in [Figma](https://www.figma.com/design/7mcoW1UUKFmAHc3SmMk4cu/sticker?node-id=84-1968):

1. **Scan / 01 — Find an object.** The camera shows detection corners around a possible subject. The user can change zoom, flip the camera, or import an image.
2. **Scan / 02 — Adjust the area.** The view freezes and the user can drag the corners of the selection box to focus on the intended object.
3. **Scan / 03 — Refine the cutout.** An orange overlay shows what the app thinks belongs to the sticker. Add and Erase brushes, brush size, and Undo let the user fix mistakes. I added this step after seeing that the automatic cutout was not always accurate.
4. **Scan / 04 — Review.** A checkerboard preview makes the transparent background visible. The user can edit again, retake the scan, or save a PNG.

## How the prototype works

I built the app in SwiftUI. AVFoundation provides the live camera preview and video frames. The app runs Apple's Vision foreground-instance request to identify an object, then creates a mask for that object. Brush strokes change the mask by painting areas in or out. Core Image combines the edited mask with the original image over a transparent background. PhotoKit saves the resulting PNG to Photos.

The current code includes camera permission handling, photo import, zoom switching, selection adjustment, mask editing, Undo, and PNG export. The project builds for an iOS device and simulator. I inspected the first scan screen in the simulator, but the complete scanning and brush interaction still needs testing on a physical iPhone. Busy backgrounds and thin or reflective edges are the main cases I want to test next.

## Prompts I gave AI

These are selected prompts from my design and implementation iterations. I am keeping the original wording so the changes I requested are visible:

- “是APP，做成APP的UI” — Make this an app UI.
- “UI in english, sans serif font” — Set the interface language and type direction.
- “use Frame 1 as the key visual element, do not use that apple” — Correct the visual reference.
- “按道理说不是photo，就是在相机的时候就可以识别出这个object，有点像扫描文件那种感觉” — Make recognition happen in the camera view, like document scanning.
- “加一个页面，流程最后的页面应该是就是一个没有背景的平面感的抠图” — Add a final, background-free cutout page.
- “在scan - 3之前加一个扫描到的东西highlight，可以擦出或者添加部分，因为现在扫出来不是很准” — Add a highlighted mask and manual Add/Erase correction before the final result.
- “实现的不只是interface，包括technical技术，就是真的可以扫描+抠图” — Implement actual scanning and cutout, not only the interface.
- “我把figma里面Scan / 01 - Scan / 04都更新了一下，同步到xcode代码” — Sync my revised four-screen Figma flow into Xcode.

## AI assistance

I used ChatGPT/Codex to help translate my Figma iterations into SwiftUI, implement and debug the Vision/Core Image pipeline, and check Xcode builds. I directed the flow and visual changes through the prompts above, reviewed the results, and asked for revisions when the camera or cutout interaction did not feel right. The prototype includes AI-assisted code; I am still responsible for evaluating how well it works on a real device.

## References

- [My Figma scan flow](https://www.figma.com/design/7mcoW1UUKFmAHc3SmMk4cu/sticker?node-id=84-1968) and [early concept notes](https://app.notion.com/p/40f10f80b19c8098a873e668f95fe3a7)
- Apple Developer Documentation: [AVCaptureVideoDataOutput](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput), [foreground instance mask request](https://developer.apple.com/documentation/vision/vngenerateforegroundinstancemaskrequest), [VNInstanceMaskObservation](https://developer.apple.com/documentation/vision/vninstancemaskobservation), [CIBlendWithMask](https://developer.apple.com/documentation/coreimage/ciblendwithmask), and [saving a photo resource](https://developer.apple.com/documentation/photos/phassetcreationrequest/addresource%28with%3Adata%3Aoptions%3A%29)
