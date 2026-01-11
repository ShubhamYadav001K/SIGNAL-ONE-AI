# Fintech Platform Screens

A modern, frontend-only fintech dashboard application built with React, TypeScript, and Vite. This project demonstrates a responsive UI for viewing AI-driven investment insights, market news, and portfolio plans.

## Features

- **AI Dashboard**: Real-time market mood analysis and AI investment advisor chat (simulated).
- **Market News**: Live news feed with summary views and earnings alerts.
- **Investment Plan**: Detailed portfolio recommendations with risk analysis.
- **Responsive Design**: Fully responsive layout optimized for desktop and mobile.
- **Client-Side Routing**: Seamless navigation using React Router.

## Tech Stack

- **Framework**: React + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS + Custom CSS Variables
- **Icons**: Lucide React
- **Routing**: React Router DOM (v6)
- **Deployment**: Static Site Generation (SPAs)

## Getting Started

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Run Development Server**
   ```bash
   npm run dev
   ```

3. **Build for Production**
   ```bash
   npm run build
   ```

## Deployment

This project is a static Single Page Application (SPA) and can be deployed easily to any static hosting provider.

### Vercel (Recommended)

1. Push your code to a Git repository (GitHub, GitLab, Bitbucket).
2. Import the project in Vercel.
3. Vercel will auto-detect Vite. The default settings are usually correct:
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist` (or `build` if configured differently in vite.config.ts - check `vite.config.ts` if unsure, default is `dist` for Vite but this project uses `build` output dir based on previous logs).
   *Note: If your local build outputs to `build` but Vercel expects `dist`, you can configure the Output Directory in Project Settings.*

### Netlify

1. Push your code to a Git repository.
2. New Site from Git in Netlify dashboard.
3. Configure build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `build` (or `dist`)
4. **Important**: For React Router to work on refresh, you need to handle redirects.
   - Create a `public/_redirects` file (already included or create one) with the content:
     ```
     /*  /index.html  200
     ```

## Project Structure

- `src/pages`: Main screen components (Dashboard, News, Plan, Landing).
- `src/components/ui`: Reusable UI components (Button, Card, Input).
- `src/data`: Mock data for the application.
- `src/App.tsx`: Main router configuration.
- `src/main.tsx`: Entry point.

## License

MIT