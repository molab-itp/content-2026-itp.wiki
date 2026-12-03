# Week 3

Swift Fundamentals 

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