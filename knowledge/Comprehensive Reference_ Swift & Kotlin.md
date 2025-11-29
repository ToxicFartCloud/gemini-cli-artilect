# **Comprehensive Reference: Swift & Kotlin**

## **Part I: Swift Programming Language**

Swift is a general-purpose, multi-paradigm, compiled programming language developed by Apple. It is designed for safety, performance, and software design patterns.

### **1\. Core Syntax & Data Types**

* **Variables & Constants:**  
  * let defines a constant (immutable).  
  * var defines a variable (mutable).  
  * Type inference is standard: let pi \= 3.14159 (inferred as Double).  
* **Fundamental Types:**  
  * Int, Double, Float, Bool, String.  
  * **Tuples:** Group multiple values into a single compound value. let http404Error \= (404, "Not Found").  
* **Optionals:**  
  * A type that handles the absence of a value.  
  * Declaration: var surveyAnswer: String? (defaults to nil).  
  * **Forced Unwrapping:** surveyAnswer\! (Unsafe if nil).  
  * **Optional Binding:** if let actualAnswer \= surveyAnswer { ... } (Safe).  
  * **Nil-Coalescing:** let answer \= surveyAnswer ?? "Default" (Provides fallback).

### **2\. Memory Management: Automatic Reference Counting (ARC)**

Swift uses ARC to track and manage app memory. Unlike garbage collection, ARC reclaims memory *deterministically* when an instance is no longer needed.

* **Strong References:** The default. Keeps an object alive.  
* **Reference Cycles:** A situation where two objects hold strong references to each other, preventing deallocation.  
* **Breaking Cycles:**  
  * **weak:** Does not keep a strong hold. Must be an optional (var) because it can become nil when the referenced object is deallocated. Use when the other instance has a shorter lifetime.  
  * **unowned:** Does not keep a strong hold. Must *not* be an optional. Assumes the other instance has the same or longer lifetime (will never be nil when accessed). Accessing a deallocated unowned reference causes a crash.

### **3\. Concurrency (Swift 6+)**

Swift's modern concurrency model is built to prevent data races at compile time.

* **async / await:**  
  * Mark functions with async.  
  * Call them with await to suspend execution without blocking the thread.  
* **Tasks:**  
  * Task { ... }: Creates a new asynchronous context from synchronous code.  
  * Task.detached: Creates a task independent of the current context (use sparingly).  
* **Actors:**  
  * Reference types (like classes) that protect their mutable state.  
  * Only one task can access an actor's mutable state at a time.  
  * **MainActor:** A global actor representing the main thread. Use @MainActor to ensure UI updates happen safely.  
* **Sendable:**  
  * A protocol indicating a type is safe to share concurrently. Value types (struct, enum) are implicitly Sendable. Classes must be final and contain immutable storage to be Sendable.

## **Part II: Kotlin Programming Language**

Kotlin is a statically typed, cross-platform language designed to interoperate fully with Java. It runs on the JVM, Android, and can be compiled to native code.

### **1\. Core Syntax & Data Types**

* **Variables:**  
  * val: Read-only (immutable reference).  
  * var: Mutable.  
* **Null Safety:**  
  * Kotlin distinguishes between nullable and non-nullable types at the compiler level.  
  * String (never null) vs String? (can be null).  
  * **Safe Call:** b?.length (returns length or null).  
  * **Elvis Operator:** val l \= b?.length ?: \-1 (returns length or \-1 if null).  
  * **Not-null Assertion:** b\!\!.length (throws NullPointerException if null).

### **2\. Coroutines (Structured Concurrency)**

Kotlin's solution for asynchronous programming is *coroutines*, which are light-weight threads.

* **suspend Functions:**  
  * Functions that can pause execution without blocking the thread. Can only be called from a coroutine or another suspend function.  
* **Coroutine Scopes:**  
  * GlobalScope: (Avoid) Lives for the entire application life.  
  * lifecycleScope / viewModelScope (Android): Tied to the lifecycle of the component.  
* **Dispatchers:**  
  * Dispatchers.Main: UI operations.  
  * Dispatchers.IO: Network/Disk I/O.  
  * Dispatchers.Default: CPU-intensive work.  
* **Builders:**  
  * launch: Starts a new coroutine (fire-and-forget). Returns a Job.  
  * async: Starts a new coroutine and returns a Deferred (promise). Use await() to get the result.

### **3\. Flows & Channels**

* **Flow (Cold Stream):**  
  * Asynchronous stream of values. "Cold" means code inside a flow builder does not run until the flow is *collected*.  
  * Use cases: Live data updates, database observation.  
* **Channel (Hot Stream):**  
  * A conduit for transferring values between coroutines. "Hot" means it produces values regardless of subscribers.  
  * Behaves like a blocking queue (conceptually).  
* **StateFlow / SharedFlow:**  
  * StateFlow: A hot flow that holds a state (always has a value). Replaces LiveData in modern Android.  
  * SharedFlow: A hot flow for events (no initial value, can replay to new subscribers).

### **4\. Interoperability with Java**

* **Calling Java from Kotlin:**  
  * Getters/Setters are accessed as properties (obj.name instead of obj.getName()).  
  * void returns Unit.  
  * **Platform Types (T\!):** Types from Java with unknown nullability. Kotlin relies on the developer to handle them safely (or throws runtime assertions).  
* **Calling Kotlin from Java:**  
  * Top-level functions are compiled to static methods of a class (e.g., UtilsKt).  
  * @JvmStatic, @JvmOverloads, and @JvmField annotations help make Kotlin code friendlier to Java callers.