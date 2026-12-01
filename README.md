# Portfolio

Personal portfolio site built with React 19, Vite, Tailwind CSS 4, Framer Motion and a small react-three-fiber hero scene.

## Getting started

```bash
npm ci
npm run dev       # start the dev server with hot reload
npm run build     # production build into dist/
npm run preview   # serve the production build locally
npm run lint      # run oxlint
```

## Project structure

- `src/sections/` one component per page section (hero, about, experience, projects, skills, achievements, resume, contact).
- `src/components/` shared pieces such as the navbar, project cards and modal, contact form and the 3D scene.
- `src/data/` the content shown on the site: profile and navigation, experience, projects, skills and achievements. Edit these files to change the text.
- `src/index.css` Tailwind theme tokens and the shared component styles (buttons, cards, marquee).
- `public/` static assets: favicon, avatar, social preview image and project cover images.
- `vercel.json` redirects for the resume download links.

## Accessibility and motion

The site respects `prefers-reduced-motion`: the intro screen is skipped, animations are switched off and the skills marquee becomes a static grid. Interactive pieces (mobile menu, project dialog, contact form) manage keyboard focus.

## Deployment

The site is hosted on Vercel (see `vercel.json`). The build command is `npm run build` and the output directory is `dist/`.
