## Simple Values

- `let` to make a constant
- `var` to make a variable

```swift
var myVar = "Hello"
let implicitInteger = 70
let implicitDouble = 70.0
let explicitDouble: Double = 70
```

Values are never implicitly converted to another type, need to explicitly cast them:

```swift
let label = "The width is "
let width = 94
let widthLabel = label + String(width)
```

String interpolation with `\()`

```swift
let apples = 3
let oranges = 5
let appleSummary = "I have \(apples) apples."
```

Multi-line strings with `"""`, indentation before each line is removed.

```swift
"""
Hello
  Multiline
  Strings
"""
```

Arrays using `[]`, access elements by index  or key in brackets, comma is allowed after the last element

```swift
var shoppingList = ["water", "milk", "bread",]
shoppingList[1] = "juice"
```
