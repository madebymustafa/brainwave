# Brainwave Design System

Standalone React component library backing the Brainwave 3D asset platform UI.

## Overview

A Next.js app that documents and renders the Brainwave UI kit. It contains roughly 60 components — from primitives like buttons, inputs, selects, and switches to platform-specific pieces like the view controller, toolbar, asset cards, comment pins, export menu, and the three sidebar variants. Each component ships with a dedicated doc page under `templates/` (colors, typography, icons, depths, inputs, menus, modals, sidebars, and more), making the library navigable as a reference site.

## Tech Stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- Headless UI
- rc-slider
- react-animate-height, react-textarea-autosize

## Features

- ~60 documented components (AssetCard, ViewController, Toolbar, Export, CommentPin, ColorPicker, Upload, ShareFile, and more)
- Doc pages: Colors, Typography, Iconography, Buttons, Cards, Inputs, Modals, Dropdowns, Menus, Sidebars, Toolbar, Topbar, Notifications, Prompt Input, Depths
- Sidebar and scene/asset panel components used across the platform
- Composition primitives: RowCards, Layout, Group, Folders, Tabs, Switch
- Shared styling through Tailwind v4 configuration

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
components/              # ~60 UI components, one folder each
templates/               # Doc pages, one per component group
app/                     # App Router entry
public/                  # Static assets
```

## License

All rights reserved. Content and assets belong to their respective owners.