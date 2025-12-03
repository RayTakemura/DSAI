# Module 1: Laravel to Next.js Concepts

> Mapping your Laravel knowledge to Next.js equivalents

## The Mental Model Shift

### Laravel: Request/Response Cycle
```
Request → Routes → Middleware → Controller → View → Response
```

### Next.js: Component Tree
```
Request → Middleware → Layout → Page Component → Response
```

The biggest difference: **In Next.js, your "views" (components) can also be your "controllers"**. Server Components can fetch data directly without a separate controller layer.

---

## Routing

### Laravel
```php
// routes/web.php
Route::get('/', [HomeController::class, 'index']);
Route::get('/problems', [ProblemController::class, 'index']);
Route::get('/problems/{slug}', [ProblemController::class, 'show']);
Route::post('/problems/{slug}/submit', [SubmissionController::class, 'store']);
```

### Next.js App Router
```
src/app/
├── page.tsx                      # GET /
├── problems/
│   ├── page.tsx                  # GET /problems
│   └── [slug]/
│       ├── page.tsx              # GET /problems/two-sum
│       └── submit/
│           └── route.ts          # POST /problems/two-sum/submit
```

**Key insight**: The folder structure IS your routing. No route files needed.

### Dynamic Routes

```tsx
// src/app/problems/[slug]/page.tsx

// The params are automatically passed to your component
export default async function ProblemPage({
  params
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params;
  // slug = "two-sum" when visiting /problems/two-sum

  return <div>Problem: {slug}</div>;
}
```

**Laravel equivalent**:
```php
// ProblemController.php
public function show(string $slug) {
    return view('problems.show', ['slug' => $slug]);
}
```

---

## Controllers → Route Handlers & Server Actions

### API Routes (like Laravel API controllers)

```tsx
// src/app/api/problems/route.ts
import { NextResponse } from 'next/server';

// GET /api/problems
export async function GET() {
  const problems = await db.problem.findMany();
  return NextResponse.json(problems);
}

// POST /api/problems
export async function POST(request: Request) {
  const body = await request.json();
  const problem = await db.problem.create({ data: body });
  return NextResponse.json(problem, { status: 201 });
}
```

**Laravel equivalent**:
```php
// ProblemController.php
public function index() {
    return Problem::all();
}

public function store(Request $request) {
    return Problem::create($request->validated());
}
```

### Server Actions (Laravel's form handling, but better)

```tsx
// src/app/problems/[slug]/actions.ts
'use server';

export async function submitSolution(formData: FormData) {
  const code = formData.get('code') as string;
  const problemId = formData.get('problemId') as string;

  // Validate, save to DB, run tests...
  const result = await evaluateSolution(problemId, code);

  return { success: true, result };
}
```

```tsx
// src/app/problems/[slug]/page.tsx
import { submitSolution } from './actions';

export default function ProblemPage() {
  return (
    <form action={submitSolution}>
      <input type="hidden" name="problemId" value="123" />
      <textarea name="code" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**No API route needed!** Server Actions run on the server, called directly from forms.

---

## Blade/Vue → React Components

### Blade Template
```blade
{{-- resources/views/problems/show.blade.php --}}
@extends('layouts.app')

@section('content')
<div class="container">
    <h1>{{ $problem->title }}</h1>
    <div class="description">
        {!! $problem->description !!}
    </div>
    @if($problem->difficulty === 'hard')
        <span class="badge badge-danger">Hard</span>
    @endif
</div>
@endsection
```

### Vue Component
```vue
<template>
  <div class="container">
    <h1>{{ problem.title }}</h1>
    <div class="description" v-html="problem.description" />
    <span v-if="problem.difficulty === 'hard'" class="badge badge-danger">
      Hard
    </span>
  </div>
</template>

<script setup>
defineProps(['problem']);
</script>
```

### React Component (Next.js)
```tsx
// src/app/problems/[slug]/page.tsx

interface Problem {
  title: string;
  description: string;
  difficulty: 'easy' | 'medium' | 'hard';
}

export default async function ProblemPage({
  params
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params;
  const problem: Problem = await fetchProblem(slug);

  return (
    <div className="container">
      <h1>{problem.title}</h1>
      <div
        className="description"
        dangerouslySetInnerHTML={{ __html: problem.description }}
      />
      {problem.difficulty === 'hard' && (
        <span className="badge badge-danger">Hard</span>
      )}
    </div>
  );
}
```

### Key Differences

| Blade/Vue | React |
|-----------|-------|
| `{{ $var }}` / `{{ var }}` | `{variable}` |
| `{!! $html !!}` / `v-html` | `dangerouslySetInnerHTML` |
| `@if` / `v-if` | `{condition && <Element />}` |
| `@foreach` / `v-for` | `{items.map(item => <Element />)}` |
| `@extends` | Automatic via `layout.tsx` |
| `@include` | Import and use component |

---

## Layouts

### Laravel (Blade)
```blade
{{-- layouts/app.blade.php --}}
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'DSAI')</title>
</head>
<body>
    @include('partials.navbar')
    <main>
        @yield('content')
    </main>
    @include('partials.footer')
</body>
</html>
```

### Next.js
```tsx
// src/app/layout.tsx
import { Navbar } from '@/components/navbar';
import { Footer } from '@/components/footer';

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
        <Footer />
      </body>
    </html>
  );
}
```

**Nested layouts are automatic!**

```
src/app/
├── layout.tsx              # Root layout (applies to ALL pages)
├── page.tsx
└── problems/
    ├── layout.tsx          # Problems layout (wraps all /problems/* pages)
    └── [slug]/
        └── page.tsx        # Gets BOTH layouts automatically
```

---

## Middleware

### Laravel
```php
// app/Http/Middleware/EnsureUserIsAuthenticated.php
class EnsureUserIsAuthenticated
{
    public function handle(Request $request, Closure $next)
    {
        if (!Auth::check()) {
            return redirect('/login');
        }
        return $next($request);
    }
}

// Applied in routes/web.php
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});
```

### Next.js
```tsx
// src/middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('token');

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

// Configure which routes use this middleware
export const config = {
  matcher: ['/dashboard/:path*', '/profile/:path*'],
};
```

---

## Environment Variables

### Laravel
```env
# .env
APP_NAME=DSAI
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
OPENAI_API_KEY=sk-...
```

```php
// Usage
$appName = env('APP_NAME');
$dbHost = config('database.connections.mysql.host');
```

### Next.js
```env
# .env.local (git-ignored)
DATABASE_URL=postgresql://...
OPENAI_API_KEY=sk-...

# Public variables (exposed to browser) - prefix with NEXT_PUBLIC_
NEXT_PUBLIC_APP_NAME=DSAI
```

```tsx
// Server-side only
const apiKey = process.env.OPENAI_API_KEY;

// Available in browser (because of NEXT_PUBLIC_ prefix)
const appName = process.env.NEXT_PUBLIC_APP_NAME;
```

**Important**: Variables without `NEXT_PUBLIC_` are ONLY available on the server. This is a security feature!

---

## Data Fetching

### Laravel
```php
// Controller fetches data, passes to view
class ProblemController extends Controller
{
    public function index()
    {
        $problems = Problem::with('tags')->paginate(20);
        return view('problems.index', compact('problems'));
    }
}
```

### Next.js (Server Component)
```tsx
// The component IS the controller - it can fetch data directly
// src/app/problems/page.tsx

async function getProblems() {
  const res = await fetch('https://api.example.com/problems', {
    next: { revalidate: 3600 }, // Cache for 1 hour
  });
  return res.json();
}

export default async function ProblemsPage() {
  const problems = await getProblems(); // Runs on SERVER

  return (
    <div>
      {problems.map(problem => (
        <ProblemCard key={problem.id} problem={problem} />
      ))}
    </div>
  );
}
```

**The magic**: This `async` component runs on the server. The HTML is sent to the client. No loading spinners needed for initial data!

---

## What's Next?

Now that you understand the concept mapping, let's learn TypeScript:

[Module 2: TypeScript Fundamentals](./02-TYPESCRIPT-FUNDAMENTALS.md) →
