# Brainwave App

3D asset platform UI — explore, view, edit, and organize 3D objects and materials.

## Overview

Next.js application for browsing and working with 3D assets. The explore feed surfaces designs and animations, asset detail pages expose a viewer controller, toolbar, and export flows, and the create flow provides editor tooling with resizing, zoom, and layout control. Assets are organized into projects and folders, with comments, notifications, likes, and profile pages completing the platform surface. State is managed with Zustand; everything runs client-side with local data.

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
- react-rnd, react-plock, emoji-picker-react, react-hot-toast, react-textarea-autosize

## Features

- Explore feed for designs and animations with filters
- Asset detail pages with viewer controller and zoom
- Create page with toolbar and layout editor
- Left sidebar: assets, scene, search
- Right sidebar: design, group, and animation settings
- Export to images, video, and 3D object formats
- Projects, folders, and gallery organization
- Comments with emoji picker, likes, notifications
- Profile, pricing, and auth pages

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Build and lint:

```bash
npm run build
npm run lint
```

## Project Structure

```
app/                     # Routes: explore, assets, create, profile, pricing, auth
components/              # Viewer, toolbar, export, sidebars, gallery, comments, …
store/                   # Zustand store
templates/               # Page-level compositions
hooks/                   # Scrollbar and overflow utilities
utils/                   # Clipboard and scrollbar helpers
types/                   # Shared type definitions
```

## License

All rights reserved. Content and assets belong to their respective owners.