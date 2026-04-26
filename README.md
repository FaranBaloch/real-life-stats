# LifeScope - Your Life in Numbers

A complete, production-ready, futuristic web platform that calculates and visualizes your entire life journey from birth to the present moment.

## Features

- **Real-Time Life Clock**: Live updating counter showing years, months, days, hours, minutes, and seconds
- **Total Life Statistics**: Days, weeks, months, hours, minutes, seconds lived, plus day-of-week breakdowns
- **Advanced Life Metrics**: Estimated heartbeats, breaths, sleep hours, and walking steps
- **Cosmic & Astronomy Events**: Full moons, solar eclipses, and lunar eclipses experienced
- **Global Events Timeline**: Major world events, political events, technology breakthroughs, and religious milestones
- **Country-Specific Insights**: Leaders, elections, wars, achievements, and national milestones
- **AI Personal Story Generator**: Personalized narrative based on your life journey
- **Future Life Prediction**: Life completion percentage and estimated remaining years
- **Interactive Timeline**: Scrollable, animated year-by-year breakdown
- **Viral Share Feature**: Generate shareable cards with your life stats
- **3D UI with Three.js**: Animated particle background with mouse interaction
- **Dark/Light Mode**: Toggle between themes
- **Fully Responsive**: Works on mobile, tablet, desktop, and 4K screens

## Tech Stack

- **Frontend**: Next.js 16 (App Router), React, TypeScript
- **Styling**: Tailwind CSS with glassmorphism effects
- **Animations**: Framer Motion
- **3D**: Three.js with interactive particle system
- **Icons**: Lucide React

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm (comes with Node.js)

### Installation

```bash
cd lifescope
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

## How to Use

1. Enter your **Date of Birth**
2. Select your **Country**
3. Click **Explore My Life**
4. Scroll through your personalized life dashboard

## Project Structure

```
src/
  app/
    components/       # React components
    data/            # Datasets (countries, world events, cosmic events)
    hooks/           # Custom React hooks (theme provider)
    lib/             # Utility functions and calculations
    types/           # TypeScript type definitions
    page.tsx         # Main application page
    layout.tsx       # Root layout with theme provider
    globals.css      # Global styles
```

## Data Sources

All data is simulated/structured JSON datasets included in the project:
- 15 countries with leaders, events, and life expectancy
- 40+ world events from 1980-2025
- Religious milestones across Islam, Christianity, Hinduism, and Buddhism
- Cosmic event calendars (solar and lunar eclipses)

## License

MIT License - feel free to use and modify as needed.
