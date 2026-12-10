Week 1 
* Study 100 Days of SwiftUI Day 1-7 
> * Variables/constants, strings, Int, Double, Bool, string interpolation
> * Arrays, dictionaries, sets, enums, type annotations
> * if / switch / ternary, for and while loops
> * Functions, parameters, return values, tuples
* Playground: rock paper scissors! 

<img width="727" height="75" alt="Screenshot 2026-09-10 at 01 49 50" src="https://github.com/user-attachments/assets/3efc4527-715c-41b6-b15e-b5b2eda08441" />

When I want to let the function to randomly choose one icon from rock, paper and scissors, it shows this error.  

<img width="734" height="169" alt="Screenshot 2026-09-10 at 01 50 09" src="https://github.com/user-attachments/assets/b3b8be1e-162b-4168-8693-0677e9a3385d" />

The system gives me to two options to fix this problem. I test both and both of them works. But it feel weird for me if no icon is picked then I just give it a default value (like defaulting to rock if no icon is picked, feeling like it would increase the possibility even though I doubt if the random picker would fail to pick) So I use ! instead to force-unwrap the value.

<img width="359" height="55" alt="Screenshot 2026-09-10 at 02 05 00" src="https://github.com/user-attachments/assets/feb4f050-a021-462a-8b07-cc96c48210e8" />


Week 2 
* Study 100 Days of SwiftUI Day 8-14
> * Default parameters, throwing functions with do / try / catch
> * Closures, trailing closure syntax, $0 shorthand
> * Structs: computed properties, didSet, initializers, mutating
> * Access control, static, classes and inheritance
> * Protocols, extensions, opaque types (some)
<img width="547" height="114" alt="Screenshot" src="https://github.com/user-attachments/assets/b90f16fd-8c16-4629-a143-24d8de43802c" />

<img width="576" height="112" alt="Screenshot-" src="https://github.com/user-attachments/assets/75c95596-f677-4df8-8a8a-9893ad18d292" />

Replaced $0 with named parameters (number, line) in the closure chain. Same output, but it’s now clear what each step is working with.

* Playground: Pattern Making  
<img width="298" height="296" alt="Screenshot 2026-09-24 at 00 30 48" src="https://github.com/user-attachments/assets/0d746a2f-cb90-46ab-979d-c54c4be41443" />


Week 3 
* Study 100 Days of SwiftUI Day 15-21
> * WeSplit: Form, Section, NavigationStack, @State, $ bindings, TextField, Picker, @FocusState
> * Challenge: my own unit conversion app
> * Guess the Flag (start): stacks, colors, gradients, buttons, images, alerts
`TextField` with numbers

About TextField with numbers: At first I bound the text field to a `String`:

```swift
@State private var amountText = ""

TextField("Amount", text: $amountText)
let amount = Double(amountText) ?? 0   // have to convert it myself
```

I needed a number, but `text:` only gives a `String`, so I had to convert it myself, handle invalid input, and deal with the currency symbol.

**Fix:** I used `value:` with `format:`.

```swift
@State private var amount = 0.0

TextField("Amount", value: $amount, format: .currency(code: "USD"))
    .keyboardType(.decimalPad)
```

Now the text field reads and writes a `Double` directly, and the format converts between text and number, including the `$` symbol.

**New problem:** the total didn't update right away while I was typing. This is because the field has to parse the typed text into a number, and it may only commit the value once the text is valid or editing ends.

**Fix:** I used `@FocusState` to add a "Done" button that dismisses the keyboard.

```swift
@State private var amount = 0.0
@FocusState private var amountIsFocused: Bool

var body: some View {
    NavigationStack {
        Form {
            TextField("Amount", value: $amount, format: .currency(code: "USD"))
                .keyboardType(.decimalPad)
                .focused($amountIsFocused)

            Text("Total: \(amount * 1.2)")
        }
        .toolbar {
            if amountIsFocused {
                Button("Done") { amountIsFocused = false }
            }
        }
    }
}
```

The decimal pad has no return key, so the user had no way to finish editing. Tapping "Done" ends editing, the value gets committed, and the total updates. 

* <img height="600" alt="Screenshot 2026-09-24 at 15 29 55" src="https://github.com/user-attachments/assets/02d44949-0f8b-403a-ad1b-fc49a20a61e7" /> <img height="600" alt="Screenshot 2026-09-24 at 15 35 18" src="https://github.com/user-attachments/assets/91799abf-ccc6-4ef0-aed1-b3a148cef1cc" />

Week 4
* Study 100 Days of SwiftUI Day 22-28
> * Finished Guess the Flag (score, final alert)
> * Views & Modifiers: modifier order, conditional/environment modifiers, view composition, custom ViewModifier
> * Milestone: Rock, Paper, Scissors brain-training game
> * BetterRest: Stepper, DatePicker, DateComponents, trained a Create ML model and used it with Core ML

Returning different views from my own property

I wanted a property that shows text when a toggle is on and an icon when it's off:
<img width="703" height="204" alt="Screenshot 2026-10-22 at 02 29 05" src="https://github.com/user-attachments/assets/e181da81-b5ad-45c1-b26a-98e7066d4443" />

After learning, I realize that `some View` doesn't mean "any kind of view." It means "one specific view type that the compiler knows, but I don't write out." So every path has to return the same type, and `Text` and `Image` are different types.

What confused me was that the same `if/else` works fine inside `body`. That's because `body` is special: the `View` protocol already marks it with `@ViewBuilder`. `@ViewBuilder` combines both branches into one type that can hold either a `Text` or an `Image`, so `some View` is satisfied. My own properties don't get this automatically.

**Fix:** I added `@ViewBuilder` to my property and removed the `return` keywords.

```swift
@ViewBuilder var statusView: some View {
    if isOn {
        Text("On")
    } else {
        Image(systemName: "xmark")
    }
}
```

Now the error is gone, and the property works the same way as `body`. With `@ViewBuilder`, I list the views directly without `return`, just like writing inside `body`.

* Homework: Grow a Tree in the Phone
<img height="600" alt="Screenshot 2026-10-22 at 02 17 39" src="https://github.com/user-attachments/assets/b18a76e8-56f8-4d00-bcd8-cee6508857fd" />
<img height="600" alt="Screenshot 2026-10-22 at 02 17 47" src="https://github.com/user-attachments/assets/cc315d37-f4ee-4cca-9333-872683a39ad6" />
<img height="600" alt="Screenshot 2026-10-22 at 02 18 03" src="https://github.com/user-attachments/assets/16c894b6-cf6a-4502-8c19-87ac1171de31" />



Week 5
* Study 100 Days of SwiftUI Day 29-35
> * Word Scramble: List, loading a .txt from the bundle, UITextChecker, onAppear, onSubmit
> * Animation: implicit, explicit (withAnimation), animation stack, drag gestures, transitions
* Homework: Change into Customized Font
<img height="600" alt="Screenshot 2026-10-08 at 15 28 19" src="https://github.com/user-attachments/assets/4360c9f2-ca49-4e0b-9978-0a6bafba7836" />
<img height="600" alt="Screenshot 2026-10-08 at 15 28 44" src="https://github.com/user-attachments/assets/dbf03f33-37e2-45d8-b89f-5a35d6d1c055" />

Afterwards, I realize that American Vintage is the font in the system. I fix that later with using my own fonts. 

<img width="898" height="343" alt="Screenshot 2026-10-22 at 02 49 01" src="https://github.com/user-attachments/assets/7dcb0954-6449-4d70-a650-51550bd99f6c" />

It is necessary to add "Fonts provided by application" in the info section and update the new font 

Week 6
* Study 100 Days of SwiftUI Day 36-42
> * iExpense: @Observable classes, sheets, @Environment(\.dismiss), onDelete(), UserDefaults, @AppStorage, Codable
> * Wrap-up: currency formatting, styling by amount, separate personal/business sections
> * Moonshot: resizable images, containerRelativeFrame, ScrollView, NavigationLink, LazyVGrid
> * Decoding nested JSON with a generic Bundle extension; mission detail and crew views

About saving expenses in iExpense: At first my expenses were stored only in memory:
```swift
@Observable
class Expenses {
    var items = [ExpenseItem]()
}

```

Every time I restarted the app, the list was empty again.

Fix: I saved the items to UserDefaults whenever they changed, using didSet:

```swift
var items = [ExpenseItem]() {
    didSet {
        if let encoded = try? JSONEncoder().encode(items) {
            UserDefaults.standard.set(encoded, forKey: "Items")
        }
    }
}
```
New problem: the list was still empty after restarting. The data was being saved, but nothing ever loaded it back.

Fix: I added an initializer that reads the saved data when the class is created:

```swift
init() {
    if let savedItems = UserDefaults.standard.data(forKey: "Items"),
       let decodedItems = try? JSONDecoder().decode([ExpenseItem].self, from: savedItems) {
        items = decodedItems
        return
    }
    items = []
}
```
Another problem: Xcode warned “Immutable property will not be decoded because it is declared with an initial value” on ```let id = UUID()```.

Fix: I changed it to ```var id = UUID()```, so the saved ID can be restored instead of a new one being created every time.

* Homework: Store the Planting History
<img height="628" alt="Screenshot 2026-10-22 at 02 21 27" src="https://github.com/user-attachments/assets/f03f64e1-f7cb-4bb8-94b6-3b4989f58685" />
<img height="628" alt="Screenshot 2026-10-22 at 02 21 34" src="https://github.com/user-attachments/assets/cba34ab7-a181-4c77-8e4e-773ee9d246f8" />


Week 7 
* Study 100 Days of SwiftUI Day 43-49
> * Navigation: navigationDestination(for:), programmatic navigation with a path array, NavigationPath, returning to the root view, saving the path with Codable
> * Customizing the navigation bar, toolbar placements, editable navigation titles
> * Expanding horizons day: reviewed key concepts in more depth
> * Cupcake Corner (start): Codable with @Observable, URLSession with async/await, AsyncImage, disabling forms

I wanted a “Home” button deep inside the stack that goes straight back to the first screen, but the detail view had no access to the navigation stack.

Fix: I stored the path in the parent and passed it down as a binding. Resetting it returns to the root:

```swift
// Parent
@State private var path = NavigationPath()

NavigationStack(path: $path) {
    DetailView(number: 0, path: $path)
        .navigationDestination(for: Int.self) { i in
            DetailView(number: i, path: $path)
        }
}

// Child
struct DetailView: View {
    var number: Int
    @Binding var path: NavigationPath

    var body: some View {
        NavigationLink("Go deeper", value: Int.random(in: 1...1000))
            .toolbar {
                Button("Home") { path = NavigationPath() }
            }
    }
}
```
Homework: Color Mosaic

<img height="621" alt="Screenshot 2026-10-22 at 15 32 42" src="https://github.com/user-attachments/assets/200455bb-5855-4e6a-9cfa-1361fc73cea8" />

Week 8
* Study 100 Days of SwiftUI Day 50-56
> * Cupcake Corner (finish): multi-screen order form, address validation, encoding an @Observable class, sending an order with a POST request, reading the server response
> * Wrap-up: stricter validation, error alerts, saving the address with UserDefaults
> * Bookworm: @Binding for custom components, multi-line TextField / TextEditor, intro to SwiftData (@Model, .modelContainer(), @Query, modelContext)
> * Built a custom star RatingView, a book detail view, sorting with SortDescriptor, and deleting books

When checkout failed, nothing happened on screen. The error only went to the Xcode console, so a real user wouldn’t know anything was wrong.

Fix: I added state for an error alert and set it in the catch block:

```swift
@State private var errorMessage = ""
@State private var showingError = false

// in catch:
errorMessage = "Checkout failed: \(error.localizedDescription)"
showingError = true

// in body:
.alert("Oops!", isPresented: $showingError) {
    Button("OK") { }
} message: {
    Text(errorMessage)
}
```
Homework: 

<img height="628" alt="IMG_0397" src="https://github.com/user-attachments/assets/01a5b3e7-b3e4-4337-a0cb-ccbe5f46e1b1" />

Week 9
* Study 100 Days of SwiftUI Day 57-63
> *SwiftData project: editing objects with @Bindable, filtering with #Predicate, dynamic sorting/filtering, relationships, iCloud sync
> *Milestone (Projects 10–12): FriendFace, downloading user and friend data from a JSON URL and showing it in a list + detail view
> *Time for SwiftData: converted FriendFace to store data with SwiftData
> *Instafilter (start): onChange(), confirmationDialog(), Core Image basics, ContentUnavailableView, PhotosPicker, ShareLink, asking for App Store reviews

Homework:

<img height="628" alt="Screenshot" src="https://github.com/user-attachments/assets/73e4bd2c-68ac-45d6-b5f3-4206abf2c9a9" />

Week 10
[Final Project Proposal](https://github.com/Ran2116/molab-2026-itp-ran/blob/main/week10/final_proposal_README.md)

Week 11-14
Work on the final project [link](https://github.com/Ran2116/molab-2026-itp-ran/tree/main/final_prototype_collage)
