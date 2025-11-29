

# **The Ultimate C\# Coding Reference: A Comprehensive Analysis of Modern.NET Architecture, Performance, and Language Features**

## **Table of Contents**

1. **Introduction: The Modern.NET Paradigm**  
2. **Type System Architecture and Memory Semantics**  
   * Reference Types vs. Value Types: The Allocation Boundary  
   * The Evolution of Records: Class vs. Struct Semantics  
   * Primary Constructors: Scope, Capture, and Shadowing  
   * The required Modifier and Object Initialization  
3. **Advanced Memory Management and Zero-Allocation Patterns**  
   * The Span\<T\> and Memory\<T\> Revolution  
   * Ref Structs and Stack Safety  
   * Zero-Allocation String Parsing with ReadOnlySpan\<char\>  
   * String Optimization: string.Create vs. StringBuilder  
4. **Collections and Data Structures**  
   * Collection Expressions and the Spread Operator  
   * Immutable Collections: Performance profiles of ImmutableArray vs. List  
   * Compiler Optimization and Lowering Strategies  
5. **Asynchronous Programming and Concurrency**  
   * Task vs. ValueTask: Allocation Trade-offs  
   * Async State Machines and Execution Flow  
   * Synchronization Primitives: SemaphoreSlim vs. lock  
   * High-Performance Producer-Consumer: System.Threading.Channels  
   * Cancellation Token Propagation and Lifecycle  
6. **Modern API Architecture (ASP.NET Core)**  
   * Minimal APIs vs. Controllers: Performance and AOT  
   * Endpoint Filters and Validation Pipelines  
   * TypedResults and OpenAPI Integration  
7. **Functional and Domain Modeling Patterns**  
   * Pattern Matching: List, Switch, and Constant Patterns  
   * Discriminated Unions and the Result Pattern  
   * Smart Enums and Type Safety  
   * Delegate Modernization: Action and Func  
8. **Code Quality, Tooling, and Static Analysis**  
   * Nullable Reference Types and Flow Analysis  
   * Roslyn Analyzers and .editorconfig Standards  
   * Scope Quirks: using Declarations and Switch Statements

---

## **1\. Introduction: The Modern.NET Paradigm**

The trajectory of C\# and the.NET ecosystem has shifted dramatically over the last decade, moving from a strictly object-oriented, runtime-heavy framework to a high-performance, hybrid platform that accommodates both high-level abstractions and low-level memory control. This "Ultimate C\# Coding Reference" serves as a comprehensive analysis of this evolution, synthesized from extensive technical research into the platform's current state (C\# 12 and.NET 8).

Modern.NET development requires a bifurcated skillset. Developers must master the ergonomic features that reduce boilerplate—such as records, pattern matching, and minimal APIs—while simultaneously understanding the mechanical sympathy required for cloud-native performance, including stack allocation, span-based IO, and asynchronous state machines. The "allocate everything" philosophy of the early Common Language Runtime (CLR) has been replaced by a rigorous focus on reducing Garbage Collector (GC) pressure, optimizing hot paths, and embracing immutability.1

This report dissects these components, comparing legacy approaches with modern best practices. It rigorously examines the trade-offs between convenience and performance, providing a definitive guide for architects and senior engineers aiming to build robust, scalable, and efficient.NET applications.

---

## **2\. Type System Architecture and Memory Semantics**

The fundamental building blocks of C\# application design—types—have evolved to offer granular control over memory layout and equality semantics. The choice between class, struct, record class, and record struct is no longer merely a question of syntax but a critical architectural decision impacting heap allocation and CPU cache locality.

### **Reference Types vs. Value Types: The Allocation Boundary**

The distinction between heap-allocated reference types (class) and stack-allocated value types (struct) remains the primary lever for memory optimization. Classes provide a stable identity and support inheritance but incur the overhead of heap allocation and subsequent garbage collection. Structs, conversely, are allocated inline (on the stack or within other types), providing immediate deallocation when the stack frame unwinds.3

However, the performance advantage of structs is not absolute. Because structs are passed by value, every assignment or method invocation results in a defensive copy of the entire data structure. For large data sets, this copying cost can exceed the reference counting overhead of a class. Research indicates that structs should generally be limited to a size of 16 bytes (approximately three words) or used in scenarios where immutability allows them to be passed by reference (in parameters) effectively.2

**Table 1: Type Selection Decision Matrix**

| Type | Allocation | Copy Semantics | Inheritance | Recommended Use Case |
| :---- | :---- | :---- | :---- | :---- |
| **Class** | Heap | Reference copy (Pointer) | Yes | Domain entities, complex logic, large state. |
| **Struct** | Stack (mostly) | Value copy (Full content) | No | High-performance numerics, small data groups (\<16 bytes). |
| **Record Class** | Heap | Reference copy | Yes | Immutable DTOs, API responses, configuration. |
| **Record Struct** | Stack | Value copy | No | Lightweight immutable data points (e.g., coordinates). |

### **The Evolution of Records: Class vs. Struct Semantics**

C\# 9 introduced records to address the verbosity of implementing value-based equality in reference types. By default, a record (or record class) is a reference type that synthesizes IEquatable\<T\>, GetHashCode, and ToString implementations based on the object's properties. This makes them ideal for Data Transfer Objects (DTOs) where equality is defined by content rather than reference identity.4

With C\# 10, the concept was extended to record struct, enabling the same value-based semantics for stack-allocated types. A critical distinction lies in performance: while record struct avoids heap allocation, replacing a large class with a record struct can degrade performance due to the hidden costs of copying large structs during method calls. Developers must carefully measure the size of the data structure; if a record exceeds the 16-byte heuristic, a record class or a ref text-passed record struct is often more performant.1

### **Primary Constructors: Scope, Capture, and Shadowing**

Primary constructors, standardized across class and struct types in C\# 12, reduce initialization boilerplate but introduce unique scoping rules that differ from traditional constructors. Parameters defined in the primary constructor are in scope for the **entire class body**, not just an initialization block.6

#### **Capture Semantics and Storage**

The compiler treats primary constructor parameters as pseudo-fields. If a parameter is accessed anywhere in the class body (e.g., in a method or property arrow expression), the compiler silently captures it into a private backing field to ensure its lifetime matches the object instance. If the parameter is only used for initialization (e.g., passed to base()), no storage is allocated. This implicit capture can lead to accidental state retention if developers are not careful.8

#### **The Shadowing Trap**

A significant architectural risk arises in inheritance hierarchies. If a derived class declares a primary constructor parameter with the same name as a base class property, and then uses that parameter, it creates a separate storage location. This results in "split-brain" state where the base class operates on its property, while the derived class operates on its captured parameter, potentially leading to desynchronized state. Best practices dictate explicitly passing parameters to the base constructor and avoiding the redeclaration of storage in derived types.5

### **The required Modifier and Object Initialization**

The required modifier (C\# 11\) enforces mandatory initialization of properties via object initializers, resolving the long-standing tension between immutable design and object initializer syntax. Previously, enforcing mandatory fields required verbose constructors. Now, a property marked required must be set by the consumer during initialization, or the compiler will emit an error.10

This feature interacts intricately with constructors. If a class has a constructor decorated with \`\`, the compiler assumes that the constructor handles all required initialization, suppressing the mandatory check for the caller. This allows for flexible designs where some paths use constructors and others use object initializers, though derived classes cannot "un-require" a member defined in a base class.12

---

## **3\. Advanced Memory Management and Zero-Allocation Patterns**

High-performance.NET applications increasingly rely on zero-allocation patterns to reduce the frequency of Garbage Collection (GC) pauses. This is achieved primarily through the use of Span\<T\> and related memory-safe constructs.

### **The Span\<T\> and Memory\<T\> Revolution**

Span\<T\> is a ref struct that provides a type-safe, bounds-checked view over contiguous memory, regardless of whether that memory is managed (arrays), unmanaged (pointers), or on the stack (stackalloc). It enables "slicing"—creating a window into a subset of an array—without allocating a new object or copying data.14

**Constraint Checklist for Span\<T\>:**

* **Stack-Only:** As a ref struct, it cannot exist on the heap. It cannot be a field of a class or a non-ref struct.  
* **Synchronous Only:** It cannot be captured by asynchronous state machines (async/await) because the stack frame it references would be destroyed when the method yields.16

For scenarios where memory buffers must persist across async boundaries or be stored in heap-allocated objects, Memory\<T\> and ReadOnlyMemory\<T\> are the correct primitives. Memory\<T\> is a standard struct that can be stored on the heap and effectively "leases" the memory, which can then be converted to a Span\<T\> for synchronous processing.2

### **Ref Structs and Stack Safety**

The ref struct declaration is the mechanism that enforces the stack-only safety of Span\<T\>. It ensures that pointers to stack memory (which are inherently unsafe if they outlive the stack frame) never escape their valid scope. This safety guarantee allows C\# developers to perform pointer-arithmetic-like operations with the safety of managed code.14

### **Zero-Allocation String Parsing with ReadOnlySpan\<char\>**

Legacy C\# string manipulation relies heavily on Substring and Split, both of which allocate new string objects for every segment. This creates significant "garbage" in high-throughput parsing scenarios (e.g., HTTP headers, log processing).

Modern.NET provides MemoryExtensions that allow parsing directly on ReadOnlySpan\<char\>. Methods like Split now accept a Span\<Range\> buffer, populating it with the indices of the segments rather than creating new strings. Alternatively, the new Split enumerator (introduced in.NET 8\) allows strictly allocation-free iteration over string segments.18

**Pattern Comparison:**

* *Legacy:* string parts \= text.Split(','); (Allocates array and N strings).  
* *Modern:* foreach (Range range in text.AsSpan().Split(',')) (Allocates nothing, operates on original buffer).21

### **String Optimization: string.Create vs. StringBuilder**

While StringBuilder is the traditional tool for mutable string construction, it relies on an internal buffer that may resize, and the final .ToString() call implies a copy. For scenarios where the final length of the string is known or calculable, string.Create offers superior performance.

string.Create allocates the final string object on the heap immediately and provides a callback with a Span\<char\> to write the content directly into the string's memory before it is marked immutable. This bypasses the intermediate buffer entirely. Benchmarks suggest StringBuilder is only more efficient when concatenating unpredictable streams of data; for structured formatting, string.Create or the optimized interpolated string handlers (C\# 10\) are preferred.23

---

## **4\. Collections and Data Structures**

The usage of collections in C\# has been streamlined with new syntax and compiler optimizations that favor immutable and contiguous memory structures.

### **Collection Expressions and the Spread Operator**

C\# 12 unifies collection initialization with the \`\` syntax. This collection expression replaces specific initializers for arrays, lists, and spans. The "spread operator" (..) allows for the inline expansion of one collection into another, simplifying the merging of data sources.25

Example: int combined \= \[..array1,..array2\];

### **Compiler Optimization and Lowering Strategies**

The power of collection expressions lies in how the compiler "lowers" or translates them. The compiler analyzes the target type to emit the most efficient initialization code possible:

* **Span Targets:** If the target is a ReadOnlySpan\<T\>, the compiler may emit the data as a static blob in the assembly's data section, allowing for zero-copy initialization.27  
* **List Targets:** The compiler pre-calculates the total length of the spread elements (where possible) to initialize the List\<T\> with the correct capacity, preventing internal array resizing.28  
* **Immutable Arrays:** When targeting ImmutableArray\<T\>, the compiler utilizes ImmutableCollectionsMarshal to bypass the standard builder pattern, constructing the underlying array directly before freezing it.28

### **Immutable Collections: Performance profiles of ImmutableArray vs. List**

ImmutableArray\<T\> is a struct wrapper around a standard array. It offers O(1) read performance identical to a standard array but imposes O(N) cost for write operations, as the entire array must be copied. In contrast, ImmutableList\<T\> uses a balanced binary tree (AVL tree), offering O(log N) performance for both reads and updates.

**Performance Implication:** ImmutableArray should be the default for collections that are read frequently but modified rarely (read-heavy workloads). ImmutableList is preferable only when the collection must be modified frequently while retaining immutability semantics. Iterating over an ImmutableList is significantly slower than an ImmutableArray due to the tree traversal overhead.29

---

## **5\. Asynchronous Programming and Concurrency**

Asynchronous programming in.NET has matured from simple Task usage to fine-grained control over allocation and state machine behavior.

### **Task vs. ValueTask: Allocation Trade-offs**

Task\<T\> is a class, meaning every async call that completes asynchronously allocates a new object to track the operation. For "hot paths" where methods frequently complete synchronously (e.g., reading from a buffered stream or memory cache), this allocation pressure is significant.

ValueTask\<T\> is a discriminated union of T (synchronous result) and Task\<T\> (asynchronous node). It avoids allocation in the synchronous case. However, it comes with strict usage rules: **A ValueTask must be awaited exactly once.** Because the underlying IValueTaskSource may be pooled and reused, awaiting it multiple times or accessing .Result concurrently can lead to race conditions or data corruption.31

### **Async State Machines and Execution Flow**

When a method is marked async, the compiler transforms it into a state machine structure. This structure captures local variables to persist state across await points. Understanding this transformation is crucial for optimization; keeping async methods small and avoiding unnecessary local variable capture reduces the size of the state machine structure, thereby reducing memory overhead per concurrent request.34

### **Synchronization Primitives: SemaphoreSlim vs. lock**

The lock keyword is thread-affine; it requires the same thread that acquired the lock to release it. This makes it incompatible with async / await, as the continuation after an await may run on a different thread.

For asynchronous code, SemaphoreSlim (initialized with a count of 1\) is the standard locking primitive. It supports WaitAsync(), allowing the thread to yield while waiting for the lock, preventing thread pool starvation. It is essential to use a try...finally block to ensure Release() is called, mirroring the safety of the lock statement.36

### **High-Performance Producer-Consumer: System.Threading.Channels**

For producer-consumer scenarios, System.Threading.Channels has superseded BlockingCollection. BlockingCollection relies on blocking synchronization, which ties up threads. Channels are built for asynchrony, allowing readers to await data availability. Benchmarks demonstrate that Channels handle high-throughput scenarios with lower latency and significantly less GC pressure than legacy collection types.38

### **Cancellation Token Propagation and Lifecycle**

Cancellation is not automatic; it requires cooperative propagation. CancellationToken should be passed to every async method that supports it. A common anti-pattern is breaking the chain by not passing the token to downstream calls.

* **Best Practice:** Always provide a default parameter CancellationToken ct \= default for library methods.  
* **Lifecycle:** Use CancellationTokenSource.CreateLinkedTokenSource to merge external cancellation (e.g., HTTP request aborted) with internal timeouts.  
* **Exceptions:** Do not catch OperationCanceledException unless you are specifically implementing fallback logic; the framework relies on this exception to handle task cancellation states correctly.40

---

## **6\. Modern API Architecture (ASP.NET Core)**

The release of.NET 6+ transformed ASP.NET Core, moving away from convention-heavy MVC Controllers toward explicit, modular Minimal APIs.

### **Minimal APIs vs. Controllers: Performance and AOT**

Minimal APIs are not merely a syntactic preference; they represent a shift toward compile-time binding. Controllers rely heavily on runtime reflection to map routes and bind parameters, which inhibits tree-shaking and increases startup time. Minimal APIs define routes explicitly, making them highly compatible with Native AOT (Ahead-of-Time) compilation. This results in smaller binaries, faster startup, and reduced memory footprint.42

### **Endpoint Filters and Validation Pipelines**

Validation in Minimal APIs differs from the ModelState filters of MVC. Minimal APIs utilize EndpointFilter, a middleware-like construct that wraps specific endpoints. This allows for the interception of arguments before the handler is invoked.

**Validation Strategy:**

1. Define a generic ValidationFilter\<T\> that accepts an IValidator\<T\> (e.g., from FluentValidation).  
2. Inspect the arguments in the EndpointFilterInvocationContext.  
3. If validation fails, return TypedResults.ValidationProblem immediately.  
   This pattern decouples validation logic from the business logic of the handler, adhering to the Single Responsibility Principle.44

### **TypedResults and OpenAPI Integration**

Returning IResult is flexible but opaque. Modern.NET encourages returning TypedResults (e.g., Results.Ok\<T\>). These types preserve the schema information of the response, allowing the framework to generate accurate OpenAPI (Swagger) specifications automatically without requiring verbose \`\` attributes. This ensures that the documentation stays in sync with the code.46

---

## **7\. Functional and Domain Modeling Patterns**

C\# has increasingly adopted functional programming concepts to improve code safety and expressiveness.

### **Pattern Matching: List, Switch, and Constant Patterns**

Pattern matching has evolved into a robust control flow mechanism.

* **Switch Expressions:** Enforce exhaustiveness. Unlike switch statements, expressions must return a value, and the compiler (or runtime) ensures all cases are handled.  
* **List Patterns:** Introduced in C\# 11, these allow matching against the structure of sequences (e.g., if (data is \[1, 2,.. var rest\])). This is particularly powerful for parsing text protocols or analyzing data streams.48

### **Discriminated Unions and the Result Pattern**

While C\# lacks native Discriminated Unions (DUs), the pattern is simulated using libraries like OneOf or custom abstract records. This approach eliminates "control flow by exception." Instead of throwing an exception for a "Not Found" state, a method returns OneOf\<Success, NotFound, Error\>. The consumer is forced to handle all three states via a Match method, resulting in strictly checked error handling.50

### **Smart Enums and Type Safety**

Standard enums are primitive integers and suffer from a lack of behavior. The "Smart Enum" pattern replaces enum with a class containing static readonly instances of itself. This allows behavior (methods, properties) to be attached to each enumeration state, adhering to object-oriented principles and avoiding the fragile "switch on enum" anti-pattern distributed across the codebase.52

### **Delegate Modernization: Action and Func**

Legacy C\# code often defines custom delegates (e.g., delegate void MyHandler()). Modern best practices overwhelmingly favor Action (void return) and Func (value return). These generic delegates ensure compatibility with LINQ and standard libraries. Custom delegates should be reserved strictly for scenarios requiring ref/out parameters or where parameter naming provides critical domain context that generic types cannot convey.54

---

## **8\. Code Quality, Tooling, and Static Analysis**

Maintaining code quality in a rapidly evolving ecosystem requires automated enforcement.

### **Nullable Reference Types and Flow Analysis**

Enabled by default in modern templates, Nullable Reference Types (NRTs) shift null safety from runtime to compile-time. The compiler performs flow analysis to track the null state of variables.

* **Strict Mode:** Developers should treat nullable warnings as errors (\<WarningsAsErrors\>Nullable\</WarningsAsErrors\>) to enforce strict compliance.  
* **Bang Operator (\!):** The null-forgiving operator should be a last resort. Its frequent use indicates a failure to properly model the data flow or a missing null check.56

### **Roslyn Analyzers and .editorconfig Standards**

Code style is enforced via Roslyn Analyzers, configured by an .editorconfig file. This file acts as the source of truth for the codebase, overriding individual IDE settings.  
Configuration Levels:

* **Style Rules (IDExxxx):** Enforce language preferences (e.g., var usage).  
* Quality Rules (CAxxxx): Detect performance and reliability issues (e.g., "Do not call Task.Wait()").  
  Adopting the "Recommended" or "All" analysis mode in.NET 8 ensures that the codebase adheres to the latest performance guidelines automatically.58

### **Scope Quirks: using Declarations and Switch Statements**

C\# 8 introduced using var, which disposes resources at the end of the enclosing scope. A common pitfall occurs in switch statements: if a case block does not use braces {}, the scope of a variable declared therein leaks to the entire switch statement, potentially causing "variable already defined" errors or extending the lifetime of a using var declaration unintentionally. Modern best practice dictates using switch expressions or explicit braces in legacy switch statements to contain scope.60

---

**Summary of Recommendations**

* **Memory:** Default to Class for domain models, Struct for small (\<16b) data. Use Span\<T\> for all synchronous buffer processing.  
* **Async:** Use ValueTask for hot paths. Use Channels for producer-consumer.  
* **Design:** Prefer Minimal APIs with TypedResults. Use Records for DTOs. Enforce strict nullability.  
* **Syntax:** Adopt Collection Expressions (\`\`) and Primary Constructors, but beware of capture semantics.

This reference consolidates the current best practices for C\# development, emphasizing that the modern language is a tool for building high-performance, safe, and maintainable systems when its features are applied with architectural intent.

#### **Works cited**

1. Structs (Records) and Classes : r/csharp \- Reddit, accessed November 28, 2025, [https://www.reddit.com/r/csharp/comments/vbf1hu/structs\_records\_and\_classes/](https://www.reddit.com/r/csharp/comments/vbf1hu/structs_records_and_classes/)  
2. Avoid memory allocations and data copies \- C\# | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/performance/](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/performance/)  
3. C\# Class Vs Struct Vs Record Vs Record Struct | by Judy Celia \- Medium, accessed November 28, 2025, [https://medium.com/@judycelia1/c-class-vs-struct-vs-record-3356b2356acb](https://medium.com/@judycelia1/c-class-vs-struct-vs-record-3356b2356acb)  
4. c\# \- When to use record vs class vs struct \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/64816714/when-to-use-record-vs-class-vs-struct](https://stackoverflow.com/questions/64816714/when-to-use-record-vs-class-vs-struct)  
5. What's new in C\# 12 | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-12](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-12)  
6. C\# 12 Primary Constructors \- by Chuck Beasley \- Medium, accessed November 28, 2025, [https://medium.com/@chuck.beasley/c-12-primary-constructors-394ce19f7e8c](https://medium.com/@chuck.beasley/c-12-primary-constructors-394ce19f7e8c)  
7. C\# 12.0: primary constructors | endjin \- Azure Data Analytics Consultancy UK, accessed November 28, 2025, [https://endjin.com/blog/2024/10/csharp-12-primary-constructors](https://endjin.com/blog/2024/10/csharp-12-primary-constructors)  
8. Primary constructors \- C\# feature specifications \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-12.0/primary-constructors](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-12.0/primary-constructors)  
9. Where C\# Primary Constructors Make Sense \- NimblePros Blog, accessed November 28, 2025, [https://blog.nimblepros.com/blogs/where-csharp-primary-constructors-make-sense/](https://blog.nimblepros.com/blogs/where-csharp-primary-constructors-make-sense/)  
10. required modifier \- C\# reference \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required)  
11. \`required\` vs primary constructor \- C\# \- Answer Overflow, accessed November 28, 2025, [https://www.answeroverflow.com/m/1382636321079693373](https://www.answeroverflow.com/m/1382636321079693373)  
12. C\# 11.0 required feature \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/74582745/c-sharp-11-0-required-feature](https://stackoverflow.com/questions/74582745/c-sharp-11-0-required-feature)  
13. Required members \- C\# feature specifications \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-11.0/required-members](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-11.0/required-members)  
14. Improve C\# code performance with Span  
15. C\# \- All About Span: Exploring a New .NET Mainstay | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/archive/msdn-magazine/2018/january/csharp-all-about-span-exploring-a-new-net-mainstay](https://learn.microsoft.com/en-us/archive/msdn-magazine/2018/january/csharp-all-about-span-exploring-a-new-net-mainstay)  
16. What is the difference between Span  
17. Memory  
18. Efficient String Split with ReadOnlySpan in .NET 9 | CodeNx \- Medium, accessed November 28, 2025, [https://medium.com/codenx/net-9-readonlyspan-char-split-947d6e1211e6](https://medium.com/codenx/net-9-readonlyspan-char-split-947d6e1211e6)  
19. MemoryExtensions.SplitAny Method (System) \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.splitany?view=net-10.0](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.splitany?view=net-10.0)  
20. MemoryExtensions.Split Method (System) \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.split?view=net-10.0](https://learn.microsoft.com/en-us/dotnet/api/system.memoryextensions.split?view=net-10.0)  
21. c\# \- string.Split for Span? \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/77343199/string-split-for-span](https://stackoverflow.com/questions/77343199/string-split-for-span)  
22. MemoryExtensions.Split with white space seprator and StringSplitOptions.TrimEntries trims the seprator of last range if destination isn't enough long · Issue \#96579 · dotnet/runtime \- GitHub, accessed November 28, 2025, [https://github.com/dotnet/runtime/issues/96579](https://github.com/dotnet/runtime/issues/96579)  
23. "Use always a StringBuilder" \- Internet myths \- Steven Giesel, accessed November 28, 2025, [https://steven-giesel.com/blogPost/480539f1-98ab-45bc-ba24-9ccec65b459a](https://steven-giesel.com/blogPost/480539f1-98ab-45bc-ba24-9ccec65b459a)  
24. Maybe don't use StringBuilder \- Jennifer++, accessed November 28, 2025, [https://jenniferplusplus.com/stringbuilder/](https://jenniferplusplus.com/stringbuilder/)  
25. C\# 12.0: collection expressions | endjin \- Azure Data Analytics Consultancy UK, accessed November 28, 2025, [https://endjin.com/blog/2025/01/csharp-12-collection-expressions](https://endjin.com/blog/2025/01/csharp-12-collection-expressions)  
26. Collection expressions \- C\# feature specifications \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-12.0/collection-expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-12.0/collection-expressions)  
27. Collection expressions (Collection literals) \- C\# reference \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions)  
28. Implement optimizations for constructing collections from collection literals · Issue \#68785 · dotnet/roslyn \- GitHub, accessed November 28, 2025, [https://github.com/dotnet/roslyn/issues/68785](https://github.com/dotnet/roslyn/issues/68785)  
29. Performance (ReadOnly)List vs Immutable collection types \- Steven Giesel, accessed November 28, 2025, [https://steven-giesel.com/blogPost/3bd2cb74-58a4-42cd-90e3-6c3a8befe854](https://steven-giesel.com/blogPost/3bd2cb74-58a4-42cd-90e3-6c3a8befe854)  
30. General performance comparison between ImmutableList and List? \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/37376727/general-performance-comparison-between-immutablelist-and-list](https://stackoverflow.com/questions/37376727/general-performance-comparison-between-immutablelist-and-list)  
31. Understanding the Whys, Whats, and Whens of ValueTask \- .NET Blog, accessed November 28, 2025, [https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)  
32. A Beginner's Guide to ValueTask and Task in C\# | by Sauradipta \- Medium, accessed November 28, 2025, [https://medium.com/c-snaps-sharp-bites-for-better-code/a-beginners-guide-to-valuetask-and-task-in-c-b92126ad9c1d](https://medium.com/c-snaps-sharp-bites-for-better-code/a-beginners-guide-to-valuetask-and-task-in-c-b92126ad9c1d)  
33. ValueTask  
34. Demystifying async/await in C\# .NET 8: Optimizing Performance and Responsiveness | by Robert Dennyson | Medium, accessed November 28, 2025, [https://medium.com/@robertdennyson/demystifying-async-await-in-c-net-8-optimizing-performance-and-responsiveness-b04f5e32d0d2](https://medium.com/@robertdennyson/demystifying-async-await-in-c-net-8-optimizing-performance-and-responsiveness-b04f5e32d0d2)  
35. Asynchronous programming scenarios \- C\# \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios)  
36. Understanding lock and SemaphoreSlim in Asynchronous Code | by Raphael Anyanwu, accessed November 28, 2025, [https://medium.com/@anyanwuraphaelc/understanding-lock-and-semaphoreslim-in-asynchronous-code-bd1524834a8c](https://medium.com/@anyanwuraphaelc/understanding-lock-and-semaphoreslim-in-asynchronous-code-bd1524834a8c)  
37. C\# locks and async Tasks. \- jenx.si, accessed November 28, 2025, [https://www.jenx.si/2019/08/23/c-locks-and-async-tasks/](https://www.jenx.si/2019/08/23/c-locks-and-async-tasks/)  
38. Use System.IO.Pipelines and System.Threading.Channels APIs to Boost Performance | by Joni 【ジョニー】 | ITNEXT, accessed November 28, 2025, [https://itnext.io/use-system-io-pipelines-and-system-threading-channels-apis-to-boost-performance-832d7ab7c719](https://itnext.io/use-system-io-pipelines-and-system-threading-channels-apis-to-boost-performance-832d7ab7c719)  
39. Performance Showdown of Producer/Consumer (Job Queues) Implementations in C\# .NET, accessed November 28, 2025, [https://michaelscodingspot.com/performance-of-producer-consumer/](https://michaelscodingspot.com/performance-of-producer-consumer/)  
40. CancellationToken: The Complete Technical Guide for .NET Developers \- DEV Community, accessed November 28, 2025, [https://dev.to/iron-software/-cancellationtoken-the-complete-technical-guide-for-net-developers-1h7p](https://dev.to/iron-software/-cancellationtoken-the-complete-technical-guide-for-net-developers-1h7p)  
41. Recommended patterns for CancellationToken \- Developer Support, accessed November 28, 2025, [https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)  
42. APIs overview | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/aspnet/core/fundamentals/apis?view=aspnetcore-10.0](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/apis?view=aspnetcore-10.0)  
43. What is your opinion on Minimal API vs. Controller-Based API in .NET 9 (2025)? \- Reddit, accessed November 28, 2025, [https://www.reddit.com/r/dotnet/comments/1j7gsul/what\_is\_your\_opinion\_on\_minimal\_api\_vs/](https://www.reddit.com/r/dotnet/comments/1j7gsul/what_is_your_opinion_on_minimal_api_vs/)  
44. Building Endpoint Validation Filters in ASP.NET Core Minimal APIs \- Ivan\`s Blog, accessed November 28, 2025, [https://ivangechev.com/blog/dotnet/minimal-api-filters](https://ivangechev.com/blog/dotnet/minimal-api-filters)  
45. Filters in Minimal API apps \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/min-api-filters?view=aspnetcore-10.0](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/min-api-filters?view=aspnetcore-10.0)  
46. Better OpenAPI in Minimal API with TypedResults \- Variant, accessed November 28, 2025, [https://blog.variant.no/better-openapi-in-minimal-api-with-typedresults-f1bf90f029af](https://blog.variant.no/better-openapi-in-minimal-api-with-typedresults-f1bf90f029af)  
47. Create responses in Minimal API applications | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses?view=aspnetcore-10.0](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/responses?view=aspnetcore-10.0)  
48. Pattern matching using the is and switch expressions. \- C\# reference \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns)  
49. Unlocking the Power of Pattern Matching in C\#: Pro Tips and Real-World Scenarios, accessed November 28, 2025, [https://medium.com/@kirteshsuthar2605/unlocking-the-power-of-pattern-matching-in-c-pro-tips-and-real-world-scenarios-e00678c2e5cd](https://medium.com/@kirteshsuthar2605/unlocking-the-power-of-pattern-matching-in-c-pro-tips-and-real-world-scenarios-e00678c2e5cd)  
50. Discriminated Unions in C\# with OneOf – Azure Functions \- DEV Community, accessed November 28, 2025, [https://dev.to/martinpersson/discriminated-unions-in-c-with-oneof-azure-functions-4na8](https://dev.to/martinpersson/discriminated-unions-in-c-with-oneof-azure-functions-4na8)  
51. Discriminated Unions in C\# 14: Modeling Data the Smarter Way | by Yaathavarajan Krishnarajah | Medium, accessed November 28, 2025, [https://medium.com/@yathavarajan/discriminated-unions-in-c-14-modeling-data-the-smarter-way-6390e3d411c6](https://medium.com/@yathavarajan/discriminated-unions-in-c-14-modeling-data-the-smarter-way-6390e3d411c6)  
52. Using Enumeration classes instead of enum types \- .NET \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/enumeration-classes-over-enum-types](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/enumeration-classes-over-enum-types)  
53. Strongly Typed Enum Pattern in C\# · Ben's Blog, accessed November 28, 2025, [https://benscabbia.co.uk/programming/strongly-typed-enum-pattern-in-csharp](https://benscabbia.co.uk/programming/strongly-typed-enum-pattern-in-csharp)  
54. Advanced C\# Delegates: Refactoring \- SoftwareHut, accessed November 28, 2025, [https://softwarehut.com/blog/tech/c-sharp-refactoring](https://softwarehut.com/blog/tech/c-sharp-refactoring)  
55. c\# Clean Code: Best Practices for Using Action and Func \- DEV Community, accessed November 28, 2025, [https://dev.to/moh\_moh701/c-clean-code-best-practices-for-using-action-and-func-2p93](https://dev.to/moh_moh701/c-clean-code-best-practices-for-using-action-and-func-2p93)  
56. Embracing nullable reference types \- .NET Blog, accessed November 28, 2025, [https://devblogs.microsoft.com/dotnet/embracing-nullable-reference-types/](https://devblogs.microsoft.com/dotnet/embracing-nullable-reference-types/)  
57. Nullable reference types \- C\# \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references)  
58. Code analysis in .NET | Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview)  
59. NET code style rule options \- Microsoft Learn, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/code-style-rule-options](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/code-style-rule-options)  
60. Understanding the Risks of 'Using Declaration' in C\# 8.0 \- Aleksei Zagoskin, accessed November 28, 2025, [https://zagosk.in/dangerous-using-declaration-csharp-8](https://zagosk.in/dangerous-using-declaration-csharp-8)  
61. C\# Switch/case share the same scope? \[duplicate\] \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/11409709/c-sharp-switch-case-share-the-same-scope](https://stackoverflow.com/questions/11409709/c-sharp-switch-case-share-the-same-scope)  
62. using statement \- ensure the correct use of disposable objects \- C\# reference, accessed November 28, 2025, [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)