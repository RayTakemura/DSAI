# Module 5: Project Architecture for DSAI

> Recommended structure for your LeetCode clone with AI hints

## Folder Structure

```
src/
├── app/                          # Next.js App Router
│   ├── (marketing)/              # Public pages (landing, about)
│   │   ├── layout.tsx
│   │   ├── page.tsx              # Homepage
│   │   └── about/
│   │       └── page.tsx
│   ├── (app)/                    # Main application
│   │   ├── layout.tsx            # App layout with sidebar
│   │   ├── problems/
│   │   │   ├── page.tsx          # Problem list
│   │   │   ├── loading.tsx
│   │   │   └── [slug]/
│   │   │       ├── page.tsx      # Problem workspace
│   │   │       ├── loading.tsx
│   │   │       └── actions.ts    # Server actions
│   │   ├── submissions/
│   │   │   └── page.tsx
│   │   └── dashboard/
│   │       └── page.tsx
│   ├── (auth)/                   # Auth pages
│   │   ├── layout.tsx
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── register/
│   │       └── page.tsx
│   ├── api/                      # API routes
│   │   ├── problems/
│   │   │   ├── route.ts          # GET /api/problems
│   │   │   └── [slug]/
│   │   │       └── route.ts      # GET /api/problems/:slug
│   │   ├── submissions/
│   │   │   └── route.ts
│   │   └── ai/
│   │       └── hint/
│   │           └── route.ts      # POST /api/ai/hint
│   ├── layout.tsx                # Root layout
│   ├── globals.css
│   └── not-found.tsx
├── components/                   # Reusable components
│   ├── ui/                       # Generic UI components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── select.tsx
│   │   ├── badge.tsx
│   │   └── skeleton.tsx
│   ├── layout/                   # Layout components
│   │   ├── navbar.tsx
│   │   ├── sidebar.tsx
│   │   └── footer.tsx
│   ├── problems/                 # Problem-specific components
│   │   ├── problem-card.tsx
│   │   ├── problem-table.tsx
│   │   ├── problem-filters.tsx
│   │   └── difficulty-badge.tsx
│   ├── editor/                   # Code editor components
│   │   ├── code-editor.tsx
│   │   ├── language-selector.tsx
│   │   ├── test-results.tsx
│   │   └── output-panel.tsx
│   └── ai/                       # AI-related components
│       ├── hint-button.tsx
│       ├── hint-display.tsx
│       └── hint-level-selector.tsx
├── lib/                          # Utility functions & configs
│   ├── db.ts                     # Database client (Prisma)
│   ├── auth.ts                   # Auth utilities
│   ├── ai.ts                     # AI client setup
│   └── utils.ts                  # General utilities
├── hooks/                        # Custom React hooks
│   ├── use-code-execution.ts
│   ├── use-ai-hint.ts
│   └── use-local-storage.ts
├── types/                        # TypeScript type definitions
│   ├── problem.ts
│   ├── submission.ts
│   ├── user.ts
│   └── ai.ts
└── data/                         # Static data / seeds
    └── problems/                 # Problem definitions (JSON/MDX)
        ├── two-sum.json
        └── valid-parentheses.json
```

---

## Type Definitions

### Problem Types
```typescript
// src/types/problem.ts

export type Difficulty = 'easy' | 'medium' | 'hard';
export type Language = 'python' | 'javascript' | 'typescript' | 'java';

export interface Problem {
  id: number;
  title: string;
  slug: string;
  difficulty: Difficulty;
  description: string;        // Markdown/HTML content
  constraints: string[];
  examples: Example[];
  starterCode: Record<Language, string>;
  testCases: TestCase[];
  tags: string[];
  acceptance: number;         // Acceptance rate percentage
  createdAt: Date;
}

export interface Example {
  input: string;
  output: string;
  explanation?: string;
}

export interface TestCase {
  id: number;
  input: string;
  expected: string;
  isHidden: boolean;          // Hidden test cases for final validation
}

// For list views (lighter than full Problem)
export interface ProblemSummary {
  id: number;
  title: string;
  slug: string;
  difficulty: Difficulty;
  tags: string[];
  acceptance: number;
  completed?: boolean;        // User's completion status
}
```

### Submission Types
```typescript
// src/types/submission.ts

export type SubmissionStatus =
  | 'pending'
  | 'running'
  | 'accepted'
  | 'wrong_answer'
  | 'time_limit_exceeded'
  | 'runtime_error'
  | 'compilation_error';

export interface Submission {
  id: number;
  problemId: number;
  userId: number;
  code: string;
  language: Language;
  status: SubmissionStatus;
  runtime?: number;           // milliseconds
  memory?: number;            // KB
  testResults?: TestResult[];
  error?: string;
  createdAt: Date;
}

export interface TestResult {
  testCaseId: number;
  passed: boolean;
  actual?: string;
  expected?: string;
  runtime?: number;
}
```

### AI Types
```typescript
// src/types/ai.ts

export type HintLevel = 1 | 2 | 3;

export interface HintRequest {
  problemId: number;
  code: string;
  level: HintLevel;
  previousHints?: string[];   // For context
}

export interface HintResponse {
  hint: string;
  level: HintLevel;
  tokensUsed: number;
}

// For streaming hints
export interface StreamingHint {
  content: string;
  isComplete: boolean;
}
```

---

## Component Patterns

### UI Components (Generic, Reusable)

```tsx
// src/components/ui/button.tsx
import { forwardRef } from 'react';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  isLoading?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = 'primary', size = 'md', isLoading, children, disabled, ...props }, ref) => {
    const baseStyles = 'rounded font-medium transition-colors focus:outline-none focus:ring-2';

    const variants = {
      primary: 'bg-blue-600 text-white hover:bg-blue-700',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
      ghost: 'hover:bg-gray-100',
    };

    const sizes = {
      sm: 'px-3 py-1.5 text-sm',
      md: 'px-4 py-2',
      lg: 'px-6 py-3 text-lg',
    };

    return (
      <button
        ref={ref}
        className={`${baseStyles} ${variants[variant]} ${sizes[size]} ${className}`}
        disabled={disabled || isLoading}
        {...props}
      >
        {isLoading ? 'Loading...' : children}
      </button>
    );
  }
);

Button.displayName = 'Button';
```

```tsx
// src/components/ui/badge.tsx
import { Difficulty } from '@/types/problem';

interface BadgeProps {
  difficulty: Difficulty;
}

const colors: Record<Difficulty, string> = {
  easy: 'bg-green-100 text-green-800',
  medium: 'bg-yellow-100 text-yellow-800',
  hard: 'bg-red-100 text-red-800',
};

export function DifficultyBadge({ difficulty }: BadgeProps) {
  return (
    <span className={`px-2 py-1 rounded text-sm font-medium capitalize ${colors[difficulty]}`}>
      {difficulty}
    </span>
  );
}
```

### Feature Components

```tsx
// src/components/problems/problem-card.tsx
// Server Component - no interactivity needed

import Link from 'next/link';
import { DifficultyBadge } from '@/components/ui/badge';
import { ProblemSummary } from '@/types/problem';

interface ProblemCardProps {
  problem: ProblemSummary;
}

export function ProblemCard({ problem }: ProblemCardProps) {
  return (
    <Link
      href={`/problems/${problem.slug}`}
      className="block p-4 border rounded-lg hover:border-blue-500 transition-colors"
    >
      <div className="flex items-center justify-between">
        <h3 className="font-medium">{problem.title}</h3>
        <DifficultyBadge difficulty={problem.difficulty} />
      </div>

      <div className="mt-2 flex gap-2">
        {problem.tags.slice(0, 3).map(tag => (
          <span key={tag} className="text-xs text-gray-500">
            #{tag}
          </span>
        ))}
      </div>

      <div className="mt-2 text-sm text-gray-500">
        {problem.acceptance.toFixed(1)}% acceptance
      </div>
    </Link>
  );
}
```

```tsx
// src/components/problems/problem-filters.tsx
'use client';

import { useRouter, useSearchParams } from 'next/navigation';
import { Select } from '@/components/ui/select';

const difficulties = ['all', 'easy', 'medium', 'hard'] as const;
const tags = ['array', 'string', 'hash-table', 'dynamic-programming', 'tree', 'graph'];

export function ProblemFilters() {
  const router = useRouter();
  const searchParams = useSearchParams();

  function updateFilter(key: string, value: string) {
    const params = new URLSearchParams(searchParams.toString());

    if (value === 'all' || !value) {
      params.delete(key);
    } else {
      params.set(key, value);
    }

    router.push(`/problems?${params.toString()}`);
  }

  return (
    <div className="flex gap-4 mb-6">
      <Select
        value={searchParams.get('difficulty') ?? 'all'}
        onChange={(e) => updateFilter('difficulty', e.target.value)}
      >
        {difficulties.map(d => (
          <option key={d} value={d}>
            {d === 'all' ? 'All Difficulties' : d}
          </option>
        ))}
      </Select>

      <Select
        value={searchParams.get('tag') ?? ''}
        onChange={(e) => updateFilter('tag', e.target.value)}
      >
        <option value="">All Tags</option>
        {tags.map(tag => (
          <option key={tag} value={tag}>{tag}</option>
        ))}
      </Select>
    </div>
  );
}
```

---

## Custom Hooks

```typescript
// src/hooks/use-ai-hint.ts
'use client';

import { useState, useCallback } from 'react';
import { HintLevel, HintResponse } from '@/types/ai';

interface UseAIHintOptions {
  problemId: number;
}

export function useAIHint({ problemId }: UseAIHintOptions) {
  const [hint, setHint] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [hintsUsed, setHintsUsed] = useState(0);

  const requestHint = useCallback(async (code: string, level: HintLevel = 1) => {
    setIsLoading(true);
    setError(null);

    try {
      const response = await fetch('/api/ai/hint', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ problemId, code, level }),
      });

      if (!response.ok) {
        throw new Error('Failed to get hint');
      }

      const data: HintResponse = await response.json();
      setHint(data.hint);
      setHintsUsed(prev => prev + 1);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error');
    } finally {
      setIsLoading(false);
    }
  }, [problemId]);

  const clearHint = useCallback(() => {
    setHint(null);
  }, []);

  return {
    hint,
    isLoading,
    error,
    hintsUsed,
    requestHint,
    clearHint,
  };
}
```

```typescript
// src/hooks/use-code-execution.ts
'use client';

import { useState, useCallback } from 'react';
import { Language } from '@/types/problem';
import { TestResult } from '@/types/submission';

interface UseCodeExecutionOptions {
  problemId: number;
}

export function useCodeExecution({ problemId }: UseCodeExecutionOptions) {
  const [isRunning, setIsRunning] = useState(false);
  const [results, setResults] = useState<TestResult[] | null>(null);
  const [error, setError] = useState<string | null>(null);

  const runCode = useCallback(async (code: string, language: Language) => {
    setIsRunning(true);
    setError(null);
    setResults(null);

    try {
      const response = await fetch('/api/execute', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ problemId, code, language }),
      });

      const data = await response.json();

      if (!response.ok) {
        throw new Error(data.error || 'Execution failed');
      }

      setResults(data.results);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error');
    } finally {
      setIsRunning(false);
    }
  }, [problemId]);

  return {
    isRunning,
    results,
    error,
    runCode,
  };
}
```

---

## Utility Functions

```typescript
// src/lib/utils.ts

import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

// Merge Tailwind classes intelligently
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Format date for display
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
  }).format(date);
}

// Format runtime
export function formatRuntime(ms: number): string {
  if (ms < 1000) return `${ms}ms`;
  return `${(ms / 1000).toFixed(2)}s`;
}

// Format memory
export function formatMemory(kb: number): string {
  if (kb < 1024) return `${kb} KB`;
  return `${(kb / 1024).toFixed(2)} MB`;
}

// Slugify string
export function slugify(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/(^-|-$)/g, '');
}
```

---

## Server Actions

```typescript
// src/app/(app)/problems/[slug]/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { db } from '@/lib/db';
import { Language } from '@/types/problem';

interface SubmitSolutionInput {
  problemId: number;
  code: string;
  language: Language;
}

export async function submitSolution(input: SubmitSolutionInput) {
  // Get current user (implement your auth)
  const userId = await getCurrentUserId();

  if (!userId) {
    throw new Error('Unauthorized');
  }

  // Create submission
  const submission = await db.submission.create({
    data: {
      problemId: input.problemId,
      userId,
      code: input.code,
      language: input.language,
      status: 'pending',
    },
  });

  // Queue for execution (implement your execution service)
  await queueForExecution(submission.id);

  // Revalidate the submissions page
  revalidatePath('/submissions');

  return { submissionId: submission.id };
}

export async function markProblemComplete(problemId: number) {
  const userId = await getCurrentUserId();

  if (!userId) {
    throw new Error('Unauthorized');
  }

  await db.userProgress.upsert({
    where: {
      userId_problemId: { userId, problemId },
    },
    create: {
      userId,
      problemId,
      completed: true,
      completedAt: new Date(),
    },
    update: {
      completed: true,
      completedAt: new Date(),
    },
  });

  revalidatePath('/problems');
  revalidatePath('/dashboard');
}
```

---

## Database Schema (Prisma Example)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id          Int           @id @default(autoincrement())
  email       String        @unique
  name        String
  avatar      String?
  createdAt   DateTime      @default(now())
  submissions Submission[]
  progress    UserProgress[]
}

model Problem {
  id           Int           @id @default(autoincrement())
  title        String
  slug         String        @unique
  difficulty   Difficulty
  description  String        @db.Text
  constraints  String[]
  starterCode  Json          // { python: "...", javascript: "..." }
  createdAt    DateTime      @default(now())
  testCases    TestCase[]
  tags         ProblemTag[]
  submissions  Submission[]
  progress     UserProgress[]
}

model TestCase {
  id        Int     @id @default(autoincrement())
  problemId Int
  problem   Problem @relation(fields: [problemId], references: [id])
  input     String  @db.Text
  expected  String  @db.Text
  isHidden  Boolean @default(false)
}

model Tag {
  id       Int          @id @default(autoincrement())
  name     String       @unique
  problems ProblemTag[]
}

model ProblemTag {
  problemId Int
  tagId     Int
  problem   Problem @relation(fields: [problemId], references: [id])
  tag       Tag     @relation(fields: [tagId], references: [id])

  @@id([problemId, tagId])
}

model Submission {
  id        Int              @id @default(autoincrement())
  problemId Int
  userId    Int
  code      String           @db.Text
  language  Language
  status    SubmissionStatus
  runtime   Int?
  memory    Int?
  error     String?          @db.Text
  createdAt DateTime         @default(now())
  problem   Problem          @relation(fields: [problemId], references: [id])
  user      User             @relation(fields: [userId], references: [id])
}

model UserProgress {
  userId      Int
  problemId   Int
  completed   Boolean  @default(false)
  completedAt DateTime?
  user        User     @relation(fields: [userId], references: [id])
  problem     Problem  @relation(fields: [problemId], references: [id])

  @@id([userId, problemId])
}

enum Difficulty {
  easy
  medium
  hard
}

enum Language {
  python
  javascript
  typescript
  java
}

enum SubmissionStatus {
  pending
  running
  accepted
  wrong_answer
  time_limit_exceeded
  runtime_error
  compilation_error
}
```

---

## Import Aliases

Your `tsconfig.json` should have path aliases configured:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

This allows clean imports:
```typescript
// Instead of
import { Button } from '../../../components/ui/button';

// Use
import { Button } from '@/components/ui/button';
```

---

## What's Next?

Time to add the AI magic to your platform:

[Module 6: AI Integration Guide](./06-AI-INTEGRATION.md) →
