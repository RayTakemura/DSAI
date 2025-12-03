# DSAI Learning Path

> A guided learning path for Laravel + Vue developers transitioning to Next.js with TypeScript and Turbopack

## Your Background

You're coming from:
- **Laravel** - PHP backend framework with MVC pattern
- **Vue.js** - Frontend framework with SFCs (Single File Components)
- **PrimeVue** - UI component library
- **JavaScript** - No TypeScript experience

## What You're Building

**DSAI** - A LeetCode/NeetCode clone with AI-powered hints to help users learn data structures and algorithms.

---

## Learning Modules

### Module 1: [Laravel to Next.js Concepts](./01-LARAVEL-TO-NEXTJS.md)
Map your Laravel knowledge to Next.js equivalents:
- Routes → App Router
- Blade/Vue → React Components
- Controllers → Route Handlers & Server Actions
- Middleware → Next.js Middleware
- Eloquent → Prisma/Drizzle (later)

### Module 2: [TypeScript for JavaScript Developers](./02-TYPESCRIPT-FUNDAMENTALS.md)
Learn TypeScript essentials without the bloat:
- Type annotations & inference
- Interfaces vs Types
- Generics (the scary part made simple)
- React + TypeScript patterns

### Module 3: [Next.js App Router Deep Dive](./03-APP-ROUTER.md)
Master the new App Router paradigm:
- File-based routing
- Layouts, Templates, Loading states
- Route Groups & Dynamic Routes
- Parallel & Intercepting Routes

### Module 4: [Server vs Client Components](./04-SERVER-CLIENT-COMPONENTS.md)
The biggest mental shift from Vue:
- When to use each
- Data fetching patterns
- The "use client" boundary
- Composition patterns

### Module 5: [Project Architecture for DSAI](./05-PROJECT-ARCHITECTURE.md)
Recommended structure for your LeetCode clone:
- Folder organization
- Component patterns
- State management
- API design

### Module 6: [AI Integration Guide](./06-AI-INTEGRATION.md)
Adding AI-powered hints to your platform:
- Vercel AI SDK
- Streaming responses
- Prompt engineering for hints
- Rate limiting & safety

---

## Quick Reference: Laravel → Next.js

| Laravel | Next.js |
|---------|---------|
| `routes/web.php` | `src/app/**/page.tsx` |
| `routes/api.php` | `src/app/api/**/route.ts` |
| Blade templates | React Components (`.tsx`) |
| `@extends('layout')` | `layout.tsx` (automatic) |
| `@include('partial')` | Import & use components |
| Controllers | Route Handlers / Server Actions |
| Middleware | `middleware.ts` |
| `.env` | `.env.local` |
| `php artisan serve` | `npm run dev` (Turbopack) |
| `php artisan make:*` | Create files manually |

---

## Quick Reference: Vue → React

| Vue | React (Next.js) |
|-----|-----------------|
| `<template>` | `return (...)` in function |
| `<script setup>` | Function body before return |
| `<style scoped>` | Tailwind classes / CSS Modules |
| `ref()` / `reactive()` | `useState()` |
| `computed()` | `useMemo()` |
| `watch()` | `useEffect()` |
| `onMounted()` | `useEffect(() => {}, [])` |
| `v-if` | `{condition && <Comp />}` |
| `v-for` | `{items.map(item => <Comp />)}` |
| `v-model` | `value` + `onChange` |
| `$emit()` | Pass callback props |
| `provide/inject` | React Context |
| Props with `defineProps` | Props as function params |

---

## Development Workflow

### Starting the Dev Server (Turbopack)
```bash
npm run dev
```
Turbopack is the default bundler in Next.js 15+. It's significantly faster than Webpack for development.

### File Changes
- Save a file → Instant hot reload (faster than Vite!)
- No need to restart the server for most changes

### Building for Production
```bash
npm run build  # Creates optimized production build
npm run start  # Runs production server
```

---

## Recommended Learning Order

1. **Day 1-2**: Read Module 1 & 2 (concepts + TypeScript basics)
2. **Day 3-4**: Read Module 3 & 4 (App Router + Components)
3. **Day 5+**: Start building with Module 5 architecture
4. **When ready**: Add AI features with Module 6

---

## Next Steps

Start with [Module 1: Laravel to Next.js Concepts](./01-LARAVEL-TO-NEXTJS.md) →
