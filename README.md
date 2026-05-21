# PrintForge

PrintForge is a Next.js 15 storefront-style app for browsing 3D model products and categories. It includes a searchable model catalog, category pages, and individual model detail pages, built with React 19 and Tailwind CSS.

## Features

- Browse 3D models on `/3d-models`
- Filter models by category
- Search models using query input
- View model details on individual pages
- Static and dynamic rendering with Next.js App Router

## Tech stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS

## Getting started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build the app for production:

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

## Notes

- The model data is seeded from `app/data/models.json`.
- Image sources are currently provided in the JSON data and use fallbacks when needed.
- The app uses the Next.js App Router and file-based routes under `app/`.
