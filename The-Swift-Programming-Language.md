# [The Swift Programming Language](https://itun.es/tw/jEUH0.l)

### Keywords

* Keywords used in declarations: class, deinit, enum, extension, func, import, init, let, protocol, static, struct, subscript, typealias, var.
* Keywords used in statements: break, case, continue, default, do, else, fallthrough, if, in, for, return, switch, where, while.
* Keywords used in expressions and types: as, dynamicType, is, new, super, self, Self, Type, \_\_COLUMN\_\_, \_\_FILE\_\_, \_\_FUNCTION\_\_, \_\_LINE\_\_.
* Keywords reserved in particular contexts: associativity, didSet, get, infix, inout, left, mutating, none, nonmutating, operator, override, postfix, precedence, prefix, right, set, unowned, unowned(safe), unowned(unsafe), weak, willSet. Outside the context in which they appear in the grammar, they can be used as identifiers.

### Constants and Variables

```text
let maximumNumberOfLoginAttempts = 10
var currentLoginAttempt = 0
var x = 0.0, y = 0.0, z = 0.0
var welcomeMessage: String
welcomeMessage = "Hello"
println("\(welcomeMessage) World")
```

### Integer Bounds

```text
let minValue = UInt8.min
let maxValue = UInt8.max
```

### Readable Numeric

```text
let justOverOneMillion = 1_000_000.000_000_1
```

### Type Aliases

```text
typealias AudioSample = UInt16
var maxAmplitudeFound = AudioSample.min
```

### Tuples

```text
let http404Error = (404, "Not Found")
// http404Error.0 is 404, http404Error.1 is "Not Found"
let (statusCode, statusMessage) = http404Error
let (justTheStatusCode, _) = http404Error
let http200Status = (statusCode: 200, description: "OK")
// http200Status.statusCode is 200, http200Status.description is "OK"
```

### Optionals

* [Swift Optionals](https://medium.com/programming-stories/swift-optionals-a10dcfd8aab5)
* [Optionals in Swift](http://harryrichardson.net/blog/2014/06/05/optionals-in-swift/)
* [Understanding Optionals in Swift](http://commandshift.co.uk/blog/2014/06/11/understanding-optionals-in-swift/)
* [Swift optionals made simple](http://appventure.me/2014/06/13/swift-optionals-made-simple/)
* [getOrElse in Swift’s Optional](http://japko.net/2014/06/12/getorelse-in-swifts-optional/)

```text
var optionalInteger: Int?
var optionalInteger: Optional<Int>
if let actualNumber = possibleNumber.toInt() {
    println("\(possibleNumber) has an integer value of \(actualNumber)")
} else {
    println("\(possibleNumber) could not be converted to an integer")
}
var serverResponseCode: Int? = 404
serverResponseCode = nil
var surveyAnswer: String? // surveyAnswer is automatically set to nil
```

### Implicitly Unwrapped Optionals

```text
let possibleString: String? = "An optional string."
println(possibleString!) 
let assumedString: String! = "An implicitly unwrapped optional string."
println(assumedString)
```

### Debugging with Assertions

```text
let age = -3
assert(age >= 0, "A person's age cannot be less than zero")
assert(age >- 0) // assertion message can be omitted
```

### Range Operators

```text
for index in 1...5 {} // 1, 2, 3, 4, 5
let names = ["Anna", "Alex", "Brian", "Jack"]
let count = names.count
for i in 0..count {
    println("Person \(i + 1) is called \(names[i])")
}
```

### Array

* [Swift Arrays - The Bugs, the Bad and the Ugly (and a best practice suggestion)](http://blog.human-friendly.com/swift-arrays-the-bugs-the-bad-and-the-ugly-incomplete)

```text
var shoppingList: String[] = ["Eggs", "Milk"]
let shoppingList: Array<String> = ["Eggs", "Milk"]
if shoppingList.isEmpty {
    println("The shopping list is empty.")
} else {
    「println("The shopping list contains \(shoppingList.count) items.")
shoppingList.append("Flour")
shoopingList += "Baking Powder"
shoppingList += ["Chocolate Spread", "Cheese", "Butter"]
var firstItem = shoppingList[0]
shoppingList[0] = "Six eggs"
shoppingList[4...6] = ["Bananas", "Apples"]
shoppingList.insert("Maple Syrup", atIndex: 0)
let mapleSyrup = shoppingList.removeAtIndex(0)
let apples = shoppingList.removeLast()
for item in shoppingList { }
for (index, value) in enumerate(shoppingList) { }
var someInts = Int[]() // empty array
var threeDoubles = Double[](count: 3, repeatedValue: 0.0)
var anotherThreeDoubles = Array(count: 3, repeatedValue: 2.5)
var sixDoubles = threeDoubles + anotherThreeDoubles
var array3D: Int[][][] = [[[1, 2], [3, 4]], [[5, 6], [7, 8]]]
```

### Dictionaries

```text
var airports: Dictionary<String, String> = ["TYO": "Tokyo", "DUB": "Dublin"]
airports["LHR"] = "London" // add item
airports["LHR"] = "London Heathrow" // update value
airports["LHR"] = nil // remove item
if let oldValue = airports.updateValue("Dublin International", forKey: "DUB") {
    println("The old value for DUB was \(oldValue).")
}
if let airportName = airports["DUB"] {
    println("The name of the airport is \(airportName).")
} else {
    println("That airport is not in the airports dictionary.")
}
if let removedValue = airports.removeValueForKey("DUB") {
    println("The removed airport's name is \(removedValue).")
} else {
    println("The airports dictionary does not contain a value for DUB.")
}
for (airportCode, airportName) in airports { }
for airportCode in airports.keys { }
for airportName in airports.values { }
var namesOfIntegers = Dictionary<Int, String>() // empty dictionary
var namesOfIntegers = [:] // empty dictionary
```

### For-In

```text
for index in 1...5 { }
for _ in 1...power { }
```

### Switch

```text
let count = 10
switch count {
case 0:
case 1...3:
case 1000...999_999
default:
}
let somePoint = (1, 1)
switch somePoint {
case (0, 0):
case (_, 0):
case (-2...2, -2...2)
default:
}
let anotherPoint = (2, 0)
switch {
case (let x, 0):
    println("\(x)")
case (0, let y):
    println("\(y)")
case let (x, y)
    println("\(x), \(y)")
}
let yetAnotherPoint = (1, -1)
switch yetAnotherPoint {
case let (x, y) where x == y:
    println("(\(x), \(y)) is on the line x == y")
case let (x, y) where x == -y:
    println("(\(x), \(y)) is on the line x == -y")
case let (x, y):
    println("(\(x), \(y)) is just some arbitrary point")
}
```

### Function

```text
func someFunction(externalParameterName localParameterName: Int) { }
func containsCharacter(#string: String, #characterToFind: Character) -> Bool { }
let containsAVee = containsCharacter(string: "aardvark", characterToFind: "v")
func arithmeticMean(numbers: Double...) -> Double { }
arithmeticMean(1, 2, 3, 4, 5)
func alignRight(var string: String, count: Int, pad: Character) -> String { }
func swapTwoInts(inout a: Int, inout b: Int) { }
swapTwoInts(&someInt, &anotherInt)
var mathFunction: (Int, Int) -> Int = addTwoIntsFunction
func chooseStepFunction(backwards: Bool) -> (Int) -> Int {
    return stepFunction
}
```

### Closure

* [Functional Paradigms in Swift](http://blog.tackmobile.com/article/functional-paradigms-in-swift/)

```text
let names = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
func backwards(s1: String, s2: String) -> Bool {
    return s1 > s2
}
var reversed = sort(names, backwards)

reversed = sort(names, { (s1: String, s2: String) -> Bool in return s1 > s2 })
reversed = sort(names, { s1, s2 in return s1 > s2 })
reversed = sort(names, { s1, s2 in s1 > s2 })
reversed = sort(names, { $0 > $1 }) // shorthand argument names
reversed = sort(names, >) // operator function
reversed = sort(names) { $0 > $1 } // trailing closures
```

### Enumerations

* [Implementing Either type in Swift](http://www.mseri.me/implementing-either-type-in-swift/)
* [Error Handling](https://gist.github.com/schwa/50f24dcc0c6a270229b0)

```text
enum CompassPoint {
    case North
    case South
    case East
    case West
}
enum Planet {
    case Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune
}
var directionToHead = CompassPoint.West
directionToHead = .East
switch directionToHead {
case .North:
default:
}
enum Barcode {
    case UPCA(Int, Int, Int)
    case QRCode(String)
}
var productBarcode = Barcode.UPCA(8, 85909_51226, 3)
productBarcode = .QRCode("ABCDEFGHIJKLMNOP")
switch productBarcode {
case .UPCA(let numberSystem, let identifier, let check):
case .QRCode(let productCode):
}
enum ASCIIControlCharacter: Character {
    case Tab = "\t"
    case LineFeed = "\n"
    case CarriageReturn = "\r"
}
enum Planet: Int { // auto incrementation
    case Mercury = 1, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune
}
let earthsOrder = Planet.Earth.toRaw()
let possiblePlanet = Planet.fromRaw(7)
// fromRaw method returns an optional enumeration member, possiblePlanet is of type Planet?
```

### Value Types

* all of the basic types in Swift — integers, floating-point numbers, Booleans, strings, arrays and dictionaries — are value types
* All structures and enumerations are value types in Swift
* Swift’s Array and Dictionary types are implemented as structures
* For arrays, copying only takes place when you perform an action that has the potential to modify the length of the array

```text
someArray.unshare()
var copyArray = oldArray.copy()
```

### Stored Properties

* Stored properties are provided only by classes and structures
* If you create an instance of a structure and assign that instance to a constant, you cannot modify the instance’s properties, even if they were declared as variable properties. This behavior is due to structures being value types.
* The same is not true for classes, which are reference types. If you assign an instance of a reference type to a 「constant, you can still change that instance’s variable properties.

```text
class DataImporter {
    var fileName = "data.txt"
} 
class DataManager {
    @lazy var importer = DataImporter()
    var data = String[]()
} 
let manager = DataManager()
manager.data += "Some data"
manager.data += "Some more data"
// the DataImporter instance for the importer property has not yet been created
println(manager.importer.fileName)
// the DataImporter instance for the importer property has now been created, prints "data.txt"
```

### Computed Properties

* Computed properties are provided by classes, structures, and enumerations

```text
struct Point {
    var x = 0.0, y = 0.0}
struct Size {
    var width = 0.0, height = 0.0
}
struct Rect {
    var origin = Point()
    var size = Size()
    var center: Point {
    get {
        let centerX = origin.x + (size.width / 2)
        let centerY = origin.y + (size.height / 2)
        return Point(x: centerX, y: centerY)
    }
    set(newCenter) {
        origin.x = newCenter.x - (size.width / 2)
        origin.y = newCenter.y - (size.height / 2)
    }
    }
}
var square = Rect(origin: Point(x: 0.0, y: 0.0),
    size: Size(width: 10.0, height: 10.0))
let initialSquareCenter = square.center
square.center = Point(x: 15.0, y: 15.0)
println("square.origin is now at (\(square.origin.x), \(square.origin.y))")
// prints "square.origin is now at (10.0, 10.0)
```

* If a computed property’s setter does not define a name for the new value to be set, a default name of newValue is used:

```text
struct AlternativeRect {
    var origin = Point()
    var size = Size()
    var center: Point {
    get {
        let centerX = origin.x + (size.width / 2)
        let centerY = origin.y + (size.height / 2)
        return Point(x: centerX, y: centerY)
    }
    set {
        origin.x = newValue.x - (size.width / 2)
        origin.y = newValue.y - (size.height / 2)
    }
    }
}
```

* You can simplify the declaration of a read-only computed property by removing the get keyword and its braces:

```text
truct Cuboid {
    var width = 0.0, height = 0.0, depth = 0.0
    var volume: Double {
    return width * height * depth
    }
}
let fourByFiveByTwo = Cuboid(width: 4.0, height: 5.0, depth: 2.0)
println("the volume of fourByFiveByTwo is \(fourByFiveByTwo.volume)")
// prints "the volume of fourByFiveByTwo is 40.0
```

### Property Observers

* willSet is called just before the value is stored (newValue)
* didSet is called immediately after the new value is stored (oldValue)
* You don’t need to define property observers for non-overridden computed properties, because you can observe and respond to changes to their value from directly within the computed property’s setter.

```text
class StepCounter {
    var totalSteps: Int = 0 {
    willSet(newTotalSteps) {
        println("About to set totalSteps to \(newTotalSteps)")
    }
    didSet {
        if totalSteps > oldValue  {
            println("Added \(totalSteps - oldValue) steps")
        }
    }
    }
}
let stepCounter = StepCounter()
stepCounter.totalSteps = 200
// About to set totalSteps to 200
// Added 200 steps
stepCounter.totalSteps = 360
// About to set totalSteps to 360
// Added 160 steps
stepCounter.totalSteps = 896
// About to set totalSteps to 896
// Added 536 steps
```

### Type Properties

* For value types (that is, structures and enumerations), you can define stored and computed type properties. For classes, you can define computed type properties only.
* Unlike stored instance properties, you must always give stored type properties a default value.

```text
struct SomeStructure {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
    // return an Int value here
    }
}
enum SomeEnumeration {
    static var storedTypeProperty = "Some value."
    static var computedTypeProperty: Int {
    // return an Int value here
    }
}
class SomeClass {
    class var computedTypeProperty: Int {
    // return an Int value here
    }
}
```

### Instance Methods

* Swift gives the first parameter name in a method a local parameter name by default, and gives the second and subsequent parameter names both local and external parameter names by default.

```text
class Counter {
    var count: Int = 0
    func incrementBy(amount: Int, numberOfTimes: Int) {
        count += amount * numberOfTimes
    }
}
let counter = Counter()
counter.incrementBy(5, numberOfTimes: 3)
```

### Mutating Method

* Structures and enumerations are value types. By default, the properties of a value type cannot be modified from within its instance methods.
* However, if you need to modify the properties of your structure or enumeration within a particular method, you can opt in to mutating behavior for that method.
* Note that you cannot call a mutating method on a constant of structure type

```text
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveByX(deltaX: Double, y deltaY: Double) {
        x += deltaX
        y += deltaY
    }
}
var somePoint = Point(x: 1.0, y: 1.0)
somePoint.moveByX(2.0, y: 3.0)
println("The point is now at (\(somePoint.x), \(somePoint.y))")
// prints "The point is now at (3.0, 4.0)
```

* Mutating methods can assign an entirely new instance to the implicit self property:

```text
struct Point {
    var x = 0.0, y = 0.0
    mutating func moveByX(deltaX: Double, y deltaY: Double) {
        self = Point(x: x + deltaX, y: y + deltaY)
    }
}
```

* Mutating methods for enumerations can set the implicit self parameter to be a different member from the same enumeration:

```text
enum TriStateSwitch {
    case Off, Low, High
    mutating func next() {
        switch self {
        case Off:
            self = Low
        case Low:
            self = High
        case High:
            self = Off
        }
    }
}
var ovenLight = TriStateSwitch.Low
ovenLight.next()
// ovenLight is now equal to .High
ovenLight.next()
// ovenLight is now equal to .Off
```


### Type Methods

* A type method can call another type method with the other method’s name, without needing to prefix it with the type name. Similarly, type methods on structures and enumerations can access static properties by using the static property’s name without a type name prefix.

```text
struct LevelTracker {
    static var highestUnlockedLevel = 1
    static func unlockLevel(level: Int) {
        if level > highestUnlockedLevel { highestUnlockedLevel = level }
    }
    static func levelIsUnlocked(level: Int) -> Bool {
        return level <= highestUnlockedLevel
    }
    var currentLevel = 1
    mutating func advanceToLevel(level: Int) -> Bool {
        if LevelTracker.levelIsUnlocked(level) {
            currentLevel = level
            return true
        } else {
            return false
        }
    }
}
```

### Subscripts

```text
subscript(index: Int) -> Int {
    get {
        // return an appropriate subscript value here
    }
    set(newValue) {
        // perform a suitable setting action here
    }
}
subscript(index: Int) -> Int {
    // return an appropriate subscript value here
}
```

* Subscripts can take any number of input parameters, and these input parameters can be of any type. Subscripts can also return any type. Subscripts can use variable parameters and variadic parameters, but cannot use in-out parameters or provide default parameter values.

```text
struct Matrix {
    let rows: Int, columns: Int
    var grid: Double[]
    init(rows: Int, columns: Int) {
        self.rows = rows
        self.columns = columns
        grid = Array(count: rows * columns, repeatedValue: 0.0)
    }
    func indexIsValidForRow(row: Int, column: Int) -> Bool {
        return row >= 0 && row < rows && column >= 0 && column < columns
    }
    subscript(row: Int, column: Int) -> Double {
        get {
            assert(indexIsValidForRow(row, column: column), "Index out of range")
            return grid[(row * columns) + column]
        }
        set {
            assert(indexIsValidForRow(row, column: column), "Index out of range")
            grid[(row * columns) + column] = newValue
        }
    }
}
var matrix = Matrix(rows: 2, columns: 2)
matrix[0, 1] = 1.5
matrix[1, 0] = 3.2
```

### Inheritance

* Swift classes do not inherit from a universal base class
* initializers are not inherited by default in Swift
* Subclasses are only allowed to modify variable properties of superclasses during initialization. You can’t modify inherited constant properties of subclasses.

```text
class Bicycle: Vehicle {
    init() {
        super.init()
        numberOfWheels = 2
    }
}
```

### Overriding

```text
class Car: Vehicle {
    var speed: Double = 0.0
    init() {
        super.init()
        maxPassengers = 5
        numberOfWheels = 4
    }
    override func description() -> String {
        return super.description() + "; "
            + "traveling at \(speed) mph"
    }
}
```

* You must always state both the name and the type of the property you are overriding, to enable the compiler to check that your override matches a superclass property with the same name and type.
* You can present an inherited read-only property as a read-write property by providing both a getter and a setter in your subclass property override. You cannot, however, present an inherited read-write property as a read-only property.
* If you provide a setter as part of a property override, you must also provide a getter for that override.

```text
class SpeedLimitedCar: Car {
    override var speed: Double  {
    get {
        return super.speed
    }
    set {
        super.speed = min(newValue, 40.0)
    }
    }
}
```

* You cannot add property observers to inherited constant stored properties or inherited read-only computed properties.
* Note also that you cannot provide both an overriding setter and an overriding property observer.

```text
class AutomaticCar: Car {
    var gear = 1
    override var speed: Double {
    didSet {
        gear = Int(speed / 10.0) + 1
    }
    }
    override func description() -> String {
        return super.description() + " in gear \(gear)"
    }
}
```

### Preventing Overrides

* You can prevent a method, property, or subscript from being overridden by marking it as final. Do this by writing the @final attribute before its introducer keyword (such as @final var, @final func, @final class func, and @final subscript).
* You can mark an entire class as final by writing the @final attribute before the class keyword in its class definition (@final class).

### Initialization

```text
struct Celsius {
    var temperatureInCelsius: Double = 0.0
    init(fromFahrenheit fahrenheit: Double) {
        temperatureInCelsius = (fahrenheit - 32.0) / 1.8
    }
    init(fromKelvin kelvin: Double) {
        temperatureInCelsius = kelvin - 273.15
    }
}
let boilingPointOfWater = Celsius(fromFahrenheit: 212.0)
// boilingPointOfWater.temperatureInCelsius is 100.0
let freezingPointOfWater = Celsius(fromKelvin: 273.15)
// freezingPointOfWater.temperatureInCelsius is 0.0
```

* For value types, you use self.init to refer to other initializers from the same value type:

```text
「struct Size {
    var width = 0.0, height = 0.0
}
struct Point {
    var x = 0.0, y = 0.0
}
struct Rect {
    var origin = Point()
    var size = Size()
    init() {}
    init(origin: Point, size: Size) {
        self.origin = origin
        self.size = size
    }
    init(center: Point, size: Size) {
        let originX = center.x - (size.width / 2)
        let originY = center.y - (size.height / 2)
        self.init(origin: Point(x: originX, y: originY), size: size)
    }
}
let basicRect = Rect()
// basicRect's origin is (0.0, 0.0) and its size is (0.0, 0.0)
let originRect = Rect(origin: Point(x: 2.0, y: 2.0),
    size: Size(width: 5.0, height: 5.0))
// originRect's origin is (2.0, 2.0) and its size is (5.0, 5.0)
let centerRect = Rect(center: Point(x: 4.0, y: 4.0),
    size: Size(width: 3.0, height: 3.0))
// centerRect's origin is (2.5, 2.5) and its size is (3.0, 3.0)
```

### Designated and Convenience Initializers

```text
class Food {
    var name: String
    init(name: String) {
        self.name = name
    }
    convenience init() {
        self.init(name: "[Unnamed]")
    }
}
let namedMeat = Food(name: "Bacon")
// namedMeat's name is "Bacon
let mysteryMeat = Food()
// mysteryMeat's name is "[Unnamed]
class RecipeIngredient: Food {
    var quantity: Int
    init(name: String, quantity: Int) {
        self.quantity = quantity
        super.init(name: name)
    }
    convenience init(name: String) {
        self.init(name: name, quantity: 1)
    }
}
let oneMysteryItem = RecipeIngredient() // automatically inherits
let oneBacon = RecipeIngredient(name: "Bacon")
let sixEggs = RecipeIngredient(name: "Eggs", quantity: 6)
class ShoppingListItem: RecipeIngredient {
    var purchased = false
    var description: String {
    var output = "\(quantity) x \(name.lowercaseString)"
        output += purchased ? " ✔" : " ✘"
        return output
    }
}
var breakfastList = [
    ShoppingListItem(),
    ShoppingListItem(name: "Bacon"),
    ShoppingListItem(name: "Eggs", quantity: 6),
]
breakfastList[0].name = "Orange juice"
breakfastList[0].purchased = true
for item in breakfastList {
    println(item.description)
}
// 1 x orange juice ✔
// 1 x bacon ✘
// 6 x eggs ✘
```

* you can use a closure or global function to provide a customized default value

```text
struct Checkerboard {
    let boardColors: Bool[] = {
        var temporaryBoard = Bool[]()
        var isBlack = false
        for i in 1...10 {
            for j in 1...10 {
                temporaryBoard.append(isBlack)
                isBlack = !isBlack
            }
            isBlack = !isBlack
        }
        return temporaryBoard
        }()
    func squareIsBlackAtRow(row: Int, column: Int) -> Bool {
        return boardColors[(row * 10) + column]
    }
}
```

### Deinitialization

* Deinitializers are only available on class types

### Weak References

```text
class Person {
    let name: String
    init(name: String) { self.name = name }
    var apartment: Apartment?
    deinit { println("\(name) is being deinitialized") }
}
class Apartment {
    let number: Int
    init(number: Int) { self.number = number }
    weak var tenant: Person?
    deinit { println("Apartment #\(number) is being deinitialized") }
}
```

### Unowned References

```text
class Customer {
    let name: String
    var card: CreditCard?
    init(name: String) {
        self.name = name
    }
    deinit { println("\(name) is being deinitialized") }
}
class CreditCard {
    let number: Int
    unowned let customer: Customer
    init(number: Int, customer: Customer) {
        self.number = number
        self.customer = customer
    }
    deinit { println("Card #\(number) is being deinitialized") }
}
```

* combine an unowned property on one class with an implicitly unwrapped optional property on the other class

```text
class Country {
    let name: String
    let capitalCity: City!
    init(name: String, capitalName: String) {
        self.name = name
        self.capitalCity = City(name: capitalName, country: self)
    }
}
class City {
    let name: String
    unowned let country: Country
    init(name: String, country: Country) {
        self.name = name
        self.country = country
    }
}
```

### Capture List

```text
@lazy var someClosure: (Int, String) -> String = {
    [unowned self] (index: Int, stringToProcess: String) -> String in
    // closure body goes here
}
@lazy var someClosure: () -> String = {
    [unowned self] in
    // closure body goes here
}
```

### Type Casting

* AnyObject

```text
for object in someObjects {
    let movie = object as Movie
    println("Movie: '\(movie.name)', dir. \(movie.director)")
}
for movie in someObjects as Movie[] {
    println("Movie: '\(movie.name)', dir. \(movie.director)")
}
```

* Any

```text
for thing in things {
    switch thing {
    case 0 as Int:
        println("zero as an Int")
    case 0 as Double:
        println("zero as a Double")
    case let someInt as Int:
        println("an integer value of \(someInt)")
    case let someDouble as Double where someDouble > 0:
        println("a positive double value of \(someDouble)")
    case is Double:
        println("some other double value that I don't want to print")
    case let someString as String:
        println("a string value of \"\(someString)\"")
    case let (x, y) as (Double, Double):
        println("an (x, y) point at \(x), \(y)")
    case let movie as Movie:
        println("a movie called '\(movie.name)', dir. \(movie.director)")
    default:
        println("something else")
    }
}
```

### Extensions

```text
extension SomeType {
    // new functionality to add to SomeType goes here
}
extension SomeType: SomeProtocol, AnotherProtocol {
    // implementation of protocol requirements goes here
}
```

### Protocols

* [Private Methods and Properties in Swift](http://devblog.reverb.com/post/88673812266/private-methods-and-properties-in-swift)

```text
protocol SomeProtocol {
    var mustBeSettable: Int { get set }
    var doesNotNeedToBeSettable: Int { get }
}
protocol AnotherProtocol {
    class var someTypeProperty: Int { get set }
}
struct SomeStructure: FirstProtocol, AnotherProtocol {
    // structure definition goes here
}
class SomeClass: SomeSuperclass, FirstProtocol, AnotherProtocol {
    // class definition goes here
}
```

### Protocol Inheritance

```text
protocol InheritingProtocol: SomeProtocol, AnotherProtocol {
    // protocol definition goes here
}
```

### Protocol Composition

```text
protocol Named {
    var name: String { get }
}
protocol Aged {
    var age: Int { get }
}
struct Person: Named, Aged {
    var name: String
    var age: Int
}
func wishHappyBirthday(celebrator: protocol<Named, Aged>) {
    println("Happy birthday \(celebrator.name) - you're \(celebrator.age)!")
}
let birthdayPerson = Person(name: "Malcolm", age: 21)
wishHappyBirthday(birthdayPerson)
```

### Checking for Protocol Conformance

* Note also that @objc protocols can be adopted only by classes, and not by structures or enumerations. If you mark your protocol as @objc in order to check for conformance, you will be able to apply that protocol only to class types.

```text
@objc protocol HasArea {
    var area: Double { get }
}
```

### Optional Protocol Requirements

* Optional protocol requirements can only be specified if your protocol is marked with the @objc attribute.

```text
@objc protocol CounterDataSource {
    @optional func incrementForCount(count: Int) -> Int
    @optional var fixedIncrement: Int { get }
}
```

### Generic Functions

```text
func swapTwoValues<T>(inout a: T, inout b: T) {
    let temporaryA = a
    a = b
    b = temporaryA
}
```

### Generic Types

```text
struct Stack<T> {
    var items = T[]()
    mutating func push(item: T) {
        items.append(item)
    }
    mutating func pop() -> T {
        return items.removeLast()
    }
}
var stackOfStrings = Stack<String>()
```

### Type Constraints

```text
func someFunction<T: SomeClass, U: SomeProtocol>(someT: T, someU: U) {
    // function body goes here
}
```

### Associated Types

```text
protocol Container {
    typealias ItemType
    mutating func append(item: ItemType)
    var count: Int { get }
    subscript(i: Int) -> ItemType { get }
}
```

### Where Clauses

```text
func allItemsMatch<
    C1: Container, C2: Container
    where C1.ItemType == C2.ItemType, C1.ItemType: Equatable>
    (someContainer: C1, anotherContainer: C2) -> Bool {
        // check that both containers contain the same number of items
        if someContainer.count != anotherContainer.count {
            return false
        }
        // check each pair of items to see if they are equivalent
        for i in 0..someContainer.count {
            if someContainer[i] != anotherContainer[i] {
                return false
            }
        }
        // all items match, so return true
        return true
}
```

### Operator Functions

```text
struct Vector2D {
    var x = 0.0, y = 0.0
}
@infix func + (left: Vector2D, right: Vector2D) -> Vector2D {
    return Vector2D(x: left.x + right.x, y: left.y + right.y)
}
@prefix func - (vector: Vector2D) -> Vector2D {
    return Vector2D(x: -vector.x, y: -vector.y)
}
@assignment func += (inout left: Vector2D, right: Vector2D) {
    left = left + right
}
@prefix @assignment func ++ (inout vector: Vector2D) -> Vector2D {
    vector += Vector2D(x: 1.0, y: 1.0)
    return vector
}
@infix func == (left: Vector2D, right: Vector2D) -> Bool {
    return (left.x == right.x) && (left.y == right.y)
}
@infix func != (left: Vector2D, right: Vector2D) -> Bool {
    return !(left == right)
}
```

### Custom Operators

* Custom operators can be defined only with the characters / = - + * % < > ! & | ^ . ~

```text
operator prefix +++ {}
operator infix +- { associativity left precedence 140 }
```
