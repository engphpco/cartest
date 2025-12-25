# Car Buying Landing Page

A modern, responsive car buying landing page built with React, TypeScript, and Tailwind CSS. Features dark mode support and RTL Arabic interface.

## Features

- 🚗 Modern car buying form with validation
- 🌙 Dark mode toggle with smooth transitions
- 📱 Fully responsive design
- ✨ Smooth animations and micro-interactions
- 🎯 Clean, maintainable code structure

## Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui components
- **Build Tool**: Vite
- **Form Handling**: React Hook Form + Zod validation
- **Icons**: Lucide React
- **Package Manager**: pnpm

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm

### Installation

```bash
cd car-buying-landing

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

### Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm build:prod` - Build with production optimizations
- `pnpm lint` - Run ESLint
- `pnpm preview` - Preview production build
- `pnpm clean` - Clean all dependencies and caches

## Project Structure

```
src/
├── components/          # React components
│   ├── CarBuyingForm.tsx
│   ├── ErrorBoundary.tsx
│   └── Header.tsx
├── contexts/           # React contexts
│   └── ThemeContext.tsx
├── data/              # Static data
├── lib/               # Utility functions
├── schemas/           # Zod validation schemas
├── App.tsx            # Main app component
├── main.tsx           # App entry point
├── App.css            # Global styles
└── index.css          # Tailwind styles
```
