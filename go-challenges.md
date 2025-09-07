# Go Language Mastery Through Problems
*For TypeScript/Node.js developers transitioning to Go*

## Part 1: Variables, Types & Zero Values

### Challenge 1.1: Type System Exploration
```go
// Create a program that demonstrates:
// 1. Declare variables using var, := and const
// 2. Show what happens with uninitialized variables (zero values)
// 3. Demonstrate type inference vs explicit typing
// 4. Show the difference between = and := 
// 5. Try to reassign a constant and observe the error

// Your task: Fix this code and explain each concept
package main

func main() {
    // Fix these declarations
    var name          // What's wrong here?
    age := 
    const pi = 3.14
    pi = 3.14159      // What happens?
    
    var count int     // What's the value of count?
    var active bool   // What's the value of active?
    var price float64 // What's the value of price?
    var label string  // What's the value of label?
    
    // Bonus: Can you use := outside a function?
}
```

### Challenge 1.2: Type Conversion Gotchas
```go
// Unlike TypeScript's loose typing, Go requires explicit conversions
// Complete this program to handle type conversions properly

func typeChallenge() {
    var x int = 42
    var y float64 = // Convert x to float64
    var z int = // Convert y back to int
    
    // This is different from TypeScript!
    var str string = "123"
    var num int = // Convert str to int (hint: needs strconv)
    
    // What happens with overflow?
    var bigNum int64 = 9223372036854775807
    var smallNum int8 = // Try to convert bigNum to int8
}
```

## Part 2: Pointers (The Big Difference from JS/TS)

### Challenge 2.1: Pointer Fundamentals
```go
// Pointers don't exist in JavaScript. Master them with this challenge:
// Task: Implement swap() using pointers to actually swap values

func main() {
    x, y := 5, 10
    
    // This won't work - why?
    swapWrong(x, y)
    fmt.Println(x, y) // Still 5, 10
    
    // Fix this using pointers
    swapRight(&x, &y)
    fmt.Println(x, y) // Should be 10, 5
}

func swapWrong(a, b int) {
    // Why doesn't this work?
    a, b = b, a
}

func swapRight(a, b *int) {
    // Implement this correctly
}
```

### Challenge 2.2: Pointer vs Value Receivers
```go
// This is crucial for Go structs (like classes in TS)
// Task: Understand when to use pointer vs value receivers

type BankAccount struct {
    balance float64
}

// Which one actually modifies the account?
func (a BankAccount) depositValue(amount float64) {
    a.balance += amount
}

func (a *BankAccount) depositPointer(amount float64) {
    a.balance += amount
}

func main() {
    account := BankAccount{balance: 100}
    
    account.depositValue(50)
    fmt.Println(account.balance) // What's printed?
    
    account.depositPointer(50)
    fmt.Println(account.balance) // What's printed?
    
    // Bonus: When would you use value receiver?
}
```

### Challenge 2.3: Nil Pointer Dereference
```go
// Unlike JS undefined/null, Go nil pointers will crash
// Task: Fix this code to handle nil safely

type User struct {
    Name string
    Age  int
}

func getUserAge(u *User) int {
    // This will panic if u is nil - fix it!
    return u.Age
}

func main() {
    var user *User // This is nil!
    
    age := getUserAge(user) // Boom! Fix getUserAge to handle this
    
    // Also implement: safe navigation like JS optional chaining
    // In JS: user?.address?.city
    // In Go: ?
}
```

## Part 3: Arrays vs Slices (Think JS Arrays but Different)

### Challenge 3.1: Array vs Slice Behavior
```go
// Arrays are fixed-size, Slices are dynamic (like JS arrays)
// Task: Demonstrate the key differences

func arrayVsSlice() {
    // Arrays have fixed size
    var arr [3]int = [3]int{1, 2, 3}
    // arr[3] = 4 // What happens?
    
    // Slices are dynamic
    var slice []int = []int{1, 2, 3}
    slice = append(slice, 4) // This works!
    
    // Tricky: What happens here?
    arr2 := arr  // Copy or reference?
    arr2[0] = 999
    fmt.Println(arr[0])  // What prints?
    
    slice2 := slice  // Copy or reference?
    slice2[0] = 999
    fmt.Println(slice[0])  // What prints?
    
    // Challenge: Implement a function that truly copies a slice
}
```

### Challenge 3.2: Slice Internals
```go
// Slices have underlying arrays - understand capacity vs length
// Task: Predict the output without running

func sliceInternals() {
    slice := make([]int, 3, 5) // length=3, capacity=5
    fmt.Println(len(slice), cap(slice))
    
    slice = append(slice, 4, 5)
    fmt.Println(len(slice), cap(slice))
    
    slice = append(slice, 6) // What happens to capacity?
    fmt.Println(len(slice), cap(slice))
    
    // Tricky: Sub-slicing
    newSlice := slice[1:3]
    newSlice[0] = 999
    fmt.Println(slice[1]) // What prints?
    
    // Challenge: When does append create a new underlying array?
}
```

## Part 4: Maps (Like JS Objects but Typed)

### Challenge 4.1: Map Operations & Safety
```go
// Maps are like JS objects but with consistent types
// Task: Handle map operations safely

func mapChallenge() {
    // Create a map (like JS: const users = {})
    users := make(map[string]int)
    users["alice"] = 25
    
    // Safe access (like JS: users.bob || defaultValue)
    age := users["bob"]  // What's the value if "bob" doesn't exist?
    
    // The Go way - comma ok idiom
    age, exists := users["bob"]
    if !exists {
        // Handle missing key
    }
    
    // Challenge: Implement a function like JS Object.keys()
    func getKeys(m map[string]int) []string {
        // Your implementation
    }
    
    // Tricky: Can you use a slice as a map key? Why/why not?
}
```

### Challenge 4.2: Map Concurrent Access
```go
// Unlike JS, Go maps aren't safe for concurrent access
// Task: Fix this race condition

func mapRaceCondition() {
    m := make(map[int]int)
    
    // This will cause a race condition!
    go func() {
        for i := 0; i < 1000; i++ {
            m[i] = i
        }
    }()
    
    go func() {
        for i := 0; i < 1000; i++ {
            _ = m[i]
        }
    }()
    
    // Fix this using sync.Mutex or sync.Map
}
```

## Part 5: Interfaces (Think TypeScript Interfaces but Different)

### Challenge 5.1: Interface Implementation
```go
// Go interfaces are implicit (no "implements" keyword)
// Task: Make different types satisfy the same interface

type Speaker interface {
    Speak() string
}

type Dog struct {
    Name string
}

type Cat struct {
    Name string
}

// Make Dog and Cat implement Speaker
// Unlike TS, no explicit "implements" needed!

func makeSound(s Speaker) {
    fmt.Println(s.Speak())
}

func main() {
    dog := Dog{Name: "Rex"}
    cat := Cat{Name: "Whiskers"}
    
    makeSound(dog) // Should work
    makeSound(cat) // Should work
}
```

### Challenge 5.2: Empty Interface & Type Assertions
```go
// interface{} is like TypeScript's 'any' type
// Task: Handle dynamic types safely

func processAny(val interface{}) {
    // Type assertion (like TS type guards)
    
    // Method 1: Direct assertion (can panic!)
    str := val.(string) // What if val isn't a string?
    
    // Method 2: Safe assertion
    if str, ok := val.(string); ok {
        // Use str safely
    }
    
    // Method 3: Type switch (like TS discriminated unions)
    switch v := val.(type) {
    case string:
        // v is string here
    case int:
        // v is int here
    default:
        // unknown type
    }
    
    // Challenge: Implement a generic Print function that handles any type
}
```

### Challenge 5.3: Interface Composition
```go
// Compose interfaces like TypeScript interface extension
// Task: Build a hierarchy of interfaces

type Reader interface {
    Read([]byte) (int, error)
}

type Writer interface {
    Write([]byte) (int, error)
}

// Compose interfaces (like TS interface extends)
type ReadWriter interface {
    Reader
    Writer
}

// Challenge: Implement a struct that satisfies ReadWriter
// Bonus: What's the difference from TS interface extension?
```

## Part 6: Functions & Closures

### Challenge 6.1: Multiple Return Values
```go
// Go can return multiple values (unlike JS/TS)
// Task: Master error handling pattern

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

func main() {
    // The Go way of error handling (no try-catch!)
    result, err := divide(10, 0)
    if err != nil {
        // Handle error
    }
    
    // Challenge: Convert this JS style code to Go:
    // async function fetchUser(id) {
    //   try {
    //     const user = await api.getUser(id)
    //     return user
    //   } catch(e) {
    //     console.error(e)
    //   }
    // }
}
```

### Challenge 6.2: Defer, Panic, Recover
```go
// Go's unique control flow mechanisms
// Task: Understand defer and panic recovery

func riskyOperation() {
    // Defer runs when function exits (like finally in JS)
    defer fmt.Println("This always runs")
    
    // Multiple defers run in LIFO order
    defer fmt.Println("Second")
    defer fmt.Println("First")
    
    // Panic is like throwing an error
    panic("something went wrong")
}

func safeCaller() {
    // Recover from panic (like catch)
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered from:", r)
        }
    }()
    
    riskyOperation()
    fmt.Println("This won't print")
}

// Challenge: Implement a function that ensures a file is always closed
// even if an error occurs (like try-finally in JS)
```

### Challenge 6.3: Closures and Function Types
```go
// Closures work similarly to JavaScript
// Task: Implement higher-order functions

func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

// Challenge 1: Implement a debounce function like in JS
func debounce(fn func(), delay time.Duration) func() {
    // Your implementation
}

// Challenge 2: Implement map/filter/reduce for slices
func Map(slice []int, fn func(int) int) []int {
    // Your implementation
}
```

## Part 7: Structs & Methods (Go's "Classes")

### Challenge 7.1: Struct Embedding (Inheritance Alternative)
```go
// Go doesn't have classes or inheritance, it has embedding
// Task: Achieve inheritance-like behavior

type Person struct {
    Name string
    Age  int
}

func (p Person) Introduce() string {
    return fmt.Sprintf("Hi, I'm %s", p.Name)
}

type Employee struct {
    Person // Embedding - like inheritance
    Salary float64
}

func main() {
    emp := Employee{
        Person: Person{Name: "Alice", Age: 30},
        Salary: 75000,
    }
    
    // Can call Person methods on Employee
    fmt.Println(emp.Introduce())
    
    // Can access Person fields directly
    fmt.Println(emp.Name) // Not emp.Person.Name
    
    // Challenge: What happens if Employee also has an Introduce method?
    // How is this different from JS class inheritance?
}
```

### Challenge 7.2: Constructor Pattern
```go
// Go doesn't have constructors, but has patterns
// Task: Implement proper constructor patterns

type Server struct {
    host string
    port int
    // optional fields
    timeout time.Duration
    maxConn int
}

// Pattern 1: NewXXX function
func NewServer(host string, port int) *Server {
    return &Server{
        host:    host,
        port:    port,
        timeout: 30 * time.Second, // defaults
        maxConn: 100,
    }
}

// Pattern 2: Functional options (advanced)
type ServerOption func(*Server)

func WithTimeout(t time.Duration) ServerOption {
    return func(s *Server) {
        s.timeout = t
    }
}

func NewServerWithOptions(host string, port int, opts ...ServerOption) *Server {
    s := &Server{host: host, port: port}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage: server := NewServerWithOptions("localhost", 8080, WithTimeout(60*time.Second))

// Challenge: Implement a builder pattern like in Java/TS
```

## Part 8: Goroutines & Channels (Concurrency)

### Challenge 8.1: Basic Goroutines
```go
// Goroutines are like lightweight threads (not like JS async/await)
// Task: Understand goroutine execution

func main() {
    // This might not print! Why?
    go fmt.Println("Hello from goroutine")
    
    // Fix it:
    go func() {
        fmt.Println("Hello from goroutine")
    }()
    time.Sleep(100 * time.Millisecond) // Bad practice! We'll fix this
    
    // Challenge: Convert this JS code to Go:
    // Promise.all([
    //   fetch('/api/user'),
    //   fetch('/api/posts'),
    //   fetch('/api/comments')
    // ])
}
```

### Challenge 8.2: Channels for Communication
```go
// Channels are Go's way of communication between goroutines
// Task: Master channel operations

func channelBasics() {
    // Unbuffered channel (synchronous)
    ch := make(chan int)
    
    go func() {
        ch <- 42 // Send
    }()
    
    value := <-ch // Receive
    
    // Buffered channel (asynchronous up to buffer size)
    buffered := make(chan int, 3)
    buffered <- 1 // Doesn't block
    buffered <- 2 // Doesn't block
    buffered <- 3 // Doesn't block
    // buffered <- 4 // This would block!
    
    // Challenge: Implement a worker pool pattern
    func workerPool(jobs <-chan int, results chan<- int) {
        // Your implementation
    }
}
```

### Challenge 8.3: Select Statement
```go
// Select is like switch for channels
// Task: Handle multiple channels

func selectPattern() {
    ch1 := make(chan string)
    ch2 := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        ch1 <- "one"
    }()
    
    go func() {
        time.Sleep(2 * time.Second)
        ch2 <- "two"
    }()
    
    // Select waits on multiple channels
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Println(msg1)
        case msg2 := <-ch2:
            fmt.Println(msg2)
        case <-time.After(3 * time.Second):
            fmt.Println("timeout")
        }
    }
    
    // Challenge: Implement a cancellable operation using context
}
```

## Part 9: Error Handling (Very Different from JS)

### Challenge 9.1: Error as Values
```go
// Errors are values, not exceptions
// Task: Implement custom errors

type ValidationError struct {
    Field string
    Value interface{}
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation failed for field %s: %v", e.Field, e.Value)
}

func validateAge(age int) error {
    if age < 0 {
        return ValidationError{Field: "age", Value: age}
    }
    if age > 150 {
        return fmt.Errorf("age %d is unrealistic", age)
    }
    return nil
}

// Challenge: Implement error wrapping like JS error cause
func processUser() error {
    err := validateAge(-5)
    if err != nil {
        // Wrap error with context
        return fmt.Errorf("user processing failed: %w", err)
    }
    return nil
}
```

### Challenge 9.2: Error Handling Patterns
```go
// Common Go patterns for error handling
// Task: Implement robust error handling

// Pattern 1: Early return
func readFile(path string) ([]byte, error) {
    file, err := os.Open(path)
    if err != nil {
        return nil, err // Early return on error
    }
    defer file.Close()
    
    return ioutil.ReadAll(file)
}

// Pattern 2: Error grouping
func processMultiple(items []string) error {
    var errs []error
    
    for _, item := range items {
        if err := process(item); err != nil {
            errs = append(errs, err)
        }
    }
    
    if len(errs) > 0 {
        // Combine errors
        return fmt.Errorf("multiple errors: %v", errs)
    }
    return nil
}

// Challenge: Implement retry logic with exponential backoff
func retryWithBackoff(fn func() error, maxRetries int) error {
    // Your implementation
}
```

## Part 10: Advanced Scope & Lifetime

### Challenge 10.1: Package Scope & Visibility
```go
// Go uses capitalization for public/private (not keywords)
// Task: Understand package-level scope

package mypackage

var PackageVar = "I'm public"      // Exported (public)
var packageVar = "I'm private"     // Unexported (private)

type PublicStruct struct {
    PublicField  string  // Exported field
    privateField string  // Unexported field
}

func (p PublicStruct) PublicMethod() {}  // Exported method
func (p PublicStruct) privateMethod() {} // Unexported method

// Challenge: Design a package with proper encapsulation
// Create a "bank" package with Account type that protects balance
```

### Challenge 10.2: Variable Shadowing
```go
// Variable shadowing can be tricky
// Task: Identify and fix shadowing issues

func shadowingTrap() {
    x := 1
    
    if true {
        x := 2  // This shadows outer x
        fmt.Println(x) // Prints 2
    }
    
    fmt.Println(x) // Prints 1
    
    // Common mistake with err
    var err error
    
    if value, err := someFunction(); err != nil {
        // This err shadows the outer err!
        return err
    }
    
    // err is still nil here!
    
    // Challenge: Fix this code
    func findUser(id int) (*User, error) {
        var user *User
        var err error
        
        if user, err := db.GetUser(id); err == nil {
            // Bug: this user shadows outer user
        }
        
        return user, err // Returns nil, nil even on success!
    }
}
```

## Final Boss Challenge: Build a Concurrent Web Scraper

```go
// Use everything you've learned to build this
// Requirements:
// 1. Scrape multiple URLs concurrently
// 2. Use channels for communication
// 3. Implement proper error handling
// 4. Use interfaces for flexibility
// 5. Handle timeouts
// 6. Limit concurrent requests (worker pool)

type Scraper interface {
    Scrape(url string) (Result, error)
}

type Result struct {
    URL     string
    Title   string
    Links   []string
    Error   error
}

func ConcurrentScraper(urls []string, maxWorkers int) []Result {
    // Your implementation using:
    // - Goroutines for concurrent scraping
    // - Channels for job distribution
    // - WaitGroup or channel closing for synchronization
    // - Context for cancellation/timeout
    // - Proper error handling
    // - Rate limiting
}

// This challenge combines:
// - Concurrency (goroutines, channels)
// - Interfaces
// - Error handling
// - Structs and methods
// - Slices and maps
// - Function types
// - Package design
```

## Study Approach

1. **Solve each challenge in order** - They build on each other
2. **Write actual code** - Don't just read, implement everything
3. **Compare with your TS/JS knowledge** - Note the differences
4. **Run with race detector** - `go run -race main.go` for concurrent code
5. **Use go tools**:
   - `go fmt` - Format your code
   - `go vet` - Find subtle bugs
   - `go test` - Run tests

## Key Differences from TypeScript/Node.js

1. **No undefined/null** - Only zero values and nil (for pointers, maps, channels, interfaces, slices)
2. **No exceptions** - Errors are values
3. **No classes** - Structs with methods
4. **No inheritance** - Composition and interfaces
5. **No generics (until Go 1.18)** - Use interfaces
6. **Explicit everything** - No implicit conversions
7. **Built-in concurrency** - Goroutines instead of async/await
8. **Pass by value default** - Use pointers for reference

## Next Steps After Mastering These

1. Standard library deep dive (net/http, encoding/json, database/sql)
2. Popular frameworks (Gin, Echo, Fiber for web)
3. Testing patterns (table-driven tests, mocks)
4. Go modules and dependency management
5. Performance optimization and profiling
6. Production patterns (graceful shutdown, health checks, metrics)

Remember: Go is intentionally simple. Master these fundamentals, and you'll be ready for senior-level Go development!
