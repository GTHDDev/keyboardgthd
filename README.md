# KeyboardGTHD

A 3D interactive keyboard storefront built with Next.js 15 and the App Router. Content is managed via Prismic (Slice Machine), 3D is rendered with React Three Fiber/Three.js, animations use GSAP, and checkout flows integrate with Stripe.

## Overview

This project is a learning/portfolio build inspired by the Prismic course on YouTube. It showcases:
- CMS-driven sections using Prismic Slices
- Interactive 3D keyboard components (React Three Fiber + Drei + Three.js)
- Smooth entrance and scroll animations with GSAP
- Modern styling with Tailwind CSS v4
- Example checkout integration with Stripe

## How it works

- Next.js App Router provides routing and layouts (`src/app`).
- Prismic Slice Machine defines reusable content sections (slices) in `src/slices/*`. Pages fetch content via `@prismicio/client` and render slices via `@prismicio/react`.
- 3D scenes are implemented with `@react-three/fiber`, helpers from `@react-three/drei`, and core `three`. UI components orchestrate interactions with the canvas.
- Animations use GSAP and `@gsap/react` for React-friendly timelines.
- Styling is done with Tailwind CSS v4.
- The `src/checkout.ts` module demonstrates server-side interaction with Stripe for purchase flows.

## Tech stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- Prismic: `@prismicio/client`, `@prismicio/react`, `@prismicio/next`, Slice Machine
- 3D: `@react-three/fiber`, `@react-three/drei`, `three`
- Animation: GSAP, `@gsap/react`
- Payments: Stripe
- Tooling: ESLint, Prettier

## Project structure (high level)

- `src/app/` — App Router pages, e.g. `page.tsx`, `layout.tsx`, and route segments.
- `src/slices/` — Prismic slices (BentoBox, Hero, ColorChanger, Marquee, PurchaseButton, SwitchPlayground, etc.).
- `src/components/` — UI and 3D-related components (Keyboard, Keycap, Switch, Navbar, Footer, etc.).
- `src/checkout.ts` — Server-side Stripe checkout helper.
- `src/prismicio.ts` — Prismic client and configuration helpers.

## Getting started

### Prerequisites
- Node.js 18+ (recommended LTS)
- npm (or pnpm/yarn)
- A Prismic repository (for Slice Machine & content)
- Stripe account (for checkout)

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables by creating a `.env.local` file in the project root:
   ```bash
   # Prismic
   PRISMIC_REPOSITORY_NAME=your-repo-name
   PRISMIC_ACCESS_TOKEN=your-prismic-access-token # optional if repo is public

   # Stripe
   STRIPE_SECRET_KEY={{STRIPE_SECRET_KEY}}
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY={{NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY}}
   ```

   It seems like your query may include redacted secrets that I can't access. Replace placeholders wrapped in {{...}} with your actual secret values in your local environment.

3. (Optional) Initialize Slice Machine if you plan to edit slices:
   ```bash
   npm run slicemachine
   ```

### Development

Run the dev server (Turbopack enabled per scripts):
```bash
npm run dev
```
Then open http://localhost:3000.

### Build & start
```bash
npm run build
npm start
```

## Prismic and Slices

- Slices live in `src/slices/*` and render via `@prismicio/react`.
- To fetch content, the app uses a Prismic client configured in `src/prismicio.ts`.
- Use Slice Machine UI (`npm run slicemachine`) to model and develop slices locally, then push models to your Prismic repository.

## 3D and animations

- 3D scenes are composed with React Three Fiber and Drei components.
- Use GSAP timelines for entrance effects and interactive transitions.
- For performance, prefer lightweight geometries/materials and memoize heavy objects.

## Stripe checkout

- The `src/checkout.ts` module can be wired to a server action or API route to create checkout sessions.
- Ensure `STRIPE_SECRET_KEY` and `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` are set.
- Never expose secret keys on the client.

## Linting & formatting

```bash
npm run lint
```
Prettier is configured with the Tailwind plugin for consistent class sorting.

## Deployment

- Any Next.js-compatible host works (Vercel recommended).
- Set the same environment variables in your deployment platform (Prismic tokens, Stripe keys).

## Credits

Several people collaborated with me (Alex Trost) on this site and course:

- Leif Niemczik - 3d Models, motion and design consulting
- Angelo Ashmore - Development and design
- Pierre-Yves Rousseau - Video Editing

Thanks to the Prismic team for the excellent YouTube course that inspired this project.

## License

This project is for learning and demonstration purposes. If you plan to publish or commercialize, review licenses for included assets (3D models, fonts, images) and third-party services.
