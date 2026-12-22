# RydRover web

Website and screen designs for RydRover, a shared transport service for Nigerian routes. The Android prototype is in [rydrover](https://github.com/Ibeneme/rydrover).

## What's inside

- Find a ride, my trips and wallet screens
- Pages for drivers, pricing, help and the blog

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS, Framer Motion.

## Run it locally

You need Node.js 22.12 or later.

```bash
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000).

The content comes from `app/lib/data.ts`, not a live service.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm start` | Serve the production build |
| `npm run lint` | Check code style |

## Project structure

```text
app/              Pages
app/components/   Shared interface parts
app/lib/          Content and fonts
```
