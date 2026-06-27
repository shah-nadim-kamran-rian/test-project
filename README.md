# Test Project

A Node.js web application built with TypeScript and Next.js.

## Tech Stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Next.js (App Router)
- **Package manager:** npm

## Prerequisites

- [Node.js](https://nodejs.org/) 18.18 or later
- npm (included with Node.js)

## Getting Started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command         | Description                          |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the development server         |
| `npm run build` | Create a production build            |
| `npm run start` | Run the production server            |
| `npm run lint`  | Run ESLint                           |

## Project Structure

```
app/           # Next.js App Router pages and layouts
components/    # Shared React components
lib/           # Utilities and helpers
types/         # Shared TypeScript types
public/        # Static assets
```

## Environment Variables

Copy `.env.example` to `.env.local` and fill in the required values when environment configuration is added.

## License

ISC
