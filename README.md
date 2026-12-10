
<div align="center">

# OrderUz

### Discover. Watch. Order.

A mobile-first food ordering experience that combines
short-form video content, restaurant discovery,
and interactive shopping.

Discover your next meal through an immersive
video-first interface.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

![Last Commit](https://img.shields.io/github/last-commit/IsMaN-programmer/OrderUz?style=flat-square)
![Repo Size](https://img.shields.io/github/repo-size/IsMaN-programmer/OrderUz?style=flat-square)
![Languages](https://img.shields.io/github/languages/count/IsMaN-programmer/OrderUz?style=flat-square)
![Stars](https://img.shields.io/github/stars/IsMaN-programmer/OrderUz?style=flat-square)

[![Live Demo](https://img.shields.io/badge/Live_Demo-FF5722?style=for-the-badge&logo=vercel&logoColor=white)](https://orderuz.vercel.app)

[Overview](#overview) ·
[Features](#features) ·
[Tech Stack](#tech-stack) ·
[Architecture](#architecture) ·
[Installation](#installation)

</div>

---

## Overview

**OrderUz** is a mobile-first food ordering
prototype designed to transform the way users
discover restaurants and explore new meals.

Instead of relying exclusively on traditional
restaurant catalogs, OrderUz introduces an
immersive short-video feed where users can
discover food, interact with content, and add
products directly to their shopping cart.

The application combines social media-inspired
interactions with an e-commerce experience,
creating a visually engaging approach to
food discovery.

## Project Vision

OrderUz explores the intersection of:

- Short-form video content
- Social commerce
- Restaurant discovery
- Food ordering
- Mobile-first user experience

The goal is to reduce the distance between
discovering a meal and deciding to order it.

## Live Demo

Explore the deployed application:

**https://orderuz.vercel.app**

The current version demonstrates the customer
experience using sample restaurant, video,
profile, and order data.

## Features

### Video-First Food Discovery

- Immersive vertical video feed
- Scroll-snap navigation between videos
- Automatic navigation to the next video
- Interactive video overlays
- Like and share interactions
- Restaurant and food information
- Direct product-to-cart interaction

### Restaurant Discovery

- Restaurant search
- Food content search
- Category-based filtering
- Restaurant ratings
- Estimated delivery times
- Trending food content

### Shopping Cart

- Add and remove food items
- Product quantity management
- Shared cart state
- Automatic subtotal calculation
- Delivery fee calculation
- Order total preview
- Pricing in Uzbekistani Som (UZS)

### Order Experience

- Active and historical order views
- Sample order status indicators
- Restaurant and order information
- Estimated arrival display
- Checkout interface

### User Profile

- Profile information interface
- Delivery address section
- Favorites and saved content interface
- Notification preferences interface
- Account settings navigation

### User Experience

- Mobile-first interface
- Persistent bottom navigation
- Smooth transitions and animations
- Reusable UI components
- Touch-friendly interactions
- Type-safe application models

## Application Screens

| Screen | Description |
|--------|-------------|
| Home | Immersive short-video food feed |
| Search | Restaurant and food discovery |
| Cart | Product selection and order summary |
| Orders | Active orders and order history |
| Profile | Account information and preferences |

## User Journey

```mermaid
flowchart LR
    A[Discover Food] --> B[Watch Video]
    B --> C[Explore Product]
    C --> D[Add to Cart]
    D --> E[Review Order]
    E --> F[Checkout Interface]
```

## Tech Stack

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)

### Routing & Data

![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

### Integration & Deployment

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Technology Overview

| Technology | Purpose |
|------------|---------|
| React | Component-based user interface |
| TypeScript | Type-safe application development |
| Vite | Development server and build system |
| Tailwind CSS | Utility-first styling |
| shadcn/ui | Reusable interface components |
| Radix UI | UI component primitives |
| Framer Motion | Animations and transitions |
| React Router | Client-side navigation |
| TanStack Query | Server-state infrastructure |
| Axios | HTTP API integration examples |
| Supabase | Backend integration scaffolding |
| Deno | Edge function testing environment |
| Vercel | Web application hosting |
| ESLint | Code quality checks |

## Architecture

OrderUz uses a modular frontend architecture
with reusable components, custom React hooks,
typed domain models, and separated page logic.

```mermaid
flowchart TD
    A[React + TypeScript Application]
    A --> B[React Router]
    B --> C[Home]
    B --> D[Search]
    B --> E[Orders]
    B --> F[Profile]

    C --> G[Video Player]
    C --> H[Video Overlay]
    C --> I[Shopping Cart]

    G --> J[useVideoFeed]
    H --> J
    H --> K[useCart]
    I --> K

    J --> L[Mock Application Data]
    D --> L

    A --> M[Reusable UI Components]
    A --> N[API Integration Scaffolding]
```

The current application primarily uses local
sample data and client-side state.

API examples and Supabase-related tooling
provide a starting point for future backend
integration.

## Project Structure

```text
OrderUz/
├── public/                 # Static public assets
├── examples/               # Integration examples
├── src/
│   ├── api/                # API integration examples
│   ├── assets/             # Application assets
│   ├── components/
│   │   ├── ui/             # Reusable UI components
│   │   ├── CartDrawer.tsx  # Shopping cart
│   │   ├── Navigation.tsx  # Bottom navigation
│   │   ├── VideoOverlay.tsx
│   │   └── VideoPlayer.tsx
│   ├── data/               # Sample application data
│   ├── hooks/
│   │   ├── useCart.ts      # Shared cart state
│   │   └── useVideoFeed.ts # Video feed logic
│   ├── lib/                # Types and utilities
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Search.tsx
│   │   ├── Orders.tsx
│   │   └── Profile.tsx
│   ├── App.tsx             # Application and routing
│   ├── index.css           # Global styles
│   └── main.tsx            # Application entry point
├── supabase/
│   └── edge_function/      # Edge function tooling
├── components.json
├── eslint.config.js
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Installation

### Prerequisites

- Node.js (20 or newer recommended)
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/IsMaN-programmer/OrderUz.git
cd OrderUz
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Start the development server

```bash
npm run dev
```

For Windows users, if the development script
fails because of Unix-style environment
variable syntax, run Vite directly:

```powershell
$env:VITE_ENABLE_ROUTE_MESSAGING="true"
npx vite
```

Open the application:

```text
http://localhost:8080
```

### 4. Create a production build

```bash
npm run build
```

The generated application is stored in `dist/`.

### 5. Preview the production build

```bash
npm run preview
```

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Generate production build |
| `npm run build:dev` | Build in development mode |
| `npm run build:map` | Build with source maps |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint checks |
| `npm run test:edge-functions` | Run Deno-based edge function tests |

Some development scripts use Unix-style
environment variable assignments.

## State Management

OrderUz uses custom React hooks to manage
application interactions.

### useCart

Responsible for:

- Adding products
- Removing products
- Updating quantities
- Calculating cart totals
- Synchronizing cart state across components

Cart data is stored in memory and is not
persisted across browser reloads.

### useVideoFeed

Responsible for:

- Active video management
- Video navigation
- Like interactions
- Saved-video state
- Video feed updates

## API & Backend Integration

The repository includes Axios API examples
and Supabase-related development tooling.

The current frontend does not require
a connected production backend to display
its sample content.

Future backend integration can support
persistent user accounts, restaurant catalogs,
order processing, and media management.

Never expose private API keys or Supabase
service-role credentials in frontend code.

## Testing & Code Quality

Run ESLint:

```bash
npm run lint
```

Run TypeScript checks:

```bash
npx tsc --noEmit -p tsconfig.app.json --strict
```

Run edge function tests:

```bash
npm run test:edge-functions
```

Edge function testing requires Deno and the
environment configuration expected by the
test suite.

## Deployment

The application is configured as a Vite-based
single-page web application.

Recommended Vercel settings:

| Setting | Value |
|---------|-------|
| Framework | Vite |
| Install Command | `npm ci` |
| Build Command | `npm run build` |
| Output Directory | `dist` |

The application uses hash-based routing for
client-side navigation.

## Current Project Status

OrderUz is an interactive food ordering
prototype focused on demonstrating the
video-first customer experience.

The current repository uses mock data for
restaurant discovery, user profiles, video
content, and order history.

Real payment processing, persistent accounts,
and production order fulfillment are not
implemented in the current frontend.

## Roadmap

- [x] Mobile-first application interface
- [x] Interactive short-video feed
- [x] Restaurant discovery
- [x] Shopping cart
- [x] Order history interface
- [x] User profile interface
- [ ] Production backend integration
- [ ] User authentication
- [ ] Persistent shopping cart
- [ ] Real restaurant management
- [ ] Online payment integration
- [ ] Real-time delivery tracking
- [ ] Automated CI/CD checks

## Author

<div align="center">

### Sardor Ismanov — IsMaN

**Full-Stack Developer | AI & Technology Enthusiast**

Building practical digital products and
exploring new approaches to user experience.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IsMaN-programmer)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sardor-ismanov-a27b3b3a7/)
[![Telegram](https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/IsMaN_Official)

</div>

---

<div align="center">

# OrderUz

**Discover. Watch. Order.**

*An alternative way to discover your next meal.*

Designed and developed by **IsMaN**

</div>
