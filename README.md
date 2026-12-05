# Innovación 2026

INNOVACIÓN 2026 is a React single-page website for a techno-management fest, presented as a "Multiverse Portal." It lists events across Robotics, Hackathons, Gaming, Management, Projects, and Quizzes, with category and event-detail routes, registration tiers, a gallery, countdown, India map, partners and contact sections, and an event-recommendation assistant entry point. Event and registration content is held in static TypeScript data files.

The client is built with Vite, React, TypeScript, Wouter, TanStack Query, Tailwind CSS, Radix/shadcn components, and Framer Motion. The repository also includes an Express server scaffold that mounts Vite in development and serves the built client in production, plus a Drizzle/PostgreSQL `users` schema. Registration actions link to Google Forms and the gallery embeds Google Drive previews; no registration API is implemented.

## Features

- Six event categories: Robotics, Hackathons, Gaming, Management, Projects, and Quizzes.
- Event-detail route at `/events/:categoryId/:eventId?` backed by static event data with descriptions, team sizes, prize slots marked "To Be Declared Soon," and rulebook links.
- Five registration tiers (Central, Individual, Gaming, School, and International), with Google Forms links configured for several tiers.
- Gallery page that embeds Google Drive file previews in animated cards.
- Home page composed of a hero, countdown, about, events, gallery, India map, partners, contact, and footer sections.
- Animated Matrix-rain and particle backgrounds, a loading screen, a custom cursor, glassmorphism panels, and neon styling.
- Event-recommendation assistant component mounted on the home page.
- Responsive layouts built with Tailwind CSS and Radix UI primitives.

## Tech Stack

- React 18, TypeScript, Vite 5, Wouter, and TanStack Query.
- Tailwind CSS, Radix UI/shadcn components, Framer Motion, Lucide React, and React Icons.
- Express 4 with Vite middleware in development and static serving in production.
- Drizzle ORM/PostgreSQL schema and Zod validation dependencies.
- Vercel serverless entry point at `api/index.ts`.

## Architecture

`client/src/App.tsx` defines the routes:

- `/` renders the home page.
- `/registration` renders the registration page.
- `/gallery` renders the gallery page.
- `/events/:categoryId/:eventId?` renders event details.

The home page composes its sections from `client/src/components/`. Event, registration, and contact content comes from `client/src/data/Events.tsx`, `client/src/data/Registration.tsx`, and `client/src/data/Contact.tsx`.

On the server, `server/index.ts` creates an Express app, registers API routes, then either mounts Vite middleware or serves the built client. `server/routes.ts` currently registers no API endpoints. `shared/schema.ts` defines a Drizzle `users` table, but no authentication or user flow is wired up. `api/index.ts` is a Vercel handler that serves `dist/public` and falls back to an "Application is loading..." page when the build is absent.

## Project Structure

```text
client/                 React client
  src/pages/            Home, Registration, Gallery, EventDetails
  src/components/       page sections, backgrounds, game/UI components
  src/data/             events, registration tiers, contact data
server/                 Express + Vite middleware scaffold
api/                    Vercel serverless entry
shared/schema.ts        Drizzle users table
ddd.txt                 visual design specification
```

## Getting Started

Prerequisites: Node.js and npm.

Install dependencies:

```sh
npm install
```

Start the Vite development server:

```sh
npm run dev
```

Build, preview, or typecheck the client:

```sh
npm run build
npm run preview
npm run check
```

The package scripts start the Vite client only. `server/index.ts` is not connected to an npm script, so running `npm run dev` does not start the Express server.

## Available Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Build the client with Vite. |
| `npm run preview` | Preview the Vite build. |
| `npm run check` | Run the TypeScript compiler. |

## Usage

Browse the event categories on the home page, open a category or event to read its description and rulebook link, and follow a registration tier to its Google Form. The gallery opens Google Drive previews in embedded frames.

## Configuration

No environment variables are required to run the Vite client. `drizzle.config.ts` requires `DATABASE_URL` when Drizzle commands are used, and `server/index.ts` reads `PORT` with a default of 5000.

## Notes and Limitations

- Event data is hardcoded; prize fields are marked "To Be Declared Soon," and registration links point to external Google Forms.
- The gallery depends on Google Drive embeds and network access.
- Contact entries contain placeholder phone and email values; they are not reproduced here.
- The Express API has no endpoints, and the Drizzle user table is unused by the current UI.
- `npm run build` writes the Vite output to `dist/`, while `api/index.ts` looks for `dist/public`; verify the deployment layout before relying on the Vercel handler.
- The client HTML names `https://innovacion.vercel.app` as its canonical/Open Graph URL; availability was not verified.
- No tests or license file are present.

## Design Reference

The visual system, colors, typography, backgrounds, and component behavior are specified in [ddd.txt](ddd.txt).
