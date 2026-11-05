Notes from day 1-7  of Swift tutorials
You can change var (mutable) but not let(immutable)

.count - counts the length of the string or how many items are in a string

.hasPrefix()  and .hasSuffix()- check whether a string starts/ends with some text
ex: print(filename.hasSuffix(".jpg")) - returns true or false
Use underscores to break up big numbers, ex: 100_000_000

isMultiple(of: n) - is it a multipe of a numberex: print(12.isMultiple(of: 3))
Int - treat any number as numberDouble - treat any number as a number with a decimal
let a = 1let b = 2.0let c = Double(a) + b - this would print as 3.0let d = a + Int(b) - this would print as 3
var a = truea.toggle() - flips the value (same as !a)print (a) - returs false

string interpolation
let name = "Taylor"let age = 26let message = "Hello, my name is \(name) and I'm \(age) years old."print(message)print("5 x 5 is \(5 * 5)") - 5 x 5 is 25

arrays
.append() - to add to an array.contains() - to check if an array contains smth.sorted() - sorts an array both alphabetically and numericallyremove(at: n) - to remove specifc itemremoveAll() - to remove all
You can put things in an array. 
let r = Array(presidents.reversed())
var people = Array<String>() is the same as var people = [String]() - both empty arrays ()

var cities: [String] = [] same as car cities [String]()

dictionaries - keys and values

let myArray = [    "color": "seafoam",    "type": "helv"]
print(myArray["color", default: "Unknown"])

default: “Unknown” - so that it doesn’t come out as optional

indices is a plural of index

[String: Int]() - disctionary with strings for its keys and integers for its values.
Also [String: String](), [Int: String](), etc.

var heights = [String: Int]()
heights["Yao Ming"] = 229
heights["Shaquille O'Neal"] = 216
heights["LeBron James"] = 206

print(heights["LeBron James"]!) - not sure  what the ! means

sets - no repetition, no order (very fast to locate items with contain(), count, and sorted() ) 

let people = Set(["Denzel Washington", "Tom Cruise", "Nicolas Cage", "Samuel L Jackson"])
print(people) - doesn’t care about the order

.insert() for adding because it doesn’t matter in which order, whereas append() ads it to the end of an array

var people = Set<String>()
people.insert("Denzel Washington")

no [] shortcut like arrays and dictionaries so always need to use Set<>

enum - enumeration (efficient storage, simple, less mistakes)

enum Weekday {
    case monday
    case tuesday
}
 or enim Weekday {
    case monday, tuesday
}

var day = weekday.tuesday
day = .wednesday (don’t need to write the enum name repeatedly)

type annotations - to specify  what type of data  a variable or array or etc will contain


let name: String = “Wu” same as let name = “Wu”
var score: Int = 0

var score: Double = 0
print(score) - returns 0.0

ex: var soda: [String] = ["Coke", "Pepsi", "Irn-Bru"] (no annotations needed because we already specified that it’s a string array)

var cities: [String] = [] or car cities: [String]()

conditions

if percentage > 80 {
    print(”good”)
}

isEmty - a boolean, can be used with arrays, strings, dictionaries, sets
if username.isEmpty {
    username = “Anonymous”
}

enum Weather {
 case sun, rain, wind, snow, unknown
}

let forecast = Weather.sunif forecast == .sun {
 print("It should be a nice day.")

} else if forecast == .rain {
 print("Pack an umbrella.")

} else if forecast == .wind {
 print("Wear something warm")

} else if forecast == .rain {
 print("School is cancelled.")

} else {
 print("Our forecast generator is broken!")
}

switch - checking multiple conditions  

default - run if all cases have failed to match.
All switch values must be exhaustive (all possible values must be handled in there)switch 

switch forecast {

case .sun:
 print("It should be a nice day.")

case .rain:
 print("Pack an umbrella.")

case .wind:
 print("Wear something warm")

case .snow:
 print("School is cancelled.")

case .unknown:
 print("Our forecast generator is broken!")

default:
    print(”Don’t know”)}


switch will only execute first case that matches the condition. If you want to keep comparing, use fallthrough.

ex:
case 5:
    print("5 golden rings")
    fallthrough
case 4:
    print("4 calling birds")
    fallthrough

ternary conditional operator (will be useful later)


let age = 18
let canVote = age >= 18 ? "Yes" : "No"

condition ? What happens if true : if false

loops


range 1...12
for i in 1...12 {
    print("5 x \(i) is \(5 * i)")
}

other range syntax: 1..<5, etc.
you can also use _ as a variable
for _ in 1...5 {

 print() - line break

function syntax:
func
 printTimesTables(number: Int, end: Int)