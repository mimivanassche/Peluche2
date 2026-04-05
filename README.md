# Peluche

Peluche is a kid-friendly Next.js app for iPad and desktop.

## What this version does

- lets a child draw one peluche on a touch-friendly canvas
- gives the peluche a name
- turns the drawing into a plush-style generated peluche
- creates a **4-page** story instead of 7 pages
- opens a **new storybook reader page**
- shows **one image per page**
- keeps the **same generated peluche** as the main character across page images
- ends the story with **Thank you**

## Setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Then open `http://localhost:3000`.

## Environment variables

```env
OPENAI_API_KEY=<YOUR_OPENAI_API_KEY>
OPENAI_VISION_MODEL=gpt-4.1-mini
OPENAI_STORY_MODEL=gpt-4.1-mini
OPENAI_IMAGE_TOOL_MODEL=gpt-4.1-mini
```

## Deploy to Vercel

Push the repo to GitHub and Vercel will redeploy automatically.
