# Week 13

Finals Workshop: Working on Recapping Swift and gaining an understanding of the Apple ecosystem. Picking which part next to study about Swift.

I have chosen an already existing repository to study and work on for the final. I have forked and kept a local version of this repository. [Find repo here](https://github.com/Sushant-Hande/journal-app-ios)

I plan to look at how the system is set up, and what the code does, and looking at enhancing security features on XCode documentation. 

## Enabling Enhanced Security for your app 
<img width="845" height="214" alt="Screenshot 2026-12-10 at 12 58 15 PM" src="https://github.com/user-attachments/assets/f282b90d-5261-4040-9d44-a82ede627709" />

## Summary 
  Here is a concise, speakable summary of how SecureJournalStore protects the journal:

  Overall Purpose: This class keeps all journal entries strictly on the local device using two layers of encryption—app-level encryption before saving, and Apple’s hardware-level encryption on the file itself.

  Key Management (getOrCreateSymmetricKey): It generates a 256-bit AES encryption key and stores it in the device's secure Keychain. It is configured so the key can only be read while the phone is unlocked and never syncs to iCloud or transfers to another device.

  Local-Only Storage (journalFileURL): It saves the file inside the app’s private Application Support directory and explicitly excludes it from iCloud and computer backups so the data never leaves the device.

  Saving & Encrypting (save): It converts the journal entries into JSON, scrambles them using AES-GCM authenticated encryption so any tampering can be detected, and writes the file atomically with complete file protection enabled.

  Loading & Decrypting (load): When the app unlocks, it reads the encrypted file, verifies its integrity using the Keychain key, decrypts it back into readable journal entries, and returns an empty list if no file exists yet.

### Step 1

1. Open your project in Xcode and select your app target.

2. Go to the Signing & Capabilities tab.

3. Click + Capability and add Data Protection.

4. Ensure the entitlement defaults to Complete Protection 

<img width="821" height="707" alt="Screenshot 2026-12-10 at 1 09 12 PM" src="https://github.com/user-attachments/assets/4762a7f8-18a7-49d3-99cb-a03af7d12ba4" />

<img width="676" height="378" alt="Screenshot 2026-12-10 at 1 09 33 PM" src="https://github.com/user-attachments/assets/2e2668c2-a411-41bb-99eb-6cddf9652f95" />

## What is an entitlement?

An entitlement is a right or privilege that grants particular capabilities to an executable. 

## Next Steps 

1. Local Encryption and Security Store Manager 
2. Biometric Lock and SwiftUI Integration -- Not required, but mentioned by Gemini 

Let's just add one feature of Local Encryption and Security Store Manager. 

## The added code explanation line by line:

1. Class Declaration & Identifier
   final class SecureJournalStore {: Defines a reference type that cannot be subclassed (final), which improves compiler optimization and prevents subclasses from altering security behavior.

   private let keyTag = "com.yourapp.journal.encryptionkey": Defines a unique label used to look up and store the encryption key inside the iOS Keychain. private ensures external code cannot read or modify this identifier.

2. Keychain Management (getOrCreateSymmetricKey)
   private func getOrCreateSymmetricKey() throws -> SymmetricKey {: Declares a helper method that retrieves an existing CryptoKit encryption key or creates a new one, throwing an error if Keychain access fails.

   let query: [String: Any] = [: Builds a search dictionary for the Keychain C-based API (Security framework):

    kSecClass as String: kSecClassGenericPassword,: Specifies that we are looking for a generic secret/password item (standard for raw cryptographic keys).

    kSecAttrAccount as String: keyTag,: Filters the search to the specific item matching our keyTag.

    kSecReturnData as String: true: Tells the Keychain to return the actual raw bytes of the stored secret, not just its metadata.

    var item: CFTypeRef?: Declares an optional Core Foundation pointer that the Keychain API will populate if it finds a matching item.

    let status = SecItemCopyMatching(query as CFDictionary, &item): Queries the system Keychain and passes the memory address of item (&item) to receive the result, returning an OSStatus integer code.

    if status == errSecSuccess, let keyData = item as? Data {: Checks if the lookup succeeded (errSecSuccess) and safely casts the returned object into raw Data.

    return SymmetricKey(data: keyData): Wraps those raw bytes into a CryptoKit SymmetricKey object and returns it immediately.

    let newKey = SymmetricKey(size: .bits256): Runs only if no key existed yet (e.g., on first app launch). Generates a cryptographically secure random 256-bit AES key.

    let keyData = newKey.withUnsafeBytes { Data($0) }: Reads the raw memory bytes of newKey and copies them into a standard Swift Data buffer so the Keychain API can save them.

    let addQuery: [String: Any] = [: Builds the dictionary used to insert the new key into the Keychain:

    kSecClass as String: kSecClassGenericPassword,: Stores it as a generic password item.

    kSecAttrAccount as String: keyTag,: Tags it with our unique identifier for future lookups.

    kSecValueData as String: keyData,: Provides the raw 256-bit key bytes to store.

    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly: Sets two strict security rules: the key can only be read while the device is unlocked, and it will never sync to iCloud Keychain or transfer to another device via backups.

    let addStatus = SecItemAdd(addQuery as CFDictionary, nil): Writes the new key entry into the hardware-backed Keychain.

    guard addStatus == errSecSuccess else {: Verifies that saving the key succeeded.

    throw NSError(domain: NSOSStatusErrorDomain, code: Int(addStatus)): Throws a standard Apple error containing the exact OSStatus failure code if the Keychain write failed.

    return newKey: Returns the newly generated SymmetricKey so the caller can encrypt data right away.

3. Local File Location (journalFileURL)
  
   private func journalFileURL() throws -> URL {: Returns the exact file path where the encrypted journal file lives on disk.

   let supportDir = try FileManager.default.url(for: .applicationSupportDirectory, in: .userDomainMask, appropriateFor: nil, create: true):    Locates the app's private Application Support directory (hidden from the user-facing Files app) and creates it automatically (create: true) if it doesn't exist yet.

   var fileURL = supportDir.appendingPathComponent("entries.encrypted"): Appends the filename entries.encrypted to that directory path. Declared as var so its file attributes can be modified on the next lines.

   var resourceValues = URLResourceValues(): Creates a metadata container for file-system flags.

   resourceValues.isExcludedFromBackup = true: Sets the flag telling iOS/macOS to exclude this file from iCloud backups and Finder/iTunes device backups, keeping the data strictly on this physical device.

   try? fileURL.setResourceValues(resourceValues): Applies the exclusion flag to the file URL (try? safely ignores errors if the file hasn't been written to disk yet).

   return fileURL: Returns the configured local file path.

4. Encrypting & Saving (save)
   func save(entries: [JournalEntry]) throws {: Accepts an array of JournalEntry structs and writes them securely to disk.

   let key = try getOrCreateSymmetricKey(): Fetches the 256-bit symmetric key from the Keychain.

   let plainData = try JSONEncoder().encode(entries): Converts the Swift array of JournalEntry objects into raw UTF-8 JSON bytes.

   let sealedBox = try AES.GCM.seal(plainData, using: key): Encrypts the JSON bytes using AES-GCM (Authenticated Encryption), which both scrambles the text and generates a cryptographic authentication tag to detect tampering.

   guard let combinedData = sealedBox.combined else { return }: Packs the random nonce (number used once), the encrypted ciphertext, and the authentication tag into a single Data blob ready for storage.

   let fileURL = try journalFileURL(): Gets the destination file path in Application Support.

   try combinedData.write(to: fileURL, options: [.atomic, .completeFileProtection]): Writes the encrypted blob to disk with two safeguards:

   .atomic: Writes to a temporary file first and swaps it into place, preventing file corruption if the app crashes mid-save.

   .completeFileProtection: Instructs iOS to apply hardware-level file encryption (NSFileProtectionComplete), making the file unreadable at the OS level whenever the screen is locked.

5. Reading & Decrypting (load)
   func load() throws -> [JournalEntry] {: Reads the encrypted file from disk and returns the decrypted array of journal entries.

   let fileURL = try journalFileURL(): Gets the path to entries.encrypted.

   guard FileManager.default.fileExists(atPath: fileURL.path) else { return [] }: Checks whether a journal file has been saved yet; if not (such as on a brand-new install), returns an empty array instead of throwing a "file not found" error.

   let key = try getOrCreateSymmetricKey(): Retrieves the same 256-bit symmetric key from the Keychain.

   let encryptedData = try Data(contentsOf: fileURL): Reads the raw encrypted bytes from disk into memory.

   let sealedBox = try AES.GCM.SealedBox(combined: encryptedData): Unpacks the combined blob back into its three components: nonce, ciphertext, and authentication tag.

   let decryptedData = try AES.GCM.open(sealedBox, using: key): Verifies the authentication tag (ensuring the file wasn't corrupted or altered) and decrypts the ciphertext back into plain JSON Data.

   return try JSONDecoder().decode([JournalEntry].self, from: decryptedData): Parses the decrypted JSON bytes back into an array of [JournalEntry] structs for your SwiftUI views to display.


# Week 9

## Protecting local app data using containers on macOS

App Sandbox provides protection to system resources and user data by limiting your app’s access to resources requested through entitlements.

### Protecting user data with App Sandbox

Certain activities are forbidden by the operating system when an app runs in a sandbox. Identify whether your app performs these, and remove them or find alternative ways to provide the same functionality. The restricted activities are:

Use of [Authorization Services](https://developer.apple.com/documentation/security/authorization-services) API.

Use of accessibility APIs in assistive apps.

Sending Apple Events to arbitrary apps.

Sending [userInfo](https://developer.apple.com/documentation/foundation/nsnotification/userinfo) dictionaries in distributed notifications to other tasks.

Loading kernel extensions.

Simulating user input in Open and Save dialogs.

Accessing or modifying preferences in other apps.

Configuring network settings.

Terminating other running apps.


# Week 8

Memory Problems!! How to manage Xcode on a laptop with limited memory along with so many other needs. 

The problem was tackled and handles in steps.

1. I tried to just get rid of the extra stuff on my laptop initially. 
2. I tried to look at what is taking up all this memory, and I found that there is something called System Data. 
3. For a MAC of my size and model, the System Data should be something around 40-50GB. I had about 145GB. 
4. As you can see here, I still have a lot of System Data bloating. A lot of is cache memory that supports Apps. 
<img width="494" height="151" alt="Screenshot 2026-12-10 at 12 56 31 PM" src="https://github.com/user-attachments/assets/eab43351-025c-4c94-9d78-7d07e633fc02" />
5. https://www.youtube.com/watch?v=sEqzI4-a68k This youtube video was finally the solution. 
6. I used both the methods and I was able to free up 45GB worth of system Data and brought back XCode. 

# Week 7

## Camera Filters 
import SwiftUI
import AVFoundation
import Combine

@main struct CameraApp: App {
    var body: some Scene {
        WindowGroup
        {
            ContentView()
        }
    }
}
//NSObject ‚ Provides compatibility with Apple's Objective-C-based APIs.
//ObservableObject ‚ Allows SwiftUI views to observe changes.
//AVCaptureVideoDataOutputSampleBufferDelegate Receives video frames from the camera as they are captured.

class Camera: NSObject, ObservableObject, AVCaptureVideoDataOutputSampleBufferDelegate {
    @Published var image: UIImage?
    // the latest filtered frame
    var filterName = "Original"
    // which filter is selected
    let session = AVCaptureSession()
    let context = CIContext() //converts core image data to displayable image
    
/*This code attempts to find the device's front-facing wide-angle camera and create an input from it.
    - init() runs when the Camera object is created.
    - super.init() initializes the superclass.
    - guard let checks that the camera and input can be obtained.
    - try? attempts to create the input but returns nil instead of throwing an error if it fails.
    - return stops initialization if either resource is unavailable.*/
    
    override init() {
        super.init()
        guard let device = AVCaptureDevice.default(.builtInWideAngleCamera, for: .video, position: .front),
              let input = try? AVCaptureDeviceInput(device: device) else { return }
    /*Here's what each line does:
     1. session.addInput(input) connects the camera to the capture session.
     2. AVCaptureVideoDataOutput() creates an output that delivers video frames.
     3. setSampleBufferDelegate tells the output to call this Camera object whenever a frame is available.
     4. session.addOutput(output) connects the video output to the session.
     The queue named "camera" processes the frame callbacks on a dedicated background queue.*/
        session.addInput(input)
        let output = AVCaptureVideoDataOutput()
        output.setSampleBufferDelegate(self, queue: DispatchQueue(label: "camera"))
        session.addOutput(output)
        output.connection(with: .video)?.videoRotationAngle = 90   // portrait
        DispatchQueue.global().async { self.session.startRunning() }
    }

    // Called for every camera frame
    /*- CMSampleBuffer contains the captured video sample.
     - CMSampleBufferGetImageBuffer extracts its pixel buffer.
     - CIImage represents the image in Core Image format.
     - ci.extent records the image's dimensions and coordinate bounds.*/
    func captureOutput(_ output: AVCaptureOutput, didOutput sampleBuffer: CMSampleBuffer, from connection: AVCaptureConnection) {
        guard let buffer = CMSampleBufferGetImageBuffer(sampleBuffer) else { return }
        var ci = CIImage(cvPixelBuffer: buffer)
        let size = ci.extent
        //add selected filter
        if filterName == "Sepia" { ci = ci.applyingFilter("CISepiaTone") }
        if filterName == "Noir" { ci = ci.applyingFilter("CIPhotoEffectNoir") }
        if filterName == "Pixellate" { ci = ci.applyingFilter("CIPixellate", parameters: ["inputScale": 20]) }
        //converts processed frame
        guard let cg = context.createCGImage(ci, from: size) else { return }
        DispatchQueue.main.async { self.image = UIImage(cgImage: cg) }
    }
}

struct ContentView: View {
    @StateObject var camera = Camera()
    var body: some View {
        ZStack(alignment: .bottom) {
            if let image = camera.image {
                Image(uiImage: image).resizable().scaledToFit()
            }
            HStack {
                ForEach(["Original", "Sepia", "Noir", "Pixellate"], id: \.self) { name in
                    Button(name) { camera.filterName = name }.buttonStyle(.borderedProminent)
                }
            }
        }
    }
}
#Preview { ContentView() }





# Week 6

Setting up the biggest goal for me, to build a local app that is also a dream journal app. 
<img width="402" height="711" alt="Screenshot 2026-12-03 at 2 18 41 PM" src="https://github.com/user-attachments/assets/578a230e-097f-465c-8697-972d839b16a1" />
<img width="357" height="666" alt="Screenshot 2026-12-03 at 2 18 57 PM" src="https://github.com/user-attachments/assets/92390b37-bc91-4598-a4cd-e1c5636d351a" />
<img width="363" height="612" alt="Screenshot 2026-12-03 at 2 19 13 PM" src="https://github.com/user-attachments/assets/daf9f5b7-0cae-457b-b6b8-94ec6066997b" />
<img width="377" height="189" alt="Screenshot 2026-12-03 at 2 19 27 PM" src="https://github.com/user-attachments/assets/6738f010-a29f-4148-b57e-dbe73bb1cd6f" />
<img width="271" height="202" alt="Screenshot 2026-12-03 at 2 19 38 PM" src="https://github.com/user-attachments/assets/e467bbc6-8f57-413a-ab84-851c3a64a904" />

# Week 5






# Week 4 

##Control Flow 

- Use if and switch to make conditionals, and use for-in, while, and repeat-while to make loops. Parentheses around the condition or loop variable are optional. Braces around the body are required.
<img width="425" height="277" alt="Screenshot 2026-12-03 at 2 11 04 PM" src="https://github.com/user-attachments/assets/35bbf933-d299-4e1f-8695-161816f20f47" />

- You can use if and let together to work with values that might be missing. These values are represented as optionals. An optional value either contains a value or contains nil to indicate that a value is missing. Write a question mark (?) after the type of a value to mark the value as optional.
<img width="423" height="257" alt="Screenshot 2026-12-03 at 2 11 45 PM" src="https://github.com/user-attachments/assets/63489341-0994-48d4-8b46-2cb1c72a81e5" />

- Another example
let nickname: String? = nil
let fullName: String = "John Appleseed"
let informalGreeting = "Hi \(nickname ?? fullName)"

###Functions and Closures 
Use func to declare a function. Call a function by following its name with a list of arguments in parentheses. Use -> to separate the parameter names and types from the function’s return type.
<img width="509" height="109" alt="Screenshot 2026-12-03 at 2 12 58 PM" src="https://github.com/user-attachments/assets/be946ca5-6482-446d-bbcd-c2e42b4180b0" />

- Use a tuple to make a compound value — for example, to return multiple values from a function. The elements of a tuple can be referred to either by name or by number.
<img width="705" height="522" alt="Screenshot 2026-12-03 at 2 13 30 PM" src="https://github.com/user-attachments/assets/bd56e6f9-c03e-4f3f-b9dc-13db71a2d8b4" />

Functions are a first-class type. This means that a function can return another function as its value.
func makeIncrementer() -> ((Int) -> Int) {
    func addOne(number: Int) -> Int {
        return 1 + number
    }
    return addOne
}
var increment = makeIncrementer()
increment(7)

A function can take another function as one of its arguments.

func hasAnyMatches(list: [Int], condition: (Int) -> Bool) -> Bool {
    for item in list {
        if condition(item) {
            return true
        }
    }
    return false
}
func lessThanTen(number: Int) -> Bool {
    return number < 10
}
var numbers = [20, 19, 7, 12]
hasAnyMatches(list: numbers, condition: lessThanTen)

Functions are actually a special case of closures: blocks of code that can be called later. The code in a closure has access to things like variables and functions that were available in the scope where the closure was created, even if the closure is in a different scope when it’s executed — you saw an example of this already with nested functions. You can write a closure without a name by surrounding code with braces ({}). Use in to separate the arguments and return type from the body.

numbers.map({ (number: Int) -> Int in
    let result = 3 * number
    return result
})

let mappedNumbers = numbers.map({ number in 3 * number })
print(mappedNumbers)
// Prints "[60, 57, 21, 36]".

###Objects and Classes 
Use class followed by the class’s name to create a class. A property declaration in a class is written the same way as a constant or variable declaration, except that it’s in the context of a class. Likewise, method and function declarations are written the same way.

class Shape {
    var numberOfSides = 0
    func simpleDescription() -> String {
        return "A shape with \(numberOfSides) sides."
    }
}

var shape = Shape()
shape.numberOfSides = 7
var shapeDescription = shape.simpleDescription()

class NamedShape {
    var numberOfSides: Int = 0
    var name: String


    init(name: String) {
       self.name = name
    }


    func simpleDescription() -> String {
       return "A shape with \(numberOfSides) sides."
    }
}

Notice how self is used to distinguish the name property from the name argument to the initializer. The arguments to the initializer are passed like a function call when you create an instance of the class. Every property needs a value assigned — either in its declaration (as with numberOfSides) or in the initializer (as with name).

Use deinit to create a deinitializer if you need to perform some cleanup before the object is deallocated.

Subclasses include their superclass name after their class name, separated by a colon. There’s no requirement for classes to subclass any standard root class, so you can include or omit a superclass as needed.

Methods on a subclass that override the superclass’s implementation are marked with override — overriding a method by accident, without override, is detected by the compiler as an error. The compiler also detects methods with override that don’t actually override any method in the superclass.

class Square: NamedShape {
    var sideLength: Double


    init(sideLength: Double, name: String) {
        self.sideLength = sideLength
        super.init(name: name)
        numberOfSides = 4
    }


    func area() -> Double {
        return sideLength * sideLength
    }


    override func simpleDescription() -> String {
        return "A square with sides of length \(sideLength)."
    }
}
let test = Square(sideLength: 5.2, name: "my test square")
test.area()
test.simpleDescription()

# Week 3

##Swift Fundamentals 

- Data types : Swift provides many fundamental data types, including Int for integers, Double for floating-point values, Bool for Boolean values, and String for text.

- Collection Types: 
<img width="717" height="245" alt="Screenshot 2026-12-03 at 1 36 14 PM" src="https://github.com/user-attachments/assets/56a6b563-c04e-4c70-a2df-cab210c17d86" />

- Basic Operators: Uary, Binary, Ternary. 
     Unary prefix operators appear immediately before their target (such as !b). 
     Binary operators operate on two targets (such as 2 + 3) and are infix because they appear in between their two targets.
     Ternary operators operate on three targets. Like C, Swift has only one ternary operator, the ternary conditional operator (a ? b : c).

- String Literals 
  let someString = "Some string literal value"
- Multiline String Literals
  let quotation = """
The White Rabbit put on his spectacles.  "Where shall I begin,
please your Majesty?" he asked.

"Begin at the beginning," the King said gravely, "and go on
till you come to the end; then stop."
"""
<img width="810" height="288" alt="Screenshot 2026-12-03 at 1 43 21 PM" src="https://github.com/user-attachments/assets/3b873035-42a5-4652-a7e0-22ad477c4bc4" />


- Special Characters in String Literals
 let wiseWords = "\"Imagination is more important than knowledge\" - Einstein"
// "Imagination is more important than knowledge" - Einstein
let dollarSign = "\u{24}"        // $,  Unicode scalar U+0024
let blackHeart = "\u{2665}"      // ♥,  Unicode scalar U+2665
let sparklingHeart = "\u{1F496}" // 💖, Unicode scalar U+1F496

I have found different unicode codings many times show up in computational coding, and working with text. 

- Initializing an empty String 
<img width="853" height="329" alt="Screenshot 2026-12-03 at 1 44 46 PM" src="https://github.com/user-attachments/assets/382711c7-5fa0-4cfc-9687-c8f3f590c749" />

- Simple String operations: Concatenation, Interpolation, and Counting characters. 
    let unusualMenagerie = "Koala 🐨, Snail 🐌, Penguin 🐧, Dromedary 🐪"
    print("unusualMenagerie has \(unusualMenagerie.count) characters")
    // Prints "unusualMenagerie has 40 characters".
- String Index 
<img width="580" height="286" alt="Screenshot 2026-12-03 at 1 46 49 PM" src="https://github.com/user-attachments/assets/8a891551-313c-40d3-bcbd-be202e61f0fa" />

- Inserting and Removing 

<img width="840" height="457" alt="Screenshot 2026-12-03 at 1 47 20 PM" src="https://github.com/user-attachments/assets/979ea48c-8cad-4fc5-8e9c-1f7894ff7149" />

- Arrays 
   var someInts: [Int] = []
   print("someInts is of type [Int] with \(someInts.count) items.")
   // Prints "someInts is of type [Int] with 0 items."

- Counting Arrays Together 
   var anotherThreeDoubles = Array(repeating: 2.5, count: 3)
   // anotherThreeDoubles is of type [Double], and equals [2.5, 2.5, 2.5]
  var sixDoubles = threeDoubles + anotherThreeDoubles
  // sixDoubles is inferred as [Double], and equals [0.0, 0.0, 0.0, 2.5, 2.5, 2.5]

- Sets 
  A set stores distinct values of the same type in a collection with no defined ordering. You can use a set instead of an array when the order of items isn’t important, or when you need to ensure that an item only appears once.
An empty set is made by : 
var letters = Set<Character>()
print("letters is of type Set<Character> with \(letters.count) items.")
// Prints "letters is of type Set<Character> with 0 items."


- Hash Value for Set Types
 A type must be hashable in order to be stored in a set — that is, the type must provide a way to compute a hash value for itself. A hash value is an Int value that’s the same for all objects that compare equally, such that if a == b, the hash value of a is equal to the hash value of b.

- Setting membership and equality 
let houseAnimals: Set = ["🐶", "🐱"]
let farmAnimals: Set = ["🐮", "🐔", "🐑", "🐶", "🐱"]
let cityAnimals: Set = ["🐦", "🐭"]

houseAnimals.isSubset(of: farmAnimals)
// true
farmAnimals.isSuperset(of: houseAnimals)
// true
farmAnimals.isDisjoint(with: cityAnimals)
// true

- Dictionaries 
A dictionary stores associations between keys of the same type and values of the same type in a collection with no defined ordering. Each value is associated with a unique key, which acts as an identifier for that value within the dictionary.

Creating a key-value pair 
[<#key 1#>: <#value 1#>, <#key 2#>: <#value 2#>, <#key 3#>: <#value 3#>]



# Week 2

- I studied the sample codes for ASCII art. I was looking at the interweave code, and wanted to do the 4th one. 
- It is not a lot of original code that I have written, but I repeated the logic in the code to print all of the four ASCII Art
<img width="720" height="471" alt="Screenshot 2026-09-17 at 3 33 35 PM" src="https://github.com/user-attachments/assets/eafa7875-369b-461f-a685-b0cd1db78b29" />

- O/P is all of the ASCII art works printed in a line