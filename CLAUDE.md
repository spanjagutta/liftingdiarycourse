# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Lifting Diary Course — a Next.js 16 web application (React 19, TypeScript, Tailwind CSS v4) using the App Router.

## Commands

- `npm run dev` — start dev server (port 3000, hot reload)
- `npm run build` — production build
- `npm run start` — start production server
- `npm run lint` — run ESLint

No test framework is configured yet.

## Architecture

- **App Router**: all routes live under `src/app/` using Next.js file-based routing
- **Path alias**: `@/*` maps to `./src/*`
- **Styling**: Tailwind CSS v4 via PostCSS; global styles in `src/app/globals.css` with CSS custom properties for theming and dark mode via `prefers-color-scheme`
- **TypeScript**: strict mode enabled, bundler module resolution
- **ESLint**: flat config (`eslint.config.mjs`) extending Next.js core web vitals + TypeScript rules
