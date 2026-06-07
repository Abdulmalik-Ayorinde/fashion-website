# VAEL — Luxury Tailoring

A single-page brand website for **VAEL**, a fictional luxury tailoring house, showcasing its SS 2025 Collection. Built with Next.js 16, GSAP ScrollTrigger, and React Three Fiber.

## Features

- Immersive scroll-driven storytelling across 6 sections (Hero, Collection, Material Story, Atelier, Transition, Ready-to-Wear)
- 3D hero mesh with custom shader-based reveal/distortion
- Real-time cloth simulation using Three.js
- Smooth scrolling via Lenis
- Product grid with category filtering and hover image-swap
- Custom cursor with interactive states
- Responsive design with dedicated mobile layouts

## Tech Stack

- **Framework:** Next.js 16 (App Router) + React 19
- **Animation:** GSAP + ScrollTrigger, Lenis
- **3D:** React Three Fiber, Three.js, Drei, Postprocessing
- **Styling:** Tailwind CSS
- **Fonts:** Cormorant Garamond, DM Serif Display, DM Sans, Inter

## Getting Started

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

## Commands

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm start` | Start production server |
| `pnpm lint` | Run ESLint |
