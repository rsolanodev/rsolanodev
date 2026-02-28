# CLAUDE.md

## Project Overview

This is Rubén Solano's personal portfolio website built with [Astro](https://astro.build/). It showcases work experience, featured projects, and education. Deployed at [rsolano.dev](https://rsolano.dev).

## Tech Stack

- **Framework**: Astro 5
- **Language**: TypeScript
- **Integrations**: MDX, Sitemap, SolidJS
- **Animations**: AOS (Animate On Scroll), Typed.js

## Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
src/
├── assets/         # Static assets (images, etc.)
├── components/
│   ├── sections/   # Page sections (Experience, Education, FeaturedProjects)
│   └── tools/      # Tech stack badge components (Django, Vue, React, etc.)
├── pages/
│   └── index.astro # Main page
├── styles/         # Global styles
└── consts.ts       # Site data (projects, experience, education)
```

## Content Management

All site content is managed in `src/consts.ts`:

- **`FEATURED_PROJECTS`**: List of highlighted projects with title, description, image, tools, and optional company.
- **`EXPERIENCE`**: Work history with stage dates, company info, position, and highlights.
- **`EDUCATION`**: Academic background with stage dates, school info, and position/degree.

## Adding a New Tool Badge

1. Create a new component in `src/components/tools/YourTool.astro` following the pattern of existing tools (e.g., `Django.astro`).
2. Import and add it to the `getTechComponent` function in `src/components/sections/FeaturedProjects.astro`.
3. Use the tool key in the `tools` array of a project in `FEATURED_PROJECTS` in `consts.ts`.

## Adding a New Project

In `src/consts.ts`, add an entry to `FEATURED_PROJECTS`:

```ts
{
  title: "Project Name",
  description: "Project description...",
  image: "/images/project.webp",
  tools: ["django", "postgres"],   // must match getTechComponent keys
  company: "Company Name",         // optional
}
```
