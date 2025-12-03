# Module 2: TypeScript Fundamentals

> TypeScript for JavaScript developers - the practical stuff you actually need

## Why TypeScript?

Coming from PHP/Laravel, you're used to:
```php
public function getUser(int $id): User
```

JavaScript doesn't have this. TypeScript adds it:
```typescript
function getUser(id: number): User
```

**Benefits for DSAI**:
- Catch bugs before runtime (typos, wrong types)
- Better IDE autocomplete
- Self-documenting code
- Refactor with confidence

---

## Basic Type Annotations

### Variables
```typescript
// JavaScript - no types
let title = "Two Sum";
let difficulty = 1;
let isCompleted = false;

// TypeScript - explicit types (optional, TS can infer these)
let title: string = "Two Sum";
let difficulty: number = 1;
let isCompleted: boolean = false;

// TypeScript - inferred types (preferred for simple cases)
let title = "Two Sum";        // TS knows this is string
let difficulty = 1;           // TS knows this is number
let isCompleted = false;      // TS knows this is boolean
```

### Arrays
```typescript
// Array of strings
let tags: string[] = ["array", "hash-table"];

// Array of numbers
let testCases: number[] = [1, 2, 3];

// Mixed array (avoid if possible)
let mixed: (string | number)[] = ["hello", 42];
```

### Functions
```typescript
// JavaScript
function add(a, b) {
  return a + b;
}

// TypeScript
function add(a: number, b: number): number {
  return a + b;
}

// Arrow function
const add = (a: number, b: number): number => a + b;

// Optional parameters (like PHP's default values)
function greet(name: string, greeting?: string): string {
  return `${greeting ?? 'Hello'}, ${name}`;
}

// Default parameters
function greet(name: string, greeting: string = 'Hello'): string {
  return `${greeting}, ${name}`;
}
```

---

## Objects and Interfaces

### The Problem
```typescript
// JavaScript - no structure enforcement
const problem = {
  title: "Two Sum",
  difficulty: "easy",
  completed: false,
};

// Typo won't be caught until runtime
console.log(problem.titel); // undefined, no error!
```

### The Solution: Interfaces
```typescript
// Define the shape of your data
interface Problem {
  id: number;
  title: string;
  slug: string;
  difficulty: 'easy' | 'medium' | 'hard';  // Union type - only these values
  description: string;
  completed: boolean;
  tags: string[];
}

// Now TypeScript enforces the shape
const problem: Problem = {
  id: 1,
  title: "Two Sum",
  slug: "two-sum",
  difficulty: "easy",
  description: "Given an array...",
  completed: false,
  tags: ["array", "hash-table"],
};

// This would error:
console.log(problem.titel); // ❌ Property 'titel' does not exist
problem.difficulty = "super-hard"; // ❌ Not in union type
```

### Optional Properties
```typescript
interface User {
  id: number;
  email: string;
  name: string;
  avatar?: string;          // Optional - might not exist
  bio?: string;             // Optional
}

const user: User = {
  id: 1,
  email: "test@example.com",
  name: "John",
  // avatar and bio can be omitted
};
```

### Nested Interfaces
```typescript
interface TestCase {
  input: string;
  expected: string;
}

interface Problem {
  id: number;
  title: string;
  testCases: TestCase[];    // Array of TestCase objects
}
```

---

## Type vs Interface

Both can define object shapes. Use **interface** for objects, **type** for everything else:

```typescript
// Interface - for object shapes (can be extended)
interface Problem {
  id: number;
  title: string;
}

// Type - for unions, primitives, tuples
type Difficulty = 'easy' | 'medium' | 'hard';
type ID = string | number;
type Coordinate = [number, number];

// Extending interface
interface ProblemWithSolution extends Problem {
  solution: string;
}
```

---

## Generics (The "Scary" Part)

Generics let you write reusable code that works with any type.

### The Problem
```typescript
// This only works for numbers
function firstElement(arr: number[]): number {
  return arr[0];
}

// Need another function for strings?
function firstElementString(arr: string[]): string {
  return arr[0];
}
```

### The Solution: Generics
```typescript
// T is a placeholder for "any type"
function firstElement<T>(arr: T[]): T {
  return arr[0];
}

// TypeScript figures out T from usage
const num = firstElement([1, 2, 3]);        // T = number, returns number
const str = firstElement(["a", "b", "c"]);  // T = string, returns string
```

### Common Generic Patterns in React/Next.js
```typescript
// useState with type
const [problems, setProblems] = useState<Problem[]>([]);

// API response wrapper
interface ApiResponse<T> {
  data: T;
  success: boolean;
  error?: string;
}

// Usage
type ProblemsResponse = ApiResponse<Problem[]>;
type UserResponse = ApiResponse<User>;
```

### Don't Overthink It
When you see `<T>`, just think "this works with any type". You'll use generics more than you'll write them.

---

## React + TypeScript Patterns

### Component Props
```typescript
// Define props interface
interface ButtonProps {
  label: string;
  onClick: () => void;          // Function that returns nothing
  disabled?: boolean;           // Optional
  variant?: 'primary' | 'secondary';
}

// Use in component
function Button({ label, onClick, disabled = false, variant = 'primary' }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={variant === 'primary' ? 'bg-blue-500' : 'bg-gray-500'}
    >
      {label}
    </button>
  );
}
```

### Props with Children
```typescript
interface CardProps {
  title: string;
  children: React.ReactNode;    // Any valid React content
}

function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h2>{title}</h2>
      {children}
    </div>
  );
}

// Usage
<Card title="Problem">
  <p>Description here</p>
  <Button label="Submit" onClick={() => {}} />
</Card>
```

### Event Handlers
```typescript
// Form events
function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
  // ...
}

// Input change
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  console.log(e.target.value);
}

// Click event
function handleClick(e: React.MouseEvent<HTMLButtonElement>) {
  // ...
}
```

### useState
```typescript
// Type is inferred from initial value
const [count, setCount] = useState(0);           // number
const [name, setName] = useState('');            // string
const [isOpen, setIsOpen] = useState(false);     // boolean

// Explicit type needed for complex types or null
const [user, setUser] = useState<User | null>(null);
const [problems, setProblems] = useState<Problem[]>([]);
```

---

## Common Types You'll Use

```typescript
// Primitives
string, number, boolean, null, undefined

// Arrays
string[], number[], Problem[]

// Objects
{ key: string, value: number }

// Functions
() => void                          // No params, no return
(id: number) => Problem             // Takes number, returns Problem
(a: number, b: number) => number    // Takes 2 numbers, returns number

// Union types (OR)
string | number                     // Either string or number
'easy' | 'medium' | 'hard'          // Specific string values

// React specific
React.ReactNode                     // Any renderable content
React.FC<Props>                     // Function component (rarely needed now)
React.ChangeEvent<HTMLInputElement> // Input change event
React.FormEvent<HTMLFormElement>    // Form submit event
```

---

## Quick Tips

### 1. Let TypeScript Infer When Possible
```typescript
// ❌ Over-annotated
const name: string = "hello";
const numbers: number[] = [1, 2, 3];

// ✅ Let TS infer
const name = "hello";
const numbers = [1, 2, 3];
```

### 2. Use `as const` for Literal Types
```typescript
// Without as const - type is string[]
const difficulties = ['easy', 'medium', 'hard'];

// With as const - type is readonly ['easy', 'medium', 'hard']
const difficulties = ['easy', 'medium', 'hard'] as const;
type Difficulty = typeof difficulties[number]; // 'easy' | 'medium' | 'hard'
```

### 3. Non-null Assertion (Use Sparingly)
```typescript
// When you KNOW something isn't null but TS doesn't
const element = document.getElementById('app')!; // ! asserts non-null
```

### 4. Type Narrowing
```typescript
function processValue(value: string | number) {
  if (typeof value === 'string') {
    // TS knows value is string here
    return value.toUpperCase();
  }
  // TS knows value is number here
  return value * 2;
}
```

---

## DSAI-Specific Types (Preview)

Here's what your types might look like:

```typescript
// src/types/problem.ts
export interface Problem {
  id: number;
  title: string;
  slug: string;
  difficulty: 'easy' | 'medium' | 'hard';
  description: string;
  starterCode: {
    python: string;
    javascript: string;
    typescript: string;
  };
  testCases: TestCase[];
  tags: string[];
}

export interface TestCase {
  id: number;
  input: string;
  expected: string;
  isHidden: boolean;
}

export interface Submission {
  id: number;
  problemId: number;
  userId: number;
  code: string;
  language: 'python' | 'javascript' | 'typescript';
  status: 'pending' | 'running' | 'accepted' | 'wrong_answer' | 'error';
  runtime?: number;
  memory?: number;
  createdAt: Date;
}

export interface AIHint {
  level: 1 | 2 | 3;  // Hint specificity level
  content: string;
  tokensUsed: number;
}
```

---

## What's Next?

Now that you understand TypeScript basics, let's dive into Next.js routing:

[Module 3: Next.js App Router Deep Dive](./03-APP-ROUTER.md) →
