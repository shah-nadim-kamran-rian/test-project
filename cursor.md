# Cursor Project Guide

Instructions for AI assistants working in this project.

## Project Overview

A Node.js web application built with TypeScript and Next.js.

## Tech Stack

- **Runtime:** Node.js
- **Language:** TypeScript (strict mode)
- **Framework:** Next.js (App Router)
- **Package manager:** npm

## Conventions

- Use TypeScript for all application code; avoid `any` unless unavoidable.
- Prefer React Server Components by default; add `"use client"` only when client-side interactivity is required.
- Colocate route-specific logic under `app/`; shared code goes in `components/`, `lib/`, and `types/`.
- Use Next.js conventions: `page.tsx`, `layout.tsx`, `route.ts`, and `loading.tsx` where appropriate.
- Fetch data in Server Components or Route Handlers; avoid unnecessary client-side data fetching.
- Keep changes focused and minimal — only modify what the task requires.
- Match existing patterns in the codebase when adding or editing code.
- Run `npm run lint` and `npm run build` after substantive changes when applicable.

## Workflow

1. Read surrounding code before making edits.
2. Reuse existing components, hooks, and utilities when possible.
3. Verify changes compile and behave correctly before finishing the task.

## Notes

Add architecture decisions, environment setup, and deployment details here as the project evolves.
