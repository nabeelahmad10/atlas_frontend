# Atlas Marketing OS - Frontend
> The premium, AI-driven glassmorphic interface for modern marketing teams.

This is the frontend component of the Atlas Marketing OS. It is built with Next.js, Tailwind CSS, and Framer Motion to provide a real-time, interactive Command Center and Mission Control.

## Features
- **Real-Time Execution Funnel:** Renders a live, smoothly animating execution funnel.
- **Premium UI:** Designed with a Linear/Vercel-inspired glassmorphic aesthetic featuring 150-300ms micro-animations.
- **Decoupled Architecture:** Acts as an independent interface that communicates with the Python backend via REST APIs.

## Getting Started

First, install the dependencies:
```bash
npm install
```

Then, configure your environment variables:
```bash
cp .env.example .env.local
```
*(Ensure `NEXT_PUBLIC_API_URL` points to your running backend instance, e.g., `http://localhost:8000`)*

Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Tech Stack
- [Next.js](https://nextjs.org) (App Router)
- React
- TypeScript
- Tailwind CSS
- Framer Motion
- Lucide Icons
