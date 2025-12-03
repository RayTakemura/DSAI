# Module 3: Next.js App Router Deep Dive

> Master file-based routing in Next.js 15+

## The App Router Mental Model

In Laravel, you define routes in a file:
```php
Route::get('/problems/{slug}', [ProblemController::class, 'show']);
```

In Next.js, **the file system IS your router**:
```
src/app/problems/[slug]/page.tsx  →  GET /problems/:slug
```

---

## Special Files

Next.js uses special filenames to define different parts of a route:

| File | Purpose |
|------|---------|
| `page.tsx` | The UI for this route (required to make route accessible) |
| `layout.tsx` | Shared wrapper for this route and children |
| `loading.tsx` | Loading UI (shows while page loads) |
| `error.tsx` | Error boundary for this route |
| `not-found.tsx` | 404 UI for this route |
| `route.ts` | API endpoint (instead of page) |

### Example Structure for DSAI
```
src/app/
├── layout.tsx              # Root layout (navbar, footer)
├── page.tsx                # Homepage (/)
├── loading.tsx             # Global loading state
├── not-found.tsx           # Global 404
├── problems/
│   ├── layout.tsx          # Problems layout (sidebar?)
│   ├── page.tsx            # Problems list (/problems)
│   ├── loading.tsx         # Loading state for problems
│   └── [slug]/
│       ├── page.tsx        # Problem detail (/problems/two-sum)
│       ├── loading.tsx     # Loading state for problem
│       └── error.tsx       # Error handling for problem
├── api/
│   ├── problems/
│   │   └── route.ts        # GET/POST /api/problems
│   └── ai/
│       └── hint/
│           └── route.ts    # POST /api/ai/hint
└── (auth)/                 # Route group (doesn't affect URL)
    ├── login/
    │   └── page.tsx        # /login
    └── register/
        └── page.tsx        # /register
```

---

## Basic Page

```tsx
// src/app/page.tsx
export default function HomePage() {
  return (
    <div>
      <h1>Welcome to DSAI</h1>
      <p>Master algorithms with AI-powered hints</p>
    </div>
  );
}
```

This component renders at `/`.

---

## Dynamic Routes

### Single Parameter
```tsx
// src/app/problems/[slug]/page.tsx

interface PageProps {
  params: Promise<{ slug: string }>;
}

export default async function ProblemPage({ params }: PageProps) {
  const { slug } = await params;

  // Fetch problem data
  const problem = await getProblem(slug);

  return (
    <div>
      <h1>{problem.title}</h1>
      <p>Difficulty: {problem.difficulty}</p>
    </div>
  );
}
```

**URL examples**:
- `/problems/two-sum` → `slug = "two-sum"`
- `/problems/valid-parentheses` → `slug = "valid-parentheses"`

### Multiple Parameters
```tsx
// src/app/problems/[slug]/submissions/[id]/page.tsx

interface PageProps {
  params: Promise<{
    slug: string;
    id: string;
  }>;
}

export default async function SubmissionPage({ params }: PageProps) {
  const { slug, id } = await params;
  // slug = "two-sum", id = "123"

  return <div>Submission {id} for {slug}</div>;
}
```

### Catch-All Routes
```tsx
// src/app/docs/[...slug]/page.tsx
// Matches /docs/a, /docs/a/b, /docs/a/b/c, etc.

interface PageProps {
  params: Promise<{ slug: string[] }>;
}

export default async function DocsPage({ params }: PageProps) {
  const { slug } = await params;
  // /docs/intro/getting-started → slug = ["intro", "getting-started"]

  return <div>Path: {slug.join('/')}</div>;
}
```

---

## Layouts

Layouts wrap pages and persist across navigation (don't re-render).

### Root Layout (Required)
```tsx
// src/app/layout.tsx
import type { Metadata } from 'next';
import { Navbar } from '@/components/navbar';
import './globals.css';

export const metadata: Metadata = {
  title: 'DSAI - Learn Algorithms with AI',
  description: 'A LeetCode clone with AI-powered hints',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        <main>{children}</main>
      </body>
    </html>
  );
}
```

### Nested Layout
```tsx
// src/app/problems/layout.tsx
import { Sidebar } from '@/components/sidebar';

export default function ProblemsLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex">
      <Sidebar />
      <div className="flex-1">{children}</div>
    </div>
  );
}
```

**Result**: All `/problems/*` pages get the sidebar automatically.

---

## Loading States

```tsx
// src/app/problems/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse">
      <div className="h-8 bg-gray-200 rounded w-1/3 mb-4" />
      <div className="h-4 bg-gray-200 rounded w-full mb-2" />
      <div className="h-4 bg-gray-200 rounded w-2/3" />
    </div>
  );
}
```

This shows automatically while `page.tsx` is loading (fetching data).

### Loading for Specific Component (Suspense)
```tsx
// src/app/problems/[slug]/page.tsx
import { Suspense } from 'react';
import { ProblemDescription } from './problem-description';
import { CodeEditor } from './code-editor';

export default function ProblemPage() {
  return (
    <div className="grid grid-cols-2">
      <Suspense fallback={<DescriptionSkeleton />}>
        <ProblemDescription />
      </Suspense>

      <Suspense fallback={<EditorSkeleton />}>
        <CodeEditor />
      </Suspense>
    </div>
  );
}
```

---

## Error Handling

```tsx
// src/app/problems/[slug]/error.tsx
'use client'; // Error boundaries must be Client Components

interface ErrorProps {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function Error({ error, reset }: ErrorProps) {
  return (
    <div className="p-4">
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

---

## Not Found

### Global 404
```tsx
// src/app/not-found.tsx
import Link from 'next/link';

export default function NotFound() {
  return (
    <div className="text-center py-20">
      <h1 className="text-4xl font-bold">404</h1>
      <p>Page not found</p>
      <Link href="/" className="text-blue-500">
        Go home
      </Link>
    </div>
  );
}
```

### Trigger 404 Programmatically
```tsx
// src/app/problems/[slug]/page.tsx
import { notFound } from 'next/navigation';

export default async function ProblemPage({ params }: PageProps) {
  const { slug } = await params;
  const problem = await getProblem(slug);

  if (!problem) {
    notFound(); // Shows not-found.tsx
  }

  return <div>{problem.title}</div>;
}
```

---

## Route Groups

Organize routes without affecting the URL structure:

```
src/app/
├── (marketing)/           # Group - no URL impact
│   ├── layout.tsx         # Marketing-specific layout
│   ├── page.tsx           # / (homepage)
│   ├── about/
│   │   └── page.tsx       # /about
│   └── pricing/
│       └── page.tsx       # /pricing
├── (app)/                 # Group - no URL impact
│   ├── layout.tsx         # App-specific layout (with auth)
│   ├── problems/
│   │   └── page.tsx       # /problems
│   └── dashboard/
│       └── page.tsx       # /dashboard
└── (auth)/
    ├── layout.tsx         # Auth layout (centered card)
    ├── login/
    │   └── page.tsx       # /login
    └── register/
        └── page.tsx       # /register
```

---

## API Routes

```tsx
// src/app/api/problems/route.ts
import { NextResponse } from 'next/server';

// GET /api/problems
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const difficulty = searchParams.get('difficulty');

  const problems = await db.problem.findMany({
    where: difficulty ? { difficulty } : undefined,
  });

  return NextResponse.json(problems);
}

// POST /api/problems
export async function POST(request: Request) {
  const body = await request.json();

  const problem = await db.problem.create({
    data: body,
  });

  return NextResponse.json(problem, { status: 201 });
}
```

### Dynamic API Routes
```tsx
// src/app/api/problems/[slug]/route.ts

interface RouteParams {
  params: Promise<{ slug: string }>;
}

export async function GET(request: Request, { params }: RouteParams) {
  const { slug } = await params;

  const problem = await db.problem.findUnique({
    where: { slug },
  });

  if (!problem) {
    return NextResponse.json(
      { error: 'Problem not found' },
      { status: 404 }
    );
  }

  return NextResponse.json(problem);
}
```

---

## Navigation

### Link Component
```tsx
import Link from 'next/link';

// Basic link
<Link href="/problems">View Problems</Link>

// Dynamic link
<Link href={`/problems/${problem.slug}`}>
  {problem.title}
</Link>

// With styling
<Link
  href="/problems"
  className="text-blue-500 hover:underline"
>
  Problems
</Link>
```

### Programmatic Navigation
```tsx
'use client';

import { useRouter } from 'next/navigation';

export function SubmitButton() {
  const router = useRouter();

  async function handleSubmit() {
    const result = await submitSolution();

    if (result.success) {
      router.push(`/submissions/${result.id}`);
      // or router.replace() to not add to history
      // or router.refresh() to re-fetch current page data
    }
  }

  return <button onClick={handleSubmit}>Submit</button>;
}
```

---

## Query Parameters

### Reading Query Params (Server Component)
```tsx
// src/app/problems/page.tsx

interface PageProps {
  searchParams: Promise<{
    difficulty?: string;
    tag?: string;
    page?: string;
  }>;
}

export default async function ProblemsPage({ searchParams }: PageProps) {
  const { difficulty, tag, page } = await searchParams;

  const problems = await getProblems({
    difficulty,
    tag,
    page: page ? parseInt(page) : 1,
  });

  return <ProblemsList problems={problems} />;
}
```

### Reading Query Params (Client Component)
```tsx
'use client';

import { useSearchParams } from 'next/navigation';

export function Filters() {
  const searchParams = useSearchParams();
  const difficulty = searchParams.get('difficulty');

  return <div>Current filter: {difficulty}</div>;
}
```

---

## Parallel Routes (Advanced)

Show multiple pages simultaneously:

```
src/app/problems/[slug]/
├── page.tsx
├── @editor/
│   └── page.tsx        # Code editor panel
├── @description/
│   └── page.tsx        # Problem description panel
└── layout.tsx
```

```tsx
// src/app/problems/[slug]/layout.tsx
export default function ProblemLayout({
  children,
  editor,
  description,
}: {
  children: React.ReactNode;
  editor: React.ReactNode;
  description: React.ReactNode;
}) {
  return (
    <div className="grid grid-cols-2 h-screen">
      <div>{description}</div>
      <div>{editor}</div>
    </div>
  );
}
```

---

## Route Handlers vs Server Actions

### When to use Route Handlers (`route.ts`)
- External API consumption
- Webhooks
- When you need full control over the response

### When to use Server Actions
- Form submissions
- Mutations from components
- When you want to avoid writing API boilerplate

```tsx
// Server Action approach (simpler for forms)
// src/app/problems/[slug]/actions.ts
'use server';

export async function submitSolution(formData: FormData) {
  const code = formData.get('code') as string;
  // Process and return result
  return { success: true };
}

// src/app/problems/[slug]/page.tsx
import { submitSolution } from './actions';

export default function ProblemPage() {
  return (
    <form action={submitSolution}>
      <textarea name="code" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## What's Next?

Understanding when to use Server vs Client Components is crucial:

[Module 4: Server vs Client Components](./04-SERVER-CLIENT-COMPONENTS.md) →
