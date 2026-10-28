# my-app

A portfolio site template I started from [v0](https://v0.dev) and used as a design reference for my portfolio. The content (name, projects, companies) is still the template's placeholder text.

## What's in it

- Animated heading and a live clock
- Project cards with a showcase carousel
- Reveal-on-scroll animations
- A dot-grid shader background
- Light/dark theme

## Stack

- Next.js (App Router) + TypeScript
- Tailwind CSS + shadcn/ui (Radix UI)
- Motion for animation
- `@paper-design/shaders-react` for the background shader

## Run it

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Layout

```
app/page.tsx                    the whole page
components/animated-heading.tsx
components/live-clock.tsx
components/project-card.tsx
components/showcase-carousel.tsx
components/reveal-on-view.tsx
components/DotGridShader.tsx
components/ui/                  shadcn components
```
