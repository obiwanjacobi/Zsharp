# Samples

- [Fibonacci](#fibonacci)
- [Bubble Sort](#bubble-sort)
- [Reverse String](#reverse-string)
- [FizzBuzz](#fizzbuzz)
- [Greatest Common Divisor](#greatest-common-divisor)
- [Sieve of Eratosthenes](#sieve-of-eratosthenes)
- [Binary Search](#binary-search)
- [Word Count](#word-count)
- [Enums: Traffic Light](#enums-traffic-light)
  - [Flags](#flags)
- [Custom Data Types: Temperature](#custom-data-types-temperature)
- [Structures: Bank Account](#structures-bank-account)
- [Constrained Variant: Shapes](#constrained-variant-shapes)
- [Interfaces](#interfaces)
- [Optional Values](#optional-values)
- [Errors and Exceptions](#errors-and-exceptions)
- [Lambdas and Higher-Order Functions](#lambdas-and-higher-order-functions)
- [Async: Parallel Downloads](#async-parallel-downloads)
- [Bits and Bit Fields](#bits-and-bit-fields)

---

## Fibonacci

```csharp
// recursive function
fib: (n: U8) -> U32 =
    //if n = 0 or n = 1
    if n in (0, 1)
        return n
    return fib(n - 1) + fib(n - 2)

// call 42'nd fibonacci number
f := fib(42)
// f = 267914296
```

---

## Bubble Sort

```csharp
// bubble sort on an array (template: '>' is resolved for T at compile time)
sort: <#T>(arr: Mut<Array<T>>) =
    l := arr.Length
    // an expression as end needs ( )
    loop i in (0..(l - 1))
        loop j in (0..(l - i - 1))
            if arr[j] > arr[j + 1]
                // swap operator
                arr[j] <=> arr[j + 1]

// call sort on this (mutable) array
unsorted :=^ (12, 42, 101, 45, 76, 82, 37)
sort(unsorted^)     // ^: the call changes unsorted
// unsorted = (12, 37, 42, 45, 76, 82, 101)
```

---

## Reverse String

```csharp
reverse: (input: Str) -> Str =
    output :=^ ""
    // minus-sign loops in reverse
    loop i in -(0..input.Length)
        // <+ appends (concatenates) a character
        output <+= input[i]
    return output

s := "Hello World"
r := reverse(s)
// r = "dlroW olleH"
```

---

## FizzBuzz

```csharp
#use System

fizzBuzz: (n: U8) -> Str =
    if n % 15 = 0
        return "FizzBuzz"
    else if n % 3 = 0
        return "Fizz"
    else if n % 5 = 0
        return "Buzz"
    // every string literal can hold {expressions}
    return "{n}"

// '..=' includes the end: 1 to 100
loop i in (1..=100)
    Console.WriteLine(fizzBuzz(i))
```

---

## Greatest Common Divisor

```csharp
// iterative: a 'while' loop and a deconstructing assignment
gcd: (a: U32, b: U32) -> U32 =
    x :=^ a
    y :=^ b
    loop y <> 0
        x, y = ...{ y, x % y }
    return x

// recursive: an expression body with the ternary operator
gcdRec: (a: U32, b: U32) -> U32 = (b = 0) ? a ; gcdRec(b, a % b)

g := gcd(84, 36)
// g = 12
```

---

## Sieve of Eratosthenes

```csharp
primesBelow: (n: I32) -> List<I32> =
    composite :=^ Array<Bool>(n)    // n x false
    primes :=^ List<I32>()
    loop i in (2..n)
        if composite[i]
            continue
        primes <+= i
        // an expression as start needs ( ); the step follows the '/'
        loop j in ((i * i)..n / i)
            composite[j] = true
    return primes

p := primesBelow(30)
// p = (2, 3, 5, 7, 11, 13, 17, 19, 23, 29)
```

---

## Binary Search

```csharp
// returns Nothing when the target is not found
binarySearch: (items: Array<I32>, target: I32) -> I32? =
    lo: I32 =^ 0
    hi: I32 =^ items.Length
    loop lo < hi
        mid := lo + (hi - lo) / 2
        if items[mid] = target
            return mid
        else if items[mid] < target
            lo = mid + 1
        else
            hi = mid
    return _

sorted: Array<I32> = (2, 5, 8, 12, 16, 23, 38, 56, 72, 91)
i := binarySearch(sorted, 23) ?? -1
// i = 5
j := binarySearch(sorted, 7) ?? -1
// j = -1
```

---

## Word Count

```csharp
countWords: (text: Str) -> Dictionary<Str, U32> =
    counts :=^ Dictionary<Str, U32>()
    loop word in text.ToLower().Split(' ')[*]
        // safe index [?key]: Nothing when the key is missing
        counts[word] = (counts[?word] ?? 0) + 1
    return counts

wc := countWords("The cat and the hat and the bat")
the := wc[?"the"] ?? 0
// the = 3
```

---

## Enums: Traffic Light

```csharp
#use System

Light
    red, yellow, green

next: (self: Light) -> Light =
    return match self
        Light.red -> Light.green
        Light.green -> Light.yellow
        Light.yellow -> Light.red

// seconds to stay in each state
duration: (self: Light) -> U8 =
    return match self
        Light.red -> 30
        Light.yellow -> 5
        Light.green -> 25

light :=^ Light.red
loop 6
    Console.WriteLine("{light} for {light.duration()} seconds")
    light = light.next()
```

### Flags

```csharp
// auto numbering on bit positions: 1, 2, 4
Access: Bits(3)
    read, write, execute

rw := Access.read | Access.write
canWrite := (rw & Access.write) = Access.write
// canWrite = true
canRun := (rw & Access.execute) = Access.execute
// canRun = false
```

---

## Custom Data Types: Temperature

```csharp
Celsius: F64
    # value >= -273.15      // absolute zero
Fahrenheit: F64 _

// a conversion function is named after the target type
Fahrenheit: (self: Celsius) -> Fahrenheit =
    // the operators of F64 do not work on Celsius: convert to the base type first
    return Fahrenheit(self.F64() * 9.0 / 5.0 + 32.0)

c: Celsius = 21.5
f := c.Fahrenheit()
// f = 70.7

x := c + f                  // error! different data types
t: Celsius = -300.0         // error! fails the rule (checked at compile time)
```

---

## Structures: Bank Account

```csharp
Account: Mut                // mutable structure type
    owner: Str
    balance: I64
    # balance >= 0          // field validation rule

// Account^ is Mut<Account>: the function changes the instance
deposit: (self: Account^, amount: U32) =
    self.balance += amount

withdraw: (self: Account^, amount: U32) -> I64! =
    if amount > self.balance
        return Error("Insufficient funds: {self.balance} available, {amount} requested.")
    self.balance -= amount
    return self.balance

acc :=^ Account
    owner = "Ann"
    balance = 100

acc^.deposit(50)                        // ^: the call can change acc
left := acc^.withdraw(500) !! 0         // error fallback
// left = 0, acc.balance = 150

msg := match acc^.withdraw(30)
    b: I64 -> "New balance: {b}"
    err: Error -> "Withdrawal failed."
// msg = "New balance: 120"
```

---

## Constrained Variant: Shapes

```csharp
#use System

Circle
    radius: F64
Rect
    width: F64
    height: F64
Triangle
    base: F64
    height: F64

Shape: Circle or Rect or Triangle

area: (self: Shape) -> F64 =
    return match self
        c: Circle -> Math.PI * c.radius ** 2
        r: Rect -> r.width * r.height
        t: Triangle -> 0.5 * t.base * t.height

circle: Circle = { radius = 1.0 }
rect: Rect = { width = 2.0, height = 3.0 }
triangle: Triangle = { base = 4.0, height = 1.5 }

shapes: Array<Shape> = (circle, rect, triangle)
areas := shapes.>area()     // select: area() for every item, Array<F64>
total := areas.Sum()        // .NET Linq
// total = 12.14...
```

---

## Interfaces

```csharp
Measurable<#S>
    area: (self: S) -> F64 = _
    perimeter: (self: S) -> F64 = _
    // with a body: a default implementation
    describe: (self: S) -> Str = "area {self.area():F2}, perimeter {self.perimeter():F2}"

Square
    side: F64

// Square implements Measurable implicitly, by having its functions
area: (self: Square) -> F64 = self.side * self.side
perimeter: (self: Square) -> F64 = 4.0 * self.side
// no describe: Square gets the default implementation

// T must implement Measurable (checked at compile time)
totalArea: <#T: Measurable>(items: Array<T>) -> F64 =
    total: F64 =^ 0.0
    loop item in items[*]
        total += item.area()
    return total

squares: Array<Square> = ({ 1.0 }, { 2.0 }, { 3.0 })
a := totalArea(squares)
// a = 14.0
d := squares[0].describe()
// d = "area 1.00, perimeter 4.00"
```

---

## Optional Values

```csharp
#use System

Person
    name: Str
    email: Str?             // may be missing

domainOf: (email: Str) -> Str? =
    at := email.IndexOf('@')
    if at < 0
        return _
    return email.Substring(at + 1)

people: Array<Person> = (
    { name = "Ann", email = "ann@example.com" },
    { name = "Bob", email = _ },
)

loop p in people[*]
    // ?: only call domainOf when p.email has a value; ??: the fallback
    domain := domainOf(?p.email) ?? "(none)"
    Console.WriteLine("{p.name}: {domain}")
// Ann: example.com
// Bob: (none)

// a .NET Try-method in the optional style: I32?
n := Int32.TryParse("42") ?? 0
```

---

## Errors and Exceptions

```csharp
#use System
#use System.IO

// a custom error: derive from Error
ConfigError: Error
    line: I32

Setting
    key: Str
    value: Str

parseLine: (text: Str, lineNr: I32) -> Setting! =
    parts := text.Split('=')
    if parts.Length <> 2
        err := ConfigError
            line = lineNr
        return Error("Expected 'key = value'.", err)
    return { key = parts[0].Trim(), value = parts[1].Trim() }

// no match: an error of parseLine propagates to the caller (the function is '!')
readConfig: (path: Str) -> Dictionary<Str, Str>! =
    cfg :=^ Dictionary<Str, Str>()
    loop (line, i) in File.ReadAllLines(path)[*]
        s := parseLine(line, i + 1)     // s: Setting, not Err<Setting>
        cfg[s.key] = s.value
    return cfg

// handle the value, the errors and the exceptions in one place
settings := match readConfig("app.cfg")
    d: Dictionary<Str, Str> -> d
    e: ConfigError ->
        Console.WriteLine("Syntax error on line {e.line}.")
        Dictionary<Str, Str>()
    ex: FileNotFoundException -> Dictionary<Str, Str>()
```

---

## Lambdas and Higher-Order Functions

```csharp
Person
    name: Str
    age: U8

people: Array<Person> = (
    { "Alice", 34 },                // in field order
    { "Bob", 17 },
    { name = "Carol", age = 52 },   // by name
)

// lambdas as arguments to .NET Linq functions
adults := people.Where((p) => p.age >= 18).OrderBy((p) => p.name).ToArray()
names := adults.>name
// names = ("Alice", "Carol")

// a function that takes a function
applyTwice: (f: Fn<(I32) -> I32>, x: I32) -> I32 = f(f(x))

// a function that returns a lambda: the lambda captures n
makeAdder: (n: I32) -> Fn<(I32) -> I32> =
    return (x) => |n| x + n

add5 := makeAdder(5)
r := applyTwice(add5, 10)
// r = 20
```

---

## Async: Parallel Downloads

```csharp
#use System.Net.Http
#use System.Threading

// Async<T>: calls to async functions are awaited implicitly
pageSize: (client: HttpClient, url: Str, ct: CancellationToken) -> Async<I32> =
    body := client.GetStringAsync(url, ct)
    return body.Length

compareSizes: (ct: CancellationToken) -> Async<Str> =
    scope client := HttpClient()    // disposed at the end of the function
    |use ct|                        // ct is passed as an implicit argument
        // run both calls in parallel and collect the results
        a, b :=>> (pageSize(client, "https://example.com"), pageSize(client, "https://example.org"))
        return (a > b) ? "example.com is larger" ; "example.org is larger"
```

---

## Bits and Bit Fields

```csharp
// RGB565: the compiler packs the bit fields, the first field takes the lowest bits
Rgb565
    blue: Bits(5)       // bit 0-4
    green: Bits(6)      // bit 5-10
    red: Bits(5)        // bit 11-15

magenta: Rgb565 = { blue = 31, green = 0, red = 31 }

// the same by hand, from 8-bit channels
pack: (r: U8, g: U8, b: U8) -> U16 =
    // widen first: a shift is done in the type of its left operand
    return ((r.U16() >> 3) << 11) | ((g.U16() >> 2) << 5) | (b.U16() >> 3)

// count the bits that are set
popCount: (v: U32) -> U8 =
    n: U8 =^ 0
    x :=^ v
    loop x <> 0
        x &= x - 1      // clear the lowest bit that is set
        n++
    return n

bits := popCount(0b1011_0110)
// bits = 5
```
