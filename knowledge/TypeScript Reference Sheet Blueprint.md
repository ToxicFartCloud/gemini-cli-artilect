

# **The Ultimate TypeScript Coding Reference Sheet: A Strict Architecture Guide**

## **Executive Summary: The Architect’s Manifesto**

In the landscape of modern software engineering, TypeScript has evolved from a mere superset of JavaScript into a comprehensive structural enforcement mechanism. For the Principal Architect, the type system is not a suggestion engine or a linter—it is the bedrock of system integrity. The philosophy that governs this reference sheet is absolute: **Type Safety is Non-Negotiable.**

We reject the permissive patterns that characterize "loose" TypeScript implementations. The usage of any is not a workaround; it is a structural failure. The reliance on ts-ignore is an admission of architectural defeat. We treat the compiler not as an adversary to be placated, but as a rigorous partner in verifying system correctness.

This document serves as the definitive "Single Source of Truth" for senior engineers transitioning to a strict, architectural TypeScript paradigm. It synthesizes deep research into the type system, advanced composition patterns, and runtime validation strategies, creating a cohesive guide for building resilient, self-documenting applications. Our objective is to bridge the gap between static analysis and runtime reality, ensuring that the guarantees made at compile time hold firm in production.

---

## **Domain 1: The Core Type System & Structural Architecture**

The fundamental distinction between TypeScript and languages like Java or C\# lies in its adherence to a **structural type system**. Understanding this distinction is the first step toward architectural mastery.

### **1.1 Structural Typing vs. Nominal Typing**

In a nominal type system, identity is tied to declarations—the name of the class defines the type. In TypeScript’s structural system, identity is defined by the shape of the data. If object A possesses all the properties of object B with compatible types, then A is assignable to B, regardless of their declared names.1

#### **The Architectural Implication**

This structural nature facilitates loose coupling and easier testing, as mocks do not need to inherit from specific classes but merely satisfy an interface. However, it introduces a specific class of risk: the accidental conflation of distinct domain concepts that happen to share the same data structure.

Consider a financial application where UserId and TransactionId are both modeled as strings. In a purely structural system, passing a UserId to a function expecting a TransactionId is valid if both are just string. This is a catastrophic failure of domain modeling.

#### **The Strict Solution: Branded Types**

To enforce nominal-like safety within a structural system, strict architecture employs **Branded Types** (often called Opaque Types). This pattern involves intersecting a primitive type with a phantom property that acts as a unique tag. This tag exists solely in the type system and does not affect runtime behavior or memory usage.5

**Table 1: Structural vs. Branded Comparison**

| Feature | Primitive String (string) | Branded String (UserId) |
| :---- | :---- | :---- |
| **Runtime Representation** | String Literal | String Literal |
| **Compile-Time Compatibility** | Assignable to any string | Only assignable to matching Brand |
| **Safety Level** | Low (Ambiguous) | High (Explicit) |
| **Performance Cost** | Zero | Zero (Erased at runtime) |

**Implementation: The Branding Pattern**

We define a utility type Brand that attaches a unique symbol or literal tag to a base type. We then implement "Gatekeeper" functions—factories that validate the raw input before casting it to the branded type.

TypeScript

// 1\. Core Branding Utility  
// We use a unique symbol key to prevent accidental collision, though a string key  
// like '\_\_brand' is often sufficient and easier to read in tooltips.  
declare const brand: unique symbol;

export type Brand\<K, T\> \= K & { readonly \[brand\]: T };

// 2\. Domain Definitions  
// These types share the same runtime representation (string) but are incompatible at compile time.  
export type EmailAddress \= Brand\<string, "EmailAddress"\>;  
export type UserId \= Brand\<string, "UserId"\>;

// 3\. The Runtime Gatekeeper (Validation Layer)  
// We typically pair this with Zod for robust validation.  
import { z } from "zod";

const EmailSchema \= z.string().email();

export const createEmailAddress \= (input: string): EmailAddress \=\> {  
  const result \= EmailSchema.safeParse(input);  
  if (\!result.success) {  
    throw new Error(\`Invalid Email Format: ${result.error.message}\`);  
  }  
  // The 'as' assertion is the ONLY place in the system where we override the compiler,  
  // and we do it only after strict runtime validation.  
  return input as EmailAddress;  
};

// 4\. Usage in Domain Logic  
function sendWelcomeEmail(id: UserId, email: EmailAddress) {  
  console.log(\`Sending email to ${email} for user ${id}\`);  
}

const rawInput \= "user@example.com";  
const rawId \= "user\_123";

// ❌ Compile Error: Argument of type 'string' is not assignable to parameter of type 'EmailAddress'.  
// sendWelcomeEmail(rawId, rawInput);

// ✅ Correct Usage: Must go through the gatekeeper.  
const validEmail \= createEmailAddress(rawInput);  
const validId \= rawId as UserId; // Assuming a similar factory exists for UserId

sendWelcomeEmail(validId, validEmail);

This pattern ensures that "dirty" data cannot enter the "clean" core of your application logic without passing through a validation gate. It transforms implicit assumptions (e.g., "this string is an email") into explicit architectural guarantees.7

### **1.2 The Hierarchy: unknown vs any vs never**

A strict type system requires precise control over what values are allowed. The hierarchy of TypeScript provides three critical tools for this: any, unknown, and never.

#### **The Forbidden Type: any**

any is a viral agent that disables the type checker. It effectively reverts TypeScript to JavaScript behavior for that variable and anything it touches. In a strict architecture, **any is strictly prohibited**. It undermines the entire purpose of using TypeScript.2

* **Strict Mode Violation:** implicitAny must be enabled to catch unannotated variables.  
* **Linter Rule:** @typescript-eslint/no-explicit-any should be set to error.

#### **The Safe Top Type: unknown**

unknown is the type-safe counterpart to any. It represents a value that could be anything, but unlike any, the compiler refuses to let you perform operations on it until you have narrowed it to a specific type. It is the correct type for API responses, user inputs, and generic wrappers.10

**Architectural Rule:** All external data enters the system as unknown. It is then validated (via type guards or Zod) to become a known domain type.

#### **The Bottom Type: never**

never represents the empty set—values that can logically never exist. It is used to indicate unreachable code paths, functions that throw exceptions or infinitely loop, and, most importantly, for **Exhaustiveness Checking**.2

**Pattern: Exhaustiveness Checking with never**

When handling discriminated unions (like Redux actions or state machines), we use never to ensure that every possible case has been handled. If a developer adds a new case to the union but forgets to handle it in the switch statement, the never check will cause a compile-time error.

TypeScript

type TicketStatus \= "open" | "in-progress" | "closed";

function getStatusColor(status: TicketStatus): string {  
  switch (status) {  
    case "open":  
      return "red";  
    case "in-progress":  
      return "yellow";  
    case "closed":  
      return "green";  
    default:  
      // If 'archived' is added to TicketStatus later, this line will fail to compile  
      // because 'archived' is not assignable to 'never'.  
      const \_exhaustiveCheck: never \= status;  
      return \_exhaustiveCheck;  
  }  
}

### **1.3 Type Narrowing and Predicates**

Since we default to unknown for external data, we need robust mechanisms to "narrow" these types into usable forms. While JavaScript provides typeof and instanceof, strict TypeScript relies on **User-Defined Type Predicates** to encapsulate validation logic.13

#### **The is Keyword**

A function return type of arg is Type acts as a signal to the compiler: "If this function returns true, narrow the type of arg to Type in the calling scope."

**Strict Pattern: Predicate Functions with Zod**

Instead of writing manual checks (e.g., typeof obj.email \=== 'string'), which are brittle and error-prone, we combine type predicates with Zod schemas for "Production-Grade" narrowing.

TypeScript

import { z } from "zod";

// Define Schema  
const UserSchema \= z.object({  
  id: z.string().uuid(),  
  username: z.string(),  
  isActive: z.boolean(),  
});

type User \= z.infer\<typeof UserSchema\>;

// Type Predicate  
export function isUser(input: unknown): input is User {  
  return UserSchema.safeParse(input).success;  
}

// Usage in Data Processing  
const rawData: unknown \= \[  
  { id: "uuid-1", username: "alice", isActive: true },  
  { id: "invalid", username: null },  
  "some random string"  
\];

// The filter function uses the predicate to narrow the array type  
// Result: validUsers is typed as User, not unknown  
const validUsers: User \= rawData.filter(isUser);

validUsers.forEach(user \=\> {  
  // Safe access to properties  
  console.log(user.username.toUpperCase());  
});

This pattern creates a secure boundary. Inside the if (isUser(data)) block, the compiler treats the data as trusted User objects. Outside, it remains unknown.

---

## **Domain 2: Advanced Types & Generics**

The power of TypeScript lies in its ability to compose complex types from simple ones, ensuring that the "Single Source of Truth" propagates through the system. We avoid defining duplicate interfaces; instead, we *derive* types using advanced mechanics.

### **2.1 Mapped Types**

Mapped types allow us to iterate over keys of an existing type to create a new one. This is the mechanism behind standard utilities like Partial and Readonly. In strict architecture, we often use mapped types to enforce immutability or to strip away readonly modifiers for internal mutation.16

**Advanced Pattern: Recursive Readonly**

Standard Readonly\<T\> is shallow. For strict state management (e.g., Redux, React Context), we require deep immutability to prevent accidental side effects.

TypeScript

type DeepReadonly\<T\> \= {  
  readonly: T\[P\] extends object? DeepReadonly\<T\[P\]\> : T\[P\];  
};

interface AppConfig {  
  api: {  
    endpoint: string;  
    retries: number;  
  };  
  features: string;  
}

const config: DeepReadonly\<AppConfig\> \= {  
  api: { endpoint: "https://api.example.com", retries: 3 },  
  features: \["dark-mode"\]  
};

// ❌ Compile Error: Cannot assign to 'endpoint' because it is a read-only property.  
// config.api.endpoint \= "malicious-url";

// ❌ Compile Error: Index signature in type 'readonly string' only permits reading.  
// config.features \= "light-mode";

### **2.2 Template Literal Types**

Template literal types bring string manipulation logic into the type system. They allow us to define highly specific string patterns, such as CSS classes, event names, or routing paths, significantly reducing the surface area for string-related bugs.18

**Strict Pattern: Typed Event System**

TypeScript

type Entity \= "User" | "Order" | "Product";  
type Action \= "Create" | "Update" | "Delete";

// Generates union: "User:Create" | "User:Update" | "Order:Create"...  
type EventType \= \`${Entity}:${Action}\`;

interface EventPayloads {  
  "User:Create": { userId: string; email: string };  
  "User:Update": { userId: string; changes: Record\<string, unknown\> };  
  //... maps other events  
}

function dispatchEvent\<E extends EventType\>(  
  event: E,  
  payload: E extends keyof EventPayloads? EventPayloads\[E\] : never  
) {  
  console.log(\`Dispatching ${event}\`, payload);  
}

// ✅ Correct  
dispatchEvent("User:Create", { userId: "123", email: "test@test.com" });

// ❌ Error: Argument of type '"User:Archive"' is not assignable to parameter of type 'EventType'.  
// dispatchEvent("User:Archive", {});

// ❌ Error: Property 'email' is missing in type...  
// dispatchEvent("User:Create", { userId: "123" });

### **2.3 Generics and Constraints**

Generics allow code to be reusable while maintaining type safety. However, unconstrained generics can be essentially any. Strict architecture requires the use of **Generic Constraints** (extends) to limit what types can be passed.20

**Best Practice: Constraining extends**

Always constrain generics to the minimal shape required by the function. This improves error messages and prevents misuse.

TypeScript

// Weak Generic  
function getLengthBad\<T\>(arg: T): number {  
  // Error: Property 'length' does not exist on type 'T'.  
  // return arg.length;   
  return 0;   
}

// Strict Constraint  
interface HasLength {  
  length: number;  
}

function getLength\<T extends HasLength\>(arg: T): number {  
  return arg.length;  
}

getLength("hello"); // ✅ Works (string has length)  
getLength(); // ✅ Works (array has length)  
// getLength(123); // ❌ Error: Argument of type 'number' is not assignable to parameter of type 'HasLength'.

---

## **Domain 3: Conditional Logic and Inference**

Conditional types (T extends U? X : Y) introduce logic into the type system, allowing types to adapt based on inputs. This is crucial for library authors and for creating sophisticated utility types.

### **3.1 The infer Keyword**

The infer keyword works like pattern matching. It allows us to extract a part of a type definition and assign it to a new type variable.22

**Strict Pattern: Unwrapping Promises and Function Returns**

While TypeScript provides Awaited\<T\> and ReturnType\<T\>, understanding how to build them is essential for custom extraction (e.g., extracting the success type from a Result object).

TypeScript

// Extract the type inside a Promise  
type UnwrapPromise\<T\> \= T extends Promise\<infer U\>? U : T;

// Extract the return type of a function  
type MyReturnType\<T\> \= T extends (...args: any) \=\> infer R? R : never;

// Usage  
async function fetchUser() {  
  return { id: 1, name: "Alice" };  
}

type User \= UnwrapPromise\<MyReturnType\<typeof fetchUser\>\>;  
// Result: { id: number; name: string }

### **3.2 Distributive Conditional Types**

When a generic type T is a union, conditional types distribute over the union. ToArray\<string | number\> becomes string | number, not (string | number). To prevent this distribution (if we want to treat the union as a single group), we wrap the generic in a tuple: extends \[U\]?....24

**Architectural Note:** This behavior is often a source of subtle bugs. If your conditional type is producing a massive union of results instead of a single result, check for distribution.

---

## **Domain 4: Composition Patterns**

Architecture is about how pieces fit together. In TypeScript, the choice between interface and type, and the use of utility types, defines the composability of the system.

### **4.1 type vs interface**

The debate is settled for strict application architecture: **Prefer type**.

While interface supports **Declaration Merging** (where multiple declarations with the same name merge into one), this behavior is often undesirable in application code as it allows implicit modification of types. type aliases are closed and throw duplicate identifier errors, enforcing explicit composition.25

**Table 2: Composition Strategy**

| Feature | type Alias | interface | Strict Recommendation |
| :---- | :---- | :---- | :---- |
| **Primitives** | ✅ Yes | ❌ No | Use type |
| **Unions** | ✅ Yes | ❌ No | Use type |
| **Tuples** | ✅ Yes | ❌ No | Use type |
| **Declaration Merging** | ❌ No | ✅ Yes | Use type to prevent accidental merges |
| **Extensibility** | Intersection (&) | Inheritance (extends) | type (&) for explicit combination |
| **Library Authors** | Use for internal types | Use for public API | interface for public APIs to allow user augmentation |

**Strict Rule:** Use interface *only* when defining a public API contract that you explicitly intend consumers to extend (e.g., a plugin system context). For all internal domain models, props, and state, use type.

### **4.2 Utility Types**

TypeScript provides a standard library of utility types (Partial, Pick, Omit, Record). Mastery of these is required to avoid duplication.28

**Pattern: The Omit & Pick Dance**

When defining component props or DTOs (Data Transfer Objects), never redefine fields. Pick them from the canonical model.

TypeScript

// Canonical Model (Single Source of Truth)  
type User \= {  
  id: string;  
  email: string;  
  passwordHash: string;  
  createdAt: Date;  
  role: "admin" | "user";  
};

// View Model (for UI)  
// We remove sensitive data (passwordHash) and server-only fields (createdAt)  
type UserProfile \= Pick\<User, "id" | "email" | "role"\>;

// Creation DTO  
// ID is generated by server, role defaults to user  
type CreateUserDTO \= Omit\<User, "id" | "createdAt" | "role"\>;

---

## **Domain 5: Configuration Mastery (tsconfig.json)**

A strict codebase begins with the compiler configuration. The strict: true setting is merely the starting line. For a robust architecture, we must enable advanced checks that handle edge cases often ignored by default.30

### **5.1 The Strict Configuration Bible**

Copy this configuration into your base tsconfig.json. It represents the strictest possible setting for modern TypeScript development (TS 5.x+).

JSON

{  
  "compilerOptions": {  
    /\* 1\. Base Strictness \*/  
    "strict": true,  
    "noImplicitAny": true,  
    "strictNullChecks": true,  
    "strictFunctionTypes": true,  
    "strictBindCallApply": true,  
    "strictPropertyInitialization": true,  
    "noImplicitThis": true,  
    "alwaysStrict": true,

    /\* 2\. The "Beyond Strict" Settings (The Architect's Choice) \*/  
    "noUncheckedIndexedAccess": true,  /\* Critical for array safety \*/  
    "exactOptionalPropertyTypes": true, /\* Distinguishes undefined vs missing \*/  
    "useUnknownInCatchVariables": true, /\* Forces error checking in catch blocks \*/  
    "noImplicitOverride": true,        /\* Enforces 'override' keyword in classes \*/  
    "noImplicitReturns": true,  
    "noFallthroughCasesInSwitch": true,  
    "allowUnreachableCode": false,

    /\* 3\. Module Resolution Strategy \*/  
    "module": "NodeNext",              /\* Modern ESM support \*/  
    "moduleResolution": "NodeNext",  
    "resolveJsonModule": true,  
    "isolatedModules": true,           /\* Required for Babel/Vite/swc \*/  
    "verbatimModuleSyntax": true,      /\* Enforces explicit type imports \*/

    /\* 4\. Project Health \*/  
    "skipLibCheck": true,              /\* Speeds up builds, ignores library errors \*/  
    "forceConsistentCasingInFileNames": true  
  }  
}

### **5.2 Deep Dive: noUncheckedIndexedAccess**

This is arguably the most critical setting for preventing runtime crashes.33 By default, TypeScript assumes accessing an array index or an object key always succeeds.

**The Problem (Default Behavior):**

TypeScript

const users: User \=;  
// TypeScript assumes this is a User, but it is actually undefined.  
// Runtime Error: Cannot read property 'name' of undefined.  
const user \= users;   
console.log(user.name); 

**The Strict Solution (noUncheckedIndexedAccess: true):**

TypeScript

const users: User \=;  
const user \= users; // Type is inferred as: User | undefined

// Forces explicit check  
if (user) {  
  console.log(user.name); // Safe, type is User  
}

### **5.3 Deep Dive: exactOptionalPropertyTypes**

This setting enforces semantic correctness between "missing property" and "undefined property".36

**Scenario:**

* **Missing Key:** "Use the default behavior."  
* **Undefined Value:** "Explicitly set this to nothing."

TypeScript

interface Options {  
  timeout?: number;  
}

// With exactOptionalPropertyTypes: true  
const o1: Options \= {}; // ✅ Valid  
const o2: Options \= { timeout: 1000 }; // ✅ Valid

// ❌ Error: Type 'undefined' is not assignable to type 'number'.  
// This prevents accidental assignment of undefined where a number is expected.  
// const o3: Options \= { timeout: undefined }; 

---

## **Domain 6: The Runtime Bridge (Zod Integration)**

One of the most dangerous misconceptions in TypeScript is that types exist at runtime. They do not. Once compiled, all type information is erased. If your API returns data that doesn't match your interface, TypeScript cannot save you.

Strict architecture requires a **Runtime Bridge**. We use **Zod** to validate data at the I/O boundaries (API responses, form inputs, route params) and *infer* the static types from these validators.3

### **6.1 Single Source of Truth Pattern**

Do not write a TypeScript interface and a Zod schema separately. This leads to drift. Define the Schema, and infer the Type.

TypeScript

import { z } from "zod";

// 1\. Define the Runtime Schema (The Truth)  
export const UserProfileSchema \= z.object({  
  id: z.string().uuid(),  
  username: z.string().min(3).max(20),  
  email: z.string().email(),  
  role: z.enum(\["admin", "editor", "viewer"\]), // Replaces TypeScript Enums  
  preferences: z.object({  
    theme: z.enum(\["light", "dark"\]),  
    notifications: z.boolean(),  
  }),  
  lastLogin: z.string().datetime().optional(),  
});

// 2\. Infer the Static Type  
export type UserProfile \= z.infer\<typeof UserProfileSchema\>;

// 3\. The Runtime Bridge Function  
export async function fetchUserProfile(userId: string): Promise\<UserProfile\> {  
  const response \= await fetch(\`/api/users/${userId}\`);  
    
  if (\!response.ok) throw new Error("Network response was not ok");  
    
  const rawData \= await response.json();

  // 4\. Strict Parsing (The Guard)  
  // If rawData does not match the schema, this throws a detailed ZodError.  
  // This guarantees that any 'UserProfile' object in the app STRICTLY adheres to the schema.  
  return UserProfileSchema.parse(rawData);  
}

### **6.2 Generic Schema Factories**

When building reusable architectures, we often need schemas for generic envelopes (e.g., a standard API response wrapper). Zod supports this via generic functions.39

TypeScript

import { z } from "zod";

// A generic schema factory for standardized API responses  
function createApiResponseSchema\<T extends z.ZodTypeAny\>(itemSchema: T) {  
  return z.object({  
    status: z.number(),  
    message: z.string(),  
    data: itemSchema,  
    timestamp: z.string().datetime(),  
  });  
}

// Creating a specific schema from the generic factory  
const UserResponseSchema \= createApiResponseSchema(UserProfileSchema);

// Inferred Type: { status: number; message: string; data: UserProfile; timestamp: string; }  
type UserResponse \= z.infer\<typeof UserResponseSchema\>;

### **6.3 Recursive Schemas**

Recursive types (like tree structures, comments, or categories) require special handling in Zod because TypeScript cannot infer the type of a variable that references itself during its own definition. We use z.lazy to defer evaluation.40

TypeScript

// 1\. Define the Base Type manually to aid recursion inference  
type Category \= {  
  name: string;  
  subcategories: Category;  
};

// 2\. Use z.lazy for recursion  
const CategorySchema: z.ZodType\<Category\> \= z.lazy(() \=\>  
  z.object({  
    name: z.string(),  
    subcategories: z.array(CategorySchema),  
  })  
);

---

## **Domain 7: Modern Ecosystem Patterns**

Strict architecture extends beyond pure TypeScript into how we interact with frameworks like React and Node.js.

### **7.1 Strict React Patterns**

In React, type safety often degrades at the props boundary. We use ComponentProps to extract types from third-party libraries and avoid generic React.FC unless necessary for strict return typing.42

#### **Polymorphic Components (The as Prop)**

Building a component that accepts an as prop (rendering div, span, or a) while forwarding refs correctly is a complex architectural challenge. The intersection of Generics and forwardRef often breaks inference. Below is the strict architectural solution that maintains full type safety without casting.45

TypeScript

import React from 'react';

// 1\. Define Props with 'as' generic  
type PolymorphicProps\<C extends React.ElementType\> \= {  
  as?: C;  
  children: React.ReactNode;  
} & React.ComponentPropsWithoutRef\<C\>;

// 2\. Helper Type for Ref  
// We must extract the specific Ref type for the element C  
type PolymorphicRef\<C extends React.ElementType\> \= React.ComponentPropsWithRef\<C\>\["ref"\];

// 3\. The Strict Component Definition  
// We use a custom type assertion for the component function itself  
// because simple forwardRef does not support generic type inference well in TS 5.x.  
type PolymorphicComponent \= \<C extends React.ElementType \= "span"\>(  
  props: PolymorphicProps\<C\> & { ref?: PolymorphicRef\<C\> }  
) \=\> React.ReactNode;

export const Text: PolymorphicComponent \= React.forwardRef(  
  \<C extends React.ElementType \= "span"\>(  
    { as, children,...props }: PolymorphicProps\<C\>,  
    ref: PolymorphicRef\<C\>  
  ) \=\> {  
    const Component \= as |

| "span";  
    return (  
      \<Component ref={ref} {...props}\>  
        {children}  
      \</Component\>  
    );  
  }  
) as PolymorphicComponent; 

// Usage Examples:

// ✅ ref is HTMLAnchorElement, href is required  
const LinkExample \= \<Text as="a" href="https://example.com"\>Link\</Text\>;

// ✅ ref is HTMLParagraphElement  
const ParagraphExample \= \<Text as="p"\>Paragraph\</Text\>;

// ❌ Error: Property 'href' does not exist on type...  
// const InvalidExample \= \<Text as="div" href="\#" /\>;

### **7.2 Monorepo Architecture: Project References**

For large-scale systems, we avoid the "one giant tsconfig.json" anti-pattern. Instead, we use **Project References** (references array) and composite: true.47

**The Architectural Advantage:**

1. **Performance:** Enables incremental builds. If Package A changes, only packages depending on A are rechecked, not the entire repo.  
2. **Strict Boundaries:** Prevents accidental imports. You cannot import code from a package unless it is explicitly referenced in tsconfig.json.

The paths Trap:  
Avoid using paths (aliases like @app/utils) for internal package linking in monorepos. It confuses the build output and creates a mismatch between compile-time resolution and runtime node resolution. Use standard package.json exports and Project References for strict linking.47

---

## **Domain 8: Strict Error Handling (The Result Pattern)**

Standard error handling in TypeScript using try/catch is inherently unsafe. The error variable in a catch block is always unknown (or any if strictness is off).49 Furthermore, throwing errors is a "side effect" that is not reflected in the function signature, making it impossible to know if a function can fail just by looking at its type.

### **The Result Pattern**

Borrowing from functional languages like Rust and Haskell, strict architecture prefers returning a Result object. This forces the consumer to handle both success and failure cases explicitly.51

TypeScript

// Core Result Types  
type Success\<T\> \= { success: true; data: T };  
type Failure\<E\> \= { success: false; error: E };  
type Result\<T, E \= Error\> \= Success\<T\> | Failure\<E\>;

// Helper Constructors  
const ok \= \<T\>(data: T): Success\<T\> \=\> ({ success: true, data });  
const err \= \<E\>(error: E): Failure\<E\> \=\> ({ success: false, error });

// A Strict Function using Result  
// The signature explicitly declares it can return a string error  
function divide(a: number, b: number): Result\<number, string\> {  
  if (b \=== 0) {  
    return err("Cannot divide by zero");  
  }  
  return ok(a / b);  
}

// Usage Enforcement  
const result \= divide(10, 0);

if (result.success) {  
  // TypeScript knows 'result.data' exists and is a number  
  console.log(\`Result: ${result.data}\`);  
} else {  
  // TypeScript knows 'result.error' exists and is a string  
  console.error(\`Error: ${result.error}\`);  
}

This pattern eliminates the need for useUnknownInCatchVariables logic in standard business flow, reserving actual exceptions only for truly catastrophic, unrecoverable system failures (like OOM or process crashes).

---

## **Domain 9: Testing Types**

In a strict architecture, types are logic. Complex utility types (like DeepReadonly or UnwrapPromise) contain branching logic and edge cases. Therefore, they must be tested just like runtime code.

We use tools like tsd or expect-type to write assertions against the type system itself.53

TypeScript

import { expectType } from 'tsd';

// Test the UnwrapPromise type defined earlier  
type P \= Promise\<string\>;  
type Result \= UnwrapPromise\<P\>;

// Assert that Result is exactly string  
expectType\<string\>({} as Result);

// Assert that it is NOT any  
// (tsd checks for strict equality, not just assignability)  
// If UnwrapPromise returned 'any', this test would fail.

---

## **Conclusion**

Transitioning to strict TypeScript is a fundamental shift in engineering culture. It moves validation from "hope-based" (runtime debugging) to "guarantee-based" (compile-time verification).

By adhering to **Structural Typing** with **Brands**, leveraging **Zod** for the runtime bridge, enforcing **Strict Mode** configuration, and utilizing the **Result Pattern**, we transform the codebase from a loose collection of scripts into a resilient, enterprise-grade architecture.

The patterns defined here are the standard. any is obsolete. Implicit behavior is a risk. Type safety is non-negotiable.

---

# **Appendix: The "Strict Mode" Cheatsheet**

### **🚫 The Ban List: Architect's Vetos**

| Construct | Status | Reason | Replacement |
| :---- | :---- | :---- | :---- |
| **any** | **BANNED** | Disables type checking completely. | unknown \+ Zod / Narrowing |
| **enum** | **BANNED** | Runtime overhead, nominal issues, tree-shaking bloat. | Union of strings / as const object |
| **namespace** | **BANNED** | Legacy construct, confusing scope, hard to tree-shake. | ES Modules (import/export) |
| **\! (Non-null)** | **AVOID** | Hides potential runtime nulls; assumes strictness. | if check / Zod schema |
| **ts-ignore** | **BANNED** | Masks architecture failures. | ts-expect-error (only for testing) |
| **Function** | **BANNED** | Unsafe untyped function (any args). | (...args: any) \=\> unknown |
| **object** | **BANNED** | Too vague (includes arrays, null in some versions). | Record\<string, unknown\> or specific shape |

### **🛠️ Utility Type Quick-Reference**

| Utility | Description | Strict Usage Note |
| :---- | :---- | :---- |
| **Partial\<T\>** | Makes all properties optional. | Use Exact\<Partial\<T\>\> to ban undefined if using exactOptionalPropertyTypes. |
| **Required\<T\>** | Makes all properties required. | useful for removing optionality from config objects. |
| **Readonly\<T\>** | Makes all properties readonly (shallow). | Prefer DeepReadonly\<T\> for state. |
| **Pick\<T, K\>** | Select subset of keys. | Preferred over defining new sub-interfaces. |
| **Omit\<T, K\>** | Remove subset of keys. | Use carefully; Pick is often safer as it is an allow-list. |
| **Record\<K, V\>** | Dictionary of value V with key K. | Use instead of { \[key: string\]: V } index signatures. |
| **ReturnType\<T\>** | Return type of function T. | Useful for deducing types from library functions. |
| **Parameters\<T\>** | Tuple of parameters of function T. | Useful for wrapping/decorating functions. |

**(End of Report)**

#### **Works cited**

1. Structural vs. Nominal Types | Learn TypeScript w/ Mike North, accessed November 28, 2025, [https://www.typescript-training.com/course/fundamentals-v3/05-structural-vs-nominal-types/](https://www.typescript-training.com/course/fundamentals-v3/05-structural-vs-nominal-types/)  
2. accessed November 28, 2025, [https://blog.logrocket.com/when-to-use-never-unknown-typescript/\#:\~:text=In%20general%2C%20use%20the%20most,not%20exist%20when%20you%20can.](https://blog.logrocket.com/when-to-use-never-unknown-typescript/#:~:text=In%20general%2C%20use%20the%20most,not%20exist%20when%20you%20can.)  
3. Zod \+ TypeScript: Schema Validation Made Easy \- Telerik.com, accessed November 28, 2025, [https://www.telerik.com/blogs/zod-typescript-schema-validation-made-easy](https://www.telerik.com/blogs/zod-typescript-schema-validation-made-easy)  
4. Structural vs. Nominal Type Systems \- Alex Woods, accessed November 28, 2025, [https://www.alexhwoods.com/structural-vs-nominal-type-systems](https://www.alexhwoods.com/structural-vs-nominal-type-systems)  
5. Branded Types in TypeScript: techniques \- DEV Community, accessed November 28, 2025, [https://dev.to/saleor/branded-types-in-typescript-techniques-340f](https://dev.to/saleor/branded-types-in-typescript-techniques-340f)  
6. TypeScript: Branded Types | Hacker News, accessed November 28, 2025, [https://news.ycombinator.com/item?id=40146751](https://news.ycombinator.com/item?id=40146751)  
7. zod and newtype-ts | Full type-safety in Typescript | Sandro Maglione, accessed November 28, 2025, [https://www.sandromaglione.com/articles/zod-and-newtype-ts-full-type-safety-with-typescript](https://www.sandromaglione.com/articles/zod-and-newtype-ts-full-type-safety-with-typescript)  
8. 'unknown' vs. 'any' \- typescript \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/51439843/unknown-vs-any](https://stackoverflow.com/questions/51439843/unknown-vs-any)  
9. Documentation \- Do's and Don'ts \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html)  
10. Understanding TypeScript's never and unknown Types \- Better Stack, accessed November 28, 2025, [https://betterstack.com/community/guides/scaling-nodejs/never-unknown-types/](https://betterstack.com/community/guides/scaling-nodejs/never-unknown-types/)  
11. TypeScript's any vs unknown vs never: When and How to Use Them \- Frontend Master, accessed November 28, 2025, [https://rahuulmiishra.medium.com/typescripts-any-vs-unknown-vs-never-when-and-how-to-use-them-35d81ea57c01](https://rahuulmiishra.medium.com/typescripts-any-vs-unknown-vs-never-when-and-how-to-use-them-35d81ea57c01)  
12. When to use never and unknown in TypeScript \- LogRocket Blog, accessed November 28, 2025, [https://blog.logrocket.com/when-to-use-never-unknown-typescript/](https://blog.logrocket.com/when-to-use-never-unknown-typescript/)  
13. Documentation \- Advanced Types \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/advanced-types.html](https://www.typescriptlang.org/docs/handbook/advanced-types.html)  
14. What Are TypeScript Type Predicates? \- Built In, accessed November 28, 2025, [https://builtin.com/articles/typescript-type-predicates](https://builtin.com/articles/typescript-type-predicates)  
15. Documentation \- Narrowing \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/2/narrowing.html](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)  
16. Documentation \- Mapped Types \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/2/mapped-types.html](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)  
17. TypeScript and Advanced Type Manipulation: Mapped Types, Template Literal Types, and More | by Frontend Highlights | Medium, accessed November 28, 2025, [https://medium.com/@ignatovich.dm/typescript-and-advanced-type-manipulation-mapped-types-template-literal-types-and-more-cc22533bc15d](https://medium.com/@ignatovich.dm/typescript-and-advanced-type-manipulation-mapped-types-template-literal-types-and-more-cc22533bc15d)  
18. Documentation \- Template Literal Types \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)  
19. Mastering Advanced TypeScript Typings: A Complete Guide with Real-World Examples | by muhammed shanoob A K | Medium, accessed November 28, 2025, [https://medium.com/@muhmdshanoob/mastering-advanced-typescript-typings-a-complete-guide-with-real-world-examples-9af3f60d0f12](https://medium.com/@muhmdshanoob/mastering-advanced-typescript-typings-a-complete-guide-with-real-world-examples-9af3f60d0f12)  
20. Documentation \- Generics \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/2/generics.html](https://www.typescriptlang.org/docs/handbook/2/generics.html)  
21. A Comprehensive Guide to TypeScript Generics | by Robin Viktorsson \- Medium, accessed November 28, 2025, [https://medium.com/@robinviktorsson/a-comprehensive-guide-to-typescript-generics-ed01f1f83ac6](https://medium.com/@robinviktorsson/a-comprehensive-guide-to-typescript-generics-ed01f1f83ac6)  
22. A Deep Dive into TypeScript's infer Keyword \- DEV Community, accessed November 28, 2025, [https://dev.to/leapcell/a-deep-dive-into-typescripts-infer-keyword-1o4b](https://dev.to/leapcell/a-deep-dive-into-typescripts-infer-keyword-1o4b)  
23. Advanced Patterns with TypeScript's infer Keyword \- Tillitsdone, accessed November 28, 2025, [https://tillitsdone.com/blogs/typescript-infer-keyword-patterns/](https://tillitsdone.com/blogs/typescript-infer-keyword-patterns/)  
24. Documentation \- Conditional Types \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/2/conditional-types.html](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)  
25. TypeScript Interface vs Type: Best Practices and Key Differences \- Netguru, accessed November 28, 2025, [https://www.netguru.com/blog/typescript-interface-vs-type](https://www.netguru.com/blog/typescript-interface-vs-type)  
26. Type vs Interface in TypeScript: When and Why to Use Each | by Gabriel Varela \- Medium, accessed November 28, 2025, [https://gabrielvrl.medium.com/type-vs-interface-in-typescript-when-and-why-to-use-each-229d48658d67](https://gabrielvrl.medium.com/type-vs-interface-in-typescript-when-and-why-to-use-each-229d48658d67)  
27. Interfaces vs Types in TypeScript \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/37233735/interfaces-vs-types-in-typescript](https://stackoverflow.com/questions/37233735/interfaces-vs-types-in-typescript)  
28. TypeScript | Utility Types \- Codecademy, accessed November 28, 2025, [https://www.codecademy.com/resources/docs/typescript/utility-types](https://www.codecademy.com/resources/docs/typescript/utility-types)  
29. Utility Types in TypeScript: Partial, Required, Pick, Omit and 10 more... \- DEV Community, accessed November 28, 2025, [https://dev.to/rushi-patel/utility-types-in-typescript-a-detailed-explanation-2m9p](https://dev.to/rushi-patel/utility-types-in-typescript-a-detailed-explanation-2m9p)  
30. Recommendations for a full strict type tsconfig json? : r/typescript \- Reddit, accessed November 28, 2025, [https://www.reddit.com/r/typescript/comments/1ixh398/recommendations\_for\_a\_full\_strict\_type\_tsconfig/](https://www.reddit.com/r/typescript/comments/1ixh398/recommendations_for_a_full_strict_type_tsconfig/)  
31. Documentation \- tsc CLI Options \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/docs/handbook/compiler-options.html](https://www.typescriptlang.org/docs/handbook/compiler-options.html)  
32. The Strictest TypeScript Config | Vladyslav Zubko, accessed November 28, 2025, [https://whatislove.dev/articles/the-strictest-typescript-config/](https://whatislove.dev/articles/the-strictest-typescript-config/)  
33. TSConfig Option: noUncheckedIndexedAccess \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html](https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html)  
34. Make accessing objects safer by enabling 'noUncheckedIndexedAccess' in tsconfig, accessed November 28, 2025, [https://www.totaltypescript.com/tips/make-accessing-objects-safer-by-enabling-nouncheckedindexedaccess-in-tsconfig](https://www.totaltypescript.com/tips/make-accessing-objects-safer-by-enabling-nouncheckedindexedaccess-in-tsconfig)  
35. TypeScript array access with noUncheckedIndexedAccess \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/78616119/typescript-array-access-with-nouncheckedindexedaccess](https://stackoverflow.com/questions/78616119/typescript-array-access-with-nouncheckedindexedaccess)  
36. TSConfig Reference \- Docs on every TSConfig option \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/tsconfig/](https://www.typescriptlang.org/tsconfig/)  
37. A Complete Guide to Zod \- Better Stack, accessed November 28, 2025, [https://betterstack.com/community/guides/scaling-nodejs/zod-explained/](https://betterstack.com/community/guides/scaling-nodejs/zod-explained/)  
38. Zod for TypeScript: A must-know library for AI development \- WorkOS, accessed November 28, 2025, [https://workos.com/blog/zod-for-typescript](https://workos.com/blog/zod-for-typescript)  
39. Creating zod schema for generic interface \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/74907523/creating-zod-schema-for-generic-interface](https://stackoverflow.com/questions/74907523/creating-zod-schema-for-generic-interface)  
40. Designing the perfect Typescript schema validation library \- Colin McDonnell, accessed November 28, 2025, [https://colinhacks.com/essays/zod](https://colinhacks.com/essays/zod)  
41. Using Zod with Recursive types and infer them properly \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/76682976/using-zod-with-recursive-types-and-infer-them-properly](https://stackoverflow.com/questions/76682976/using-zod-with-recursive-types-and-infer-them-properly)  
42. TypeScript React.FC  
43. The Better Way to Type React Components | by Mikael Brevik \- Variant, accessed November 28, 2025, [https://blog.variant.no/a-better-way-to-type-react-components-9a6460a1d4b7](https://blog.variant.no/a-better-way-to-type-react-components-9a6460a1d4b7)  
44. ComponentProps: React's Most Useful Type Helper | Total TypeScript, accessed November 28, 2025, [https://www.totaltypescript.com/react-component-props-type-helper](https://www.totaltypescript.com/react-component-props-type-helper)  
45. Build strongly typed polymorphic components with React and TypeScript \- LogRocket Blog, accessed November 28, 2025, [https://blog.logrocket.com/build-strongly-typed-polymorphic-components-react-typescript/](https://blog.logrocket.com/build-strongly-typed-polymorphic-components-react-typescript/)  
46. How To Use forwardRef With Generic Components | Total TypeScript, accessed November 28, 2025, [https://www.totaltypescript.com/forwardref-with-generic-components](https://www.totaltypescript.com/forwardref-with-generic-components)  
47. Managing TypeScript Packages in Monorepos | Nx Blog, accessed November 28, 2025, [https://nx.dev/blog/managing-ts-packages-in-monorepos](https://nx.dev/blog/managing-ts-packages-in-monorepos)  
48. TypeScript project references \- moonrepo, accessed November 28, 2025, [https://moonrepo.dev/docs/guides/javascript/typescript-project-refs](https://moonrepo.dev/docs/guides/javascript/typescript-project-refs)  
49. TSConfig Option: useUnknownInCatchVariables \- TypeScript, accessed November 28, 2025, [https://www.typescriptlang.org/tsconfig/useUnknownInCatchVariables.html](https://www.typescriptlang.org/tsconfig/useUnknownInCatchVariables.html)  
50. Error object inside catch is of type unknown \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/68240884/error-object-inside-catch-is-of-type-unknown](https://stackoverflow.com/questions/68240884/error-object-inside-catch-is-of-type-unknown)  
51. A Better Way to Handle Errors in TypeScript: Type-Safe Error Handling with Result, accessed November 28, 2025, [https://brettchalupa.com/blog/a-better-way-to-handle-errors-in-typescript](https://brettchalupa.com/blog/a-better-way-to-handle-errors-in-typescript)  
52. Creating a Result Type in TypeScript \- Dennis O'Keeffe, accessed November 28, 2025, [https://www.dennisokeeffe.com/blog/2024-07-14-creating-a-result-type-in-typescript](https://www.dennisokeeffe.com/blog/2024-07-14-creating-a-result-type-in-typescript)  
53. Testing Types in TypeScript, accessed November 28, 2025, [https://typescript.tv/hands-on/testing-types-in-typescript/](https://typescript.tv/hands-on/testing-types-in-typescript/)  
54. How to write tests for typescript typing definition? \- Stack Overflow, accessed November 28, 2025, [https://stackoverflow.com/questions/49296151/how-to-write-tests-for-typescript-typing-definition](https://stackoverflow.com/questions/49296151/how-to-write-tests-for-typescript-typing-definition)