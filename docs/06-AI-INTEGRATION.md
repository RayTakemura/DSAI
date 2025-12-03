# Module 6: AI Integration Guide

> Adding AI-powered hints to your LeetCode clone

## Overview

The AI hint system will:
1. Analyze the user's code and the problem
2. Provide progressive hints (Level 1 → 2 → 3)
3. Stream responses for better UX
4. Rate limit to prevent abuse

---

## Setup: Vercel AI SDK

The Vercel AI SDK makes AI integration easy with Next.js.

### Installation

```bash
npm install ai @ai-sdk/openai
# or for Anthropic Claude
npm install ai @ai-sdk/anthropic
```

### Environment Variables

```env
# .env.local
OPENAI_API_KEY=sk-...
# or
ANTHROPIC_API_KEY=sk-ant-...
```

---

## Basic AI Route Handler

```typescript
// src/app/api/ai/hint/route.ts
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';
import { NextResponse } from 'next/server';

interface HintRequest {
  problemId: number;
  code: string;
  level: 1 | 2 | 3;
}

export async function POST(request: Request) {
  try {
    const body: HintRequest = await request.json();
    const { problemId, code, level } = body;

    // Get problem details
    const problem = await getProblem(problemId);

    if (!problem) {
      return NextResponse.json(
        { error: 'Problem not found' },
        { status: 404 }
      );
    }

    // Build prompt based on hint level
    const prompt = buildHintPrompt(problem, code, level);

    // Generate hint
    const { text } = await generateText({
      model: openai('gpt-4o-mini'),
      prompt,
      maxTokens: getMaxTokensForLevel(level),
    });

    return NextResponse.json({
      hint: text,
      level,
    });
  } catch (error) {
    console.error('AI hint error:', error);
    return NextResponse.json(
      { error: 'Failed to generate hint' },
      { status: 500 }
    );
  }
}

function getMaxTokensForLevel(level: 1 | 2 | 3): number {
  switch (level) {
    case 1: return 100;  // Brief nudge
    case 2: return 250;  // More detailed
    case 3: return 500;  // Comprehensive
  }
}
```

---

## Prompt Engineering for Hints

```typescript
// src/lib/ai/prompts.ts
import { Problem } from '@/types/problem';

export function buildHintPrompt(
  problem: Problem,
  userCode: string,
  level: 1 | 2 | 3
): string {
  const baseContext = `
You are a helpful coding tutor helping a student solve a LeetCode-style problem.

PROBLEM: ${problem.title}
DIFFICULTY: ${problem.difficulty}
DESCRIPTION: ${problem.description}

STUDENT'S CURRENT CODE:
\`\`\`
${userCode || '// No code written yet'}
\`\`\`
`;

  switch (level) {
    case 1:
      return `${baseContext}
INSTRUCTIONS:
- Give a BRIEF hint (1-2 sentences) to nudge them in the right direction
- Do NOT mention specific data structures or algorithms by name
- Focus on helping them think about the problem differently
- Do NOT provide any code
- Be encouraging

Example good hint: "Think about what information you need to remember as you go through the array."
Example bad hint: "Use a hash map to store the values." (too specific)
`;

    case 2:
      return `${baseContext}
INSTRUCTIONS:
- Give a MEDIUM hint (2-4 sentences)
- You MAY mention the general approach or data structure category
- Explain WHY this approach might help
- Do NOT provide code snippets
- Guide their thinking process

Example: "Consider using a data structure that allows O(1) lookups. As you iterate through the array, what would be useful to quickly check?"
`;

    case 3:
      return `${baseContext}
INSTRUCTIONS:
- Give a DETAILED hint
- You MAY mention specific algorithm names and data structures
- Explain the step-by-step approach
- You MAY include pseudocode (but not actual code)
- Help them understand the time/space complexity

Be thorough but still educational - the goal is learning, not just getting the answer.
`;
  }
}
```

---

## Streaming Responses

For a better UX, stream the AI response:

```typescript
// src/app/api/ai/hint/stream/route.ts
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(request: Request) {
  const { problemId, code, level } = await request.json();

  const problem = await getProblem(problemId);
  const prompt = buildHintPrompt(problem, code, level);

  const result = streamText({
    model: openai('gpt-4o-mini'),
    prompt,
    maxTokens: getMaxTokensForLevel(level),
  });

  // Return streaming response
  return result.toDataStreamResponse();
}
```

### Client-Side Streaming Hook

```typescript
// src/hooks/use-streaming-hint.ts
'use client';

import { useState, useCallback } from 'react';
import { useCompletion } from 'ai/react';

interface UseStreamingHintOptions {
  problemId: number;
}

export function useStreamingHint({ problemId }: UseStreamingHintOptions) {
  const [level, setLevel] = useState<1 | 2 | 3>(1);

  const {
    completion: hint,
    isLoading,
    error,
    complete,
    stop,
  } = useCompletion({
    api: '/api/ai/hint/stream',
  });

  const requestHint = useCallback(async (code: string, hintLevel: 1 | 2 | 3 = 1) => {
    setLevel(hintLevel);
    await complete('', {
      body: {
        problemId,
        code,
        level: hintLevel,
      },
    });
  }, [problemId, complete]);

  return {
    hint,
    level,
    isLoading,
    error,
    requestHint,
    stop,
  };
}
```

### Streaming UI Component

```tsx
// src/components/ai/streaming-hint.tsx
'use client';

import { useStreamingHint } from '@/hooks/use-streaming-hint';
import { Button } from '@/components/ui/button';

interface StreamingHintProps {
  problemId: number;
  code: string;
}

export function StreamingHint({ problemId, code }: StreamingHintProps) {
  const { hint, level, isLoading, requestHint, stop } = useStreamingHint({
    problemId,
  });

  return (
    <div className="space-y-4">
      <div className="flex gap-2">
        <Button
          size="sm"
          variant={level === 1 ? 'primary' : 'secondary'}
          onClick={() => requestHint(code, 1)}
          disabled={isLoading}
        >
          Hint 1 (Nudge)
        </Button>
        <Button
          size="sm"
          variant={level === 2 ? 'primary' : 'secondary'}
          onClick={() => requestHint(code, 2)}
          disabled={isLoading}
        >
          Hint 2 (Guide)
        </Button>
        <Button
          size="sm"
          variant={level === 3 ? 'primary' : 'secondary'}
          onClick={() => requestHint(code, 3)}
          disabled={isLoading}
        >
          Hint 3 (Detailed)
        </Button>

        {isLoading && (
          <Button size="sm" variant="ghost" onClick={stop}>
            Stop
          </Button>
        )}
      </div>

      {hint && (
        <div className="p-4 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
          <div className="text-sm text-blue-600 dark:text-blue-400 mb-2">
            Level {level} Hint
          </div>
          <div className="prose prose-sm dark:prose-invert">
            {hint}
            {isLoading && <span className="animate-pulse">|</span>}
          </div>
        </div>
      )}
    </div>
  );
}
```

---

## Rate Limiting

Prevent abuse with rate limiting:

```typescript
// src/lib/rate-limit.ts
import { LRUCache } from 'lru-cache';

type RateLimitOptions = {
  interval: number;   // Time window in ms
  uniqueTokenPerInterval: number;
};

export function rateLimit(options: RateLimitOptions) {
  const tokenCache = new LRUCache<string, number[]>({
    max: options.uniqueTokenPerInterval,
    ttl: options.interval,
  });

  return {
    check: (limit: number, token: string): Promise<void> => {
      return new Promise((resolve, reject) => {
        const tokenCount = tokenCache.get(token) ?? [0];
        const currentUsage = tokenCount[0];

        if (currentUsage >= limit) {
          reject(new Error('Rate limit exceeded'));
          return;
        }

        tokenCache.set(token, [currentUsage + 1]);
        resolve();
      });
    },
  };
}

// Create rate limiter instance
export const hintRateLimiter = rateLimit({
  interval: 60 * 1000, // 1 minute
  uniqueTokenPerInterval: 500, // Max users per interval
});
```

### Apply Rate Limiting

```typescript
// src/app/api/ai/hint/route.ts
import { hintRateLimiter } from '@/lib/rate-limit';
import { headers } from 'next/headers';

export async function POST(request: Request) {
  // Get user identifier (IP or user ID)
  const headersList = await headers();
  const ip = headersList.get('x-forwarded-for') ?? 'anonymous';

  // Check rate limit (10 hints per minute)
  try {
    await hintRateLimiter.check(10, ip);
  } catch {
    return NextResponse.json(
      { error: 'Too many requests. Please wait a moment.' },
      { status: 429 }
    );
  }

  // ... rest of the handler
}
```

---

## Using Anthropic Claude Instead

```typescript
// src/app/api/ai/hint/route.ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

export async function POST(request: Request) {
  const { problemId, code, level } = await request.json();

  const problem = await getProblem(problemId);
  const prompt = buildHintPrompt(problem, code, level);

  const { text } = await generateText({
    model: anthropic('claude-3-5-sonnet-20241022'),
    prompt,
    maxTokens: getMaxTokensForLevel(level),
  });

  return NextResponse.json({ hint: text, level });
}
```

---

## Context-Aware Hints

Track previous hints to avoid repetition:

```typescript
// src/app/api/ai/hint/route.ts
import { generateText } from 'ai';

interface HintRequest {
  problemId: number;
  code: string;
  level: 1 | 2 | 3;
  previousHints?: string[];
}

export async function POST(request: Request) {
  const body: HintRequest = await request.json();
  const { problemId, code, level, previousHints = [] } = body;

  const problem = await getProblem(problemId);

  const prompt = buildContextAwarePrompt(problem, code, level, previousHints);

  const { text } = await generateText({
    model: openai('gpt-4o-mini'),
    prompt,
  });

  return NextResponse.json({ hint: text, level });
}

function buildContextAwarePrompt(
  problem: Problem,
  code: string,
  level: 1 | 2 | 3,
  previousHints: string[]
): string {
  let prompt = buildHintPrompt(problem, code, level);

  if (previousHints.length > 0) {
    prompt += `

PREVIOUS HINTS GIVEN (do not repeat these):
${previousHints.map((h, i) => `${i + 1}. ${h}`).join('\n')}

Provide a NEW hint that builds upon but does not repeat the previous hints.
`;
  }

  return prompt;
}
```

### Client-Side: Track Hint History

```typescript
// src/hooks/use-ai-hint-with-history.ts
'use client';

import { useState, useCallback } from 'react';

export function useAIHintWithHistory({ problemId }: { problemId: number }) {
  const [hints, setHints] = useState<Array<{ level: number; text: string }>>([]);
  const [isLoading, setIsLoading] = useState(false);

  const requestHint = useCallback(async (code: string, level: 1 | 2 | 3) => {
    setIsLoading(true);

    try {
      const response = await fetch('/api/ai/hint', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          problemId,
          code,
          level,
          previousHints: hints.map(h => h.text),
        }),
      });

      const data = await response.json();

      setHints(prev => [...prev, { level, text: data.hint }]);
    } finally {
      setIsLoading(false);
    }
  }, [problemId, hints]);

  const clearHints = useCallback(() => {
    setHints([]);
  }, []);

  return {
    hints,
    latestHint: hints[hints.length - 1],
    isLoading,
    requestHint,
    clearHints,
  };
}
```

---

## Code Analysis Hints

Analyze user's code to provide targeted feedback:

```typescript
// src/lib/ai/code-analysis.ts
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const CodeAnalysisSchema = z.object({
  hasCorrectApproach: z.boolean(),
  issues: z.array(z.object({
    type: z.enum(['logic', 'syntax', 'efficiency', 'edge_case']),
    description: z.string(),
    line: z.number().optional(),
  })),
  suggestion: z.string(),
});

export async function analyzeUserCode(
  problem: Problem,
  code: string
) {
  const { object } = await generateObject({
    model: openai('gpt-4o-mini'),
    schema: CodeAnalysisSchema,
    prompt: `
Analyze this code for the problem "${problem.title}":

Problem: ${problem.description}

User's Code:
\`\`\`
${code}
\`\`\`

Analyze:
1. Is the general approach correct?
2. What issues exist (if any)?
3. What's ONE suggestion to improve?
`,
  });

  return object;
}
```

---

## Full Integration Example

```tsx
// src/app/(app)/problems/[slug]/page.tsx
import { Suspense } from 'react';
import { notFound } from 'next/navigation';
import { db } from '@/lib/db';
import { ProblemDescription } from '@/components/problems/problem-description';
import { CodeWorkspace } from '@/components/editor/code-workspace';

interface PageProps {
  params: Promise<{ slug: string }>;
}

export default async function ProblemPage({ params }: PageProps) {
  const { slug } = await params;

  const problem = await db.problem.findUnique({
    where: { slug },
    include: {
      testCases: { where: { isHidden: false } },
      tags: { include: { tag: true } },
    },
  });

  if (!problem) notFound();

  return (
    <div className="grid grid-cols-2 h-[calc(100vh-64px)]">
      <div className="overflow-auto border-r">
        <ProblemDescription problem={problem} />
      </div>

      <div className="overflow-hidden">
        <Suspense fallback={<EditorSkeleton />}>
          <CodeWorkspace
            problemId={problem.id}
            starterCode={problem.starterCode as Record<string, string>}
            testCases={problem.testCases}
          />
        </Suspense>
      </div>
    </div>
  );
}
```

```tsx
// src/components/editor/code-workspace.tsx
'use client';

import { useState } from 'react';
import { Editor } from '@monaco-editor/react';
import { useAIHintWithHistory } from '@/hooks/use-ai-hint-with-history';
import { useCodeExecution } from '@/hooks/use-code-execution';
import { StreamingHint } from '@/components/ai/streaming-hint';
import { TestResults } from '@/components/editor/test-results';
import { Button } from '@/components/ui/button';
import { Language, TestCase } from '@/types/problem';

interface CodeWorkspaceProps {
  problemId: number;
  starterCode: Record<string, string>;
  testCases: TestCase[];
}

export function CodeWorkspace({
  problemId,
  starterCode,
  testCases,
}: CodeWorkspaceProps) {
  const [language, setLanguage] = useState<Language>('python');
  const [code, setCode] = useState(starterCode.python ?? '');
  const [showHints, setShowHints] = useState(false);

  const { isRunning, results, error, runCode } = useCodeExecution({ problemId });

  function handleLanguageChange(newLang: Language) {
    setLanguage(newLang);
    setCode(starterCode[newLang] ?? '');
  }

  return (
    <div className="flex flex-col h-full">
      {/* Toolbar */}
      <div className="flex items-center justify-between p-2 border-b">
        <select
          value={language}
          onChange={(e) => handleLanguageChange(e.target.value as Language)}
          className="border rounded px-2 py-1"
        >
          <option value="python">Python</option>
          <option value="javascript">JavaScript</option>
          <option value="typescript">TypeScript</option>
        </select>

        <div className="flex gap-2">
          <Button
            variant="secondary"
            onClick={() => setShowHints(!showHints)}
          >
            {showHints ? 'Hide Hints' : 'Get AI Hint'}
          </Button>
          <Button
            onClick={() => runCode(code, language)}
            isLoading={isRunning}
          >
            Run Code
          </Button>
        </div>
      </div>

      {/* AI Hints Panel */}
      {showHints && (
        <div className="p-4 border-b bg-gray-50 dark:bg-gray-900">
          <StreamingHint problemId={problemId} code={code} />
        </div>
      )}

      {/* Code Editor */}
      <div className="flex-1">
        <Editor
          height="100%"
          language={language}
          value={code}
          onChange={(value) => setCode(value ?? '')}
          theme="vs-dark"
          options={{
            minimap: { enabled: false },
            fontSize: 14,
            padding: { top: 16 },
          }}
        />
      </div>

      {/* Results Panel */}
      {(results || error) && (
        <div className="h-48 border-t overflow-auto">
          <TestResults
            results={results}
            error={error}
            testCases={testCases}
          />
        </div>
      )}
    </div>
  );
}
```

---

## Cost Management

### Track Token Usage

```typescript
// In your hint handler
const { text, usage } = await generateText({
  model: openai('gpt-4o-mini'),
  prompt,
});

// Log or store usage
console.log(`Tokens used: ${usage.totalTokens}`);

// Optionally store in database for billing
await db.aiUsage.create({
  data: {
    userId,
    problemId,
    tokensUsed: usage.totalTokens,
    model: 'gpt-4o-mini',
  },
});
```

### Cost Estimation

| Model | Input ($/1M) | Output ($/1M) | Hint Cost (est.) |
|-------|--------------|---------------|------------------|
| gpt-4o-mini | $0.15 | $0.60 | ~$0.0003 |
| gpt-4o | $2.50 | $10.00 | ~$0.005 |
| claude-3-5-sonnet | $3.00 | $15.00 | ~$0.006 |
| claude-3-5-haiku | $0.80 | $4.00 | ~$0.002 |

**Tip**: Start with `gpt-4o-mini` or `claude-3-5-haiku` for cost efficiency.

---

## Next Steps

You now have the knowledge to build your AI-powered LeetCode clone! Here's a suggested implementation order:

1. **Set up the database** with Prisma
2. **Create the problem list page** with filters
3. **Build the problem workspace** with code editor
4. **Add code execution** (consider a sandboxed environment)
5. **Integrate AI hints** using this guide
6. **Add authentication** for user tracking
7. **Implement submissions** and progress tracking

Good luck with DSAI!

---

## Resources

- [Vercel AI SDK Docs](https://sdk.vercel.ai/docs)
- [OpenAI API Reference](https://platform.openai.com/docs)
- [Anthropic API Reference](https://docs.anthropic.com)
- [Monaco Editor for React](https://github.com/suren-atoyan/monaco-react)
- [Next.js App Router Docs](https://nextjs.org/docs/app)
