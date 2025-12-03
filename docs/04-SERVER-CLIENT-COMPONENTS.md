# Module 4: Server vs Client Components

> The most important concept to understand in modern Next.js

## The Big Picture

In Vue, all components run in the browser. In Next.js:

- **Server Components** (default) - Render on the server, send HTML to browser
- **Client Components** - Render in the browser, like Vue components

This is the biggest mental shift from Vue/Laravel.

---

## Why Two Types?

### Server Components Benefits
- **Faster initial load** - HTML sent directly, no JavaScript to parse
- **Smaller bundle** - Component code stays on server
- **Direct database access** - No API needed
- **Secure** - Secrets never reach the browser

### Client Components Benefits
- **Interactivity** - Event handlers, state, effects
- **Browser APIs** - localStorage, window, navigator
- **Real-time updates** - WebSocket connections
- **Third-party libraries** - Many libraries need browser

---

## The Default: Server Components

Every component in Next.js App Router is a Server Component by default.

```tsx
// src/app/problems/page.tsx
// This is a Server Component (no "use client")

// You can use async/await directly!
export default async function ProblemsPage() {
  // This runs on the SERVER
  const problems = await db.problem.findMany();

  // Environment variables without NEXT_PUBLIC_ work here
  const apiKey = process.env.DATABASE_URL; // ✅ Safe, never sent to browser

  return (
    <ul>
      {problems.map(problem => (
        <li key={problem.id}>{problem.title}</li>
      ))}
    </ul>
  );
}
```

### What Server Components CAN'T Do

```tsx
// ❌ This will error - no hooks in Server Components
export default function ProblemsPage() {
  const [filter, setFilter] = useState('all'); // ❌ Error!
  useEffect(() => { /* ... */ }); // ❌ Error!

  return <div>...</div>;
}

// ❌ No event handlers
export default function ProblemsPage() {
  return (
    <button onClick={() => console.log('clicked')}> // ❌ Error!
      Click me
    </button>
  );
}
```

---

## Client Components: "use client"

Add `"use client"` at the top of the file to make it a Client Component:

```tsx
// src/components/problem-filter.tsx
'use client'; // This makes it a Client Component

import { useState } from 'react';

export function ProblemFilter() {
  const [difficulty, setDifficulty] = useState<string>('all');

  return (
    <select
      value={difficulty}
      onChange={(e) => setDifficulty(e.target.value)}
    >
      <option value="all">All</option>
      <option value="easy">Easy</option>
      <option value="medium">Medium</option>
      <option value="hard">Hard</option>
    </select>
  );
}
```

---

## The Key Decision: When to Use Each

### Use Server Components When:
- Fetching data
- Accessing backend resources directly
- Keeping sensitive info on server
- Large dependencies that don't need client JS
- Static content

### Use Client Components When:
- Interactivity (onClick, onChange, etc.)
- Using hooks (useState, useEffect, etc.)
- Browser-only APIs (localStorage, window)
- Real-time features
- Third-party libraries that use browser APIs

---

## The Composition Pattern

**Key insight**: Server Components can import Client Components, but not vice versa.

```tsx
// src/app/problems/page.tsx (Server Component)
import { ProblemFilter } from '@/components/problem-filter'; // Client
import { ProblemCard } from '@/components/problem-card';     // Server

export default async function ProblemsPage() {
  const problems = await db.problem.findMany(); // Fetched on server

  return (
    <div>
      {/* Client component for interactivity */}
      <ProblemFilter />

      {/* Server-rendered list */}
      <div className="grid gap-4">
        {problems.map(problem => (
          <ProblemCard key={problem.id} problem={problem} />
        ))}
      </div>
    </div>
  );
}
```

```tsx
// src/components/problem-card.tsx (Server Component - no "use client")
import { Problem } from '@/types';

interface ProblemCardProps {
  problem: Problem;
}

export function ProblemCard({ problem }: ProblemCardProps) {
  // No interactivity needed, stays as Server Component
  return (
    <div className="border rounded p-4">
      <h3>{problem.title}</h3>
      <span className={`badge-${problem.difficulty}`}>
        {problem.difficulty}
      </span>
    </div>
  );
}
```

---

## Passing Server Data to Client Components

Server Components can pass data to Client Components via props:

```tsx
// src/app/problems/[slug]/page.tsx (Server Component)
import { CodeEditor } from '@/components/code-editor';

export default async function ProblemPage({ params }: PageProps) {
  const { slug } = await params;
  const problem = await getProblem(slug);

  return (
    <div>
      <h1>{problem.title}</h1>
      {/* Pass server data to client component */}
      <CodeEditor
        initialCode={problem.starterCode}
        problemId={problem.id}
      />
    </div>
  );
}
```

```tsx
// src/components/code-editor.tsx (Client Component)
'use client';

import { useState } from 'react';

interface CodeEditorProps {
  initialCode: string;
  problemId: number;
}

export function CodeEditor({ initialCode, problemId }: CodeEditorProps) {
  const [code, setCode] = useState(initialCode);

  async function handleSubmit() {
    const response = await fetch('/api/submit', {
      method: 'POST',
      body: JSON.stringify({ code, problemId }),
    });
    // Handle response
  }

  return (
    <div>
      <textarea
        value={code}
        onChange={(e) => setCode(e.target.value)}
      />
      <button onClick={handleSubmit}>Submit</button>
    </div>
  );
}
```

---

## The Children Pattern

Pass Server Components as children to Client Components:

```tsx
// src/components/interactive-wrapper.tsx (Client Component)
'use client';

import { useState } from 'react';

interface InteractiveWrapperProps {
  children: React.ReactNode;
}

export function InteractiveWrapper({ children }: InteractiveWrapperProps) {
  const [isExpanded, setIsExpanded] = useState(false);

  return (
    <div>
      <button onClick={() => setIsExpanded(!isExpanded)}>
        Toggle
      </button>
      {isExpanded && children}
    </div>
  );
}
```

```tsx
// src/app/problems/page.tsx (Server Component)
import { InteractiveWrapper } from '@/components/interactive-wrapper';
import { ExpensiveServerComponent } from '@/components/expensive';

export default async function Page() {
  return (
    <InteractiveWrapper>
      {/* This renders on server, passed as HTML */}
      <ExpensiveServerComponent />
    </InteractiveWrapper>
  );
}
```

---

## Common Mistakes

### Mistake 1: Making Everything Client Components

```tsx
// ❌ Don't do this
'use client';

export default function ProblemsPage() {
  const [problems, setProblems] = useState([]);

  useEffect(() => {
    fetch('/api/problems')
      .then(res => res.json())
      .then(setProblems);
  }, []);

  return <div>{/* render problems */}</div>;
}
```

```tsx
// ✅ Do this instead - Server Component
export default async function ProblemsPage() {
  const problems = await db.problem.findMany();

  return <div>{/* render problems */}</div>;
}
```

### Mistake 2: Forgetting "use client"

```tsx
// ❌ This will error at runtime
export default function Counter() {
  const [count, setCount] = useState(0); // Error: useState not allowed

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

```tsx
// ✅ Add "use client"
'use client';

export default function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### Mistake 3: Importing Server-Only Code in Client Components

```tsx
// ❌ This will error
'use client';

import { db } from '@/lib/db'; // Database can't run in browser!

export function ProblemList() {
  // ...
}
```

---

## DSAI Practical Examples

### Problem List Page (Server + Client)

```tsx
// src/app/problems/page.tsx (Server Component)
import { ProblemFilters } from '@/components/problem-filters';
import { ProblemTable } from '@/components/problem-table';
import { db } from '@/lib/db';

interface PageProps {
  searchParams: Promise<{ difficulty?: string; tag?: string }>;
}

export default async function ProblemsPage({ searchParams }: PageProps) {
  const { difficulty, tag } = await searchParams;

  // Server-side data fetching
  const problems = await db.problem.findMany({
    where: {
      ...(difficulty && { difficulty }),
      ...(tag && { tags: { has: tag } }),
    },
    orderBy: { id: 'asc' },
  });

  return (
    <div className="container py-8">
      {/* Client component for interactive filters */}
      <ProblemFilters />

      {/* Server component - just renders data */}
      <ProblemTable problems={problems} />
    </div>
  );
}
```

```tsx
// src/components/problem-filters.tsx (Client Component)
'use client';

import { useRouter, useSearchParams } from 'next/navigation';

export function ProblemFilters() {
  const router = useRouter();
  const searchParams = useSearchParams();

  function handleDifficultyChange(difficulty: string) {
    const params = new URLSearchParams(searchParams.toString());
    if (difficulty === 'all') {
      params.delete('difficulty');
    } else {
      params.set('difficulty', difficulty);
    }
    router.push(`/problems?${params.toString()}`);
  }

  return (
    <select
      value={searchParams.get('difficulty') ?? 'all'}
      onChange={(e) => handleDifficultyChange(e.target.value)}
    >
      <option value="all">All Difficulties</option>
      <option value="easy">Easy</option>
      <option value="medium">Medium</option>
      <option value="hard">Hard</option>
    </select>
  );
}
```

### Code Editor with AI Hints

```tsx
// src/app/problems/[slug]/page.tsx (Server Component)
import { ProblemDescription } from '@/components/problem-description';
import { CodeWorkspace } from '@/components/code-workspace';
import { db } from '@/lib/db';

export default async function ProblemPage({ params }: PageProps) {
  const { slug } = await params;

  const problem = await db.problem.findUnique({
    where: { slug },
    include: { testCases: { where: { isHidden: false } } },
  });

  if (!problem) notFound();

  return (
    <div className="grid grid-cols-2 h-screen">
      {/* Server component - just displays content */}
      <ProblemDescription problem={problem} />

      {/* Client component - interactive editor */}
      <CodeWorkspace
        problemId={problem.id}
        starterCode={problem.starterCode}
        testCases={problem.testCases}
      />
    </div>
  );
}
```

```tsx
// src/components/code-workspace.tsx (Client Component)
'use client';

import { useState } from 'react';
import { Editor } from '@monaco-editor/react';

interface CodeWorkspaceProps {
  problemId: number;
  starterCode: string;
  testCases: TestCase[];
}

export function CodeWorkspace({
  problemId,
  starterCode,
  testCases,
}: CodeWorkspaceProps) {
  const [code, setCode] = useState(starterCode);
  const [hint, setHint] = useState<string | null>(null);
  const [isLoadingHint, setIsLoadingHint] = useState(false);

  async function requestHint() {
    setIsLoadingHint(true);
    try {
      const response = await fetch('/api/ai/hint', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ problemId, code }),
      });
      const data = await response.json();
      setHint(data.hint);
    } finally {
      setIsLoadingHint(false);
    }
  }

  async function runCode() {
    // Submit code for evaluation
  }

  return (
    <div className="flex flex-col h-full">
      <div className="flex-1">
        <Editor
          defaultLanguage="python"
          value={code}
          onChange={(value) => setCode(value ?? '')}
        />
      </div>

      <div className="p-4 border-t">
        <button onClick={runCode} className="btn-primary">
          Run Code
        </button>
        <button
          onClick={requestHint}
          disabled={isLoadingHint}
          className="btn-secondary ml-2"
        >
          {isLoadingHint ? 'Getting hint...' : 'Get AI Hint'}
        </button>
      </div>

      {hint && (
        <div className="p-4 bg-blue-50 border-t">
          <strong>Hint:</strong> {hint}
        </div>
      )}
    </div>
  );
}
```

---

## Quick Reference

| Feature | Server Component | Client Component |
|---------|-----------------|------------------|
| Async/await | ✅ | ❌ |
| useState/useEffect | ❌ | ✅ |
| onClick/onChange | ❌ | ✅ |
| Direct DB access | ✅ | ❌ |
| Private env vars | ✅ | ❌ |
| Browser APIs | ❌ | ✅ |
| Import Client | ✅ | ✅ |
| Import Server | - | ❌ (as prop only) |

---

## What's Next?

Let's put it all together with a recommended project architecture:

[Module 5: Project Architecture for DSAI](./05-PROJECT-ARCHITECTURE.md) →
