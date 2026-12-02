# BangScript Language Specification
# File: bangscript.bs
# Extension: .bs
# Version: 1.0.0

# ============================================================
# 1. COMMENTS
# ============================================================

// Single-line comment

/*
  Multi-line comment
  Can span multiple lines
*/

/// Doc comment - generates documentation


# ============================================================
# 2. VARIABLES & CONSTANTS
# ============================================================

// Mutable variable (type inferred)
let name = "BangScript"

// Mutable variable (explicit type)
let version :: String = "1.0.0"

// Immutable constant
const PI :: Float = 3.14159
const GREETING = "Hello"   // type inferred as String

// Multiple bindings (Lua style)
let a, b, c = 1, 2, 3

// Destructuring
let { x, y } = point
let [first, second, ..rest] = list
let [x, y, ..] = coords     // ignore remaining


# ============================================================
# 3. TYPES
# ============================================================

// ---- Primitive Types ----
// Integer   - 64-bit signed integer
// Float     - 64-bit IEEE 754
// String    - UTF-8 encoded
// Bool      - true | false
// nil       - absence of value

// ---- Collection Types ----
// List<T>   - ordered sequence
// Map<K, V> - key-value pairs
// Set<T>    - unique values

// ---- Function Types ----
// fn(T, U): V   - named function type
// ld(T): U      - lambda type (equivalent, convention)

// ---- Type Aliases ----
type Number = Integer | Float
type Maybe<T> = T | nil
type Result<T, E> = Ok(T) | Error(E)

// ---- Generic Structs ----
type Box<T> = {
  value :: T,
  map: fn(fn(T): U): Box<U>,
}

// ---- Recursive Types ----
type Tree<T> = {
  value :: T,
  left :: Tree<T> | nil,
  right :: Tree<T> | nil,
}


# ============================================================
# 4. RBT: RUNTIME BOUNDED TYPING
# ============================================================

// The core innovation of BangScript.
// RBT bridges static and dynamic typing with explicit,
// atomic runtime type assertions.

let mixed :: List<Unknown> = [1, "hello", 3.14]

// !T expr    - PROVE: runtime type check, fatal error if wrong
let n = !Integer mixed[0]      // n :: Integer, guaranteed
let s = !String mixed[1]       // s :: String, guaranteed
let bad = !Integer mixed[1]    // RBT Error: cannot prove String is Integer

// !~T expr   - MASK: runtime type check, returns nil if wrong
let maybe = !~Integer mixed[1]  // maybe :: Integer | nil (= nil)

// ?T expr    - QUERY: boolean check, no error
let isNum = ?Integer mixed[0]   // true
let isStr = ?Integer mixed[1]   // false

// Deep checking
let nested = [[1, 2], [3, 4]]
!List<Integer> nested[0]        // shallow: is it a list?
!!List<Integer> nested[0]       // deep: every element is Integer

// Compile-time elision: compiler skips ! when already proven
let x :: Integer = 5
let y = !Integer x              // Compiler: "Redundant proof, eliding"


# ============================================================
# 5. FUNCTIONS
# ============================================================

// ---- Named Functions (fn) ----
// Explicit return, block body, for complex logic

fn add(a :: Integer, b :: Integer) :: Integer {
  return a + b
}

// Default arguments
fn greet(name :: String, greeting :: String = "Hello") {
  output("{greeting}, {name}!")
}

// Named arguments at call site
greet("Ada", greeting: "Hi")

// Variadic functions
fn sum(..nums :: List<Integer>) :: Integer {
  fold(nums, 0, ld(a, b) -> a + b)
}

sum(1, 2, 3, 4)   // 10

// ---- Lambdas (ld) ----
// Implicit return, expression body, for concise operations
// TCO (Tail Call Optimization) guaranteed for recursive lambdas

ld double(x) -> x * 2

// Multi-line lambda (last expression is return value)
ld factorial(n) -> {
  if n <= 1 { 1 }
  else { n * factorial(n - 1) }
}

// Anonymous lambda
map(nums, ld(x) -> x * 2)

// Closure
let offset = 10
ld addOffset(x) -> x + offset


# ============================================================
# 6. CONTROL FLOW (Everything is an Expression)
# ============================================================

// ---- if (Expression) ----
let sign = if x > 0 {
  "positive"
} else if x < 0 {
  "negative"
} else {
  "zero"
}

// Without else - returns nil if false branch
let maybe = if x > 0 { x }   // :: Integer | nil

// ---- match (Pattern Matching) ----
match value {
  0 => "zero",
  n if n > 0 => "positive",
  _ => "negative",
}

// Destructuring match
match point {
  { x: 0, y: 0 } => "origin",
  { x: 0, .. } => "on y-axis",
  { x, y } => "at ({x}, {y})",
}

// List patterns
match list {
  [] => "empty",
  [single] => "one: {single}",
  [first, second, ..rest] => "many: {first}, {second}",
}

// ---- while ----
while condition {
  // body
}

// break with value
let found = while true {
  let item = next()
  if item > 10 {
    break item
  }
}

// ---- for ----
// Range (exclusive end)
for i in 0..10 {
  output(i)   // 0 to 9
}

// Range (inclusive end)
for i in 0..=10 {
  output(i)   // 0 to 10
}

// Iterate collection
for item in list {
  output(item)
}

// Iterate with index
for i, item in enumerate(list) {
  output("{i}: {item}")
}

// Iterate map
for key, value in map {
  output("{key}: {value}")
}

// break with value
let found = for item in list {
  if item > 10 {
    break item
  }
}


# ============================================================
# 7. DATA STRUCTURES (0-Indexed)
# ============================================================

// ---- Lists ----
let nums = [1, 2, 3, 4, 5]

nums[0]         // 1
nums[-1]        // 5 (negative indexing)
nums[1..3]      // [2, 3] (slice)
nums[1..]       // [2, 3, 4, 5]
nums[..3]       // [1, 2, 3]
nums[..]        // [1, 2, 3, 4, 5] (copy)

// Mutation
let mut items = [1, 2, 3]
items.push(4)
items.pop()     // 4
items[0] = 10

// ---- Maps ----
let user = {
  name: "Ada",
  age: 30,
}

user.name           // "Ada"
user["age"]         // 30
user["tags"] = ["dev"]   // add/update

// Check existence
"age" in user       // true

// ---- Sets ----
let tags = #{"rust", "lisp"}
tags.add("bangscript")
tags.has("rust")    // true
tags.delete("lisp")

// ---- Structs (Typed Maps) ----
type Point = {
  x :: Float,
  y :: Float,
}

let p = Point { x: 1.0, y: 2.0 }
let dist = sqrt(p.x * p.x + p.y * p.y)


# ============================================================
# 8. ERROR HANDLING
# ============================================================

// ---- Result<T, E> ----
fn divide(a :: Float, b :: Float) :: Result<Float, String> {
  if b == 0 {
    Error("Division by zero")
  } else {
    Ok(a / b)
  }
}

// Unwrap with RBT
let q = !Ok divide(10, 2)      // 5.0
let bad = !Ok divide(10, 0)    // Runtime error

// Safe unwrap
let maybe = !~Ok divide(10, 0)  // nil

// Propagation with ?
fn safeDivide(a, b, c) :: Result<Float, String> {
  let x = ?divide(a, b)    // if Error, return Error immediately
  let y = ?divide(x, c)
  Ok(y)
}

// Pattern match
match divide(10, 0) {
  Ok(v) => output(v),
  Error(msg) => output("Error: {msg}"),
}

// ---- try / catch ----
let result = try {
  riskyOperation()
} catch e :: NetworkError {
  output("Network failed: {e.message}")
  fallbackValue
} catch e {
  output("Unknown: {e}")
  nil
}


# ============================================================
# 9. CONCURRENCY
# ============================================================

// Spawn lightweight threads
spawn fn() {
  output("Background task")
}

// Channels
let ch = channel(String)

spawn fn() {
  ch.send("Hello from task")
}

let msg = ch.receive()   // "Hello from task"

// Select (non-blocking multi-channel)
select {
  ch1.receive() => |msg| {
    output("ch1: {msg}")
  },
  ch2.receive() => |msg| {
    output("ch2: {msg}")
  },
  timeout(1000) => {
    output("Timed out")
  },
}


# ============================================================
# 10. MACROS (Homoiconic, No Parens)
# ============================================================

// Macros operate on AST (represented as tables) at compile time

macro unless(cond, body) {
  quote {
    if !unquote(cond) {
      unquote(body)
    }
  }
}

// Usage
unless(x == 0) {
  output("x is not zero")
}

// Quasiquote with splicing
macro when(cond, ..body) {
  quasiquote {
    if unquote(cond) {
      unquote_splice(body)
    }
  }
}

when(x > 0) {
  output("positive")
  doSomething()
}

// Macros are hygienic by default


# ============================================================
# 11. MODULES
# ============================================================

// ---- Import ----
import { map, filter, fold } from "std/list"
import math from "std/math"
import { json_parse as parseJson } from "std/json"

// Import all (discouraged)
import * as fs from "std/fs"

// ---- Export ----
export fn add(a, b) { a + b }
export fn sub(a, b) { a - b }
export const PI :: Float = 3.14159

export type Point = {
  x :: Float,
  y :: Float,
}

// Re-export
export { sin, cos, tan } from "std/trig"

// Module path resolution:
// "std/..."      - Standard library
// "./..."        - Relative to current file
// "../..."       - Parent directory
// "package/..."  - Third-party package


# ============================================================
# 12. UNSAFE BLOCKS (C Interop)
# ============================================================

unsafe {
  let ptr = malloc(1024)
  memcpy(ptr, source, 1024)
  free(ptr)
}

// FFI
extern "C" fn printf(fmt :: *String, ..) :: Integer

unsafe {
  printf("Hello from C: %d\n", 42)
}


# ============================================================
# 13. STANDARD LIBRARY (Sketch)
# ============================================================

// std/core     - Basics: print, input, typeof, assert
// std/list     - map, filter, fold, zip, enumerate, range
// std/map      - keys, values, merge, has
// std/string   - split, join, trim, replace, format
// std/math     - sin, cos, sqrt, pow, random, PI, E
// std/fs       - readFile, writeFile, exists, mkdir
// std/json     - parse, stringify
// std/net      - http_get, http_post, WebSocket
// std/test     - describe, it, expect, assert_eq
// std/channel  - channel, select, timeout
// std/unsafe   - malloc, free, memcpy, sizeof


# ============================================================
# 14. COMPLETE EXAMPLES
# ============================================================

// ---- FizzBuzz ----
fn fizzbuzz(n :: Integer) {
  for i in 1..=n {
    let out = ""
    if i % 3 == 0 { out = out + "Fizz" }
    if i % 5 == 0 { out = out + "Buzz" }
    if out == "" { output(i) } else { output(out) }
  }
}

fizzbuzz(100)

// ---- Fibonacci (TCO) ----
ld fib(n, a = 0, b = 1) -> {
  if n == 0 { a }
  else if n == 1 { b }
  else { fib(n - 1, b, a + b) }
}

output(fib(1000))   // No stack overflow, TCO optimized

// ---- HTTP Server ----
import { serve } from "std/net"

let server = serve("localhost", 8080)

for request in server {
  match request.path {
    "/" => request.respond("Hello, BangScript!"),
    "/health" => request.respond('{"status": "ok"}'),
    _ => request.respond("Not found", status: 404),
  }
}

// ---- RBT Demo ----
let rbt :: List<Unknown> = [1, "Hello"]

let proved = !String rbt[1]
// proved = "Hello"

let cantProve = !Integer rbt[1]
/*
RBT Error:
- Cannot prove that "rbt[1]" is of type "Integer" in the case of "cantProve"
- Use "!~" for fallback (returns "nil")
*/

let numsOrStrings :: List<Unknown> = [1, "Hi", 23]
let cantProveInteger = !~Integer numsOrStrings[1]
// cantProveInteger = nil
/*
RBT Warning:
- Masked fatal error of case "cantProveInteger"
- Cause: "cantProveInteger" cannot prove that "numsOrStrings[1]" is of type "Integer"
*/


# ============================================================
# 15. LANGUAGE PHILOSOPHY
# ============================================================

// "Write like Lua, think like Lisp, scale like TypeScript,
//  perform like C."

// BangScript is a gradually typed, expression-oriented,
// homoiconic language that eliminates the false choice
// between "fast to write" and "safe to maintain."

// Every feature serves one goal:
// Reduce the distance between intention and working code.

// Key Principles:
// - Explicit is better than implicit (RBT)
// - Composition over inheritance (no OO)
// - Expressions over statements (everything returns)
// - Safety without ceremony (gradual typing)
// - Power without parens (homoiconic macros)
// - Zero-cost where possible (compile-time RBT elision)


# ============================================================
# 16. RESERVED WORDS
# ============================================================

// const, else, fn, for, if, import, in, ld, let, macro,
// match, nil, return, spawn, type, unsafe, while, break,
// catch, export, from, quote, try, unquote, yield


# ============================================================
# 17. DESIGN DECISIONS
# ============================================================

// Indexing:        0-based
// Semicolons:      Optional (newline terminates)
// Tail calls:      TCO guaranteed for ld
// Memory:          GC by default, unsafe for C interop
// OO:              None - structs + functions only
// Type annotation: :: (post-fix)
// String interp:   "{expr}"
// Comments:        //, /* */, ///


# ============================================================
# EOF
# ============================================================
