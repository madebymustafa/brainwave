# Brainwave

3D asset platform UI — an explore feed, asset viewer, editor tooling, and profiles — plus a companion design system.

## Overview

Brainwave is a 3D asset platform interface built around browsing, viewing, and organizing 3D objects and materials. The app covers an explore feed (designs and animations), asset detail views with a viewer controller and toolbar, a create/editor flow, galleries, folders, comments, notifications, likes, and profile pages. The repo contains two Next.js applications: `app/` (the full platform UI with state management and media tooling) and `design-system/` (the standalone component library the app UI is built from).

## Tech Stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- Zustand
- Framer Motion
- Swiper
- Headless UI
- rc-slider
- react-rnd, react-plock, emoji-picker-react, react-hot-toast, react-textarea-autosize, tailwind-scrollbar

## Features

- Explore feed for designs and animations with category filters
- Asset detail pages with viewer controls, zoom, and resize
- Editor view with toolbar and layout editor
- Left sidebar for assets, scene, and search
- Right sidebar for design, group, and animation settings
- Export flows for images, video, and 3D objects
- Projects, folders, and gallery organization
- Comments with emoji reactions
- Notifications and likes feeds
- Profile, pricing, and auth pages (sign in, create account, reset password)
- Reusable component library in `design-system/` with dedicated doc pages

## Getting Started

```bash
cd app
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Build and lint:

```bash
npm run build
npm run lint
```

The design system runs the same way from `design-system/`.

## Project Structure

```
app/                     # Platform UI
├── app/                 # Routes: explore, assets, create, profile, pricing, auth
├── components/          # Viewer, toolbar, export, sidebars, gallery, comments, …
├── store/               # Zustand state
├── templates/           # Page-level compositions
├── hooks/               # Scrollbar and overflow utilities
└── utils/
design-system/           # Standalone component library
├── components/          # ~60 UI components
└── templates/           # Doc pages (colors, typography, inputs, modals, …)
```

## License

All rights reserved. Content and assets belong to their respective owners.