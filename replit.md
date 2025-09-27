# Operators Hub - Telecom Products Marketplace

## Project Overview
This is a React + TypeScript + Vite application for a telecom products marketplace called "Operators Hub". The application allows users to browse and purchase telecom products like data packages, minutes, and services from various Myanmar operators (MPT, Ooredoo, Atom, MyTel).

## Technology Stack
- **Frontend**: React 18, TypeScript, Vite
- **UI Framework**: shadcn/ui components, Tailwind CSS
- **Backend**: Supabase (PostgreSQL database + Auth)
- **State Management**: TanStack Query (React Query)
- **Routing**: React Router DOM
- **Build Tool**: Vite
- **Package Manager**: npm

## Replit Environment Setup
Successfully configured for Replit environment:
- ✅ Vite dev server configured for host `0.0.0.0` and port `5000` (required for Replit proxy)
- ✅ Dependencies installed with `--legacy-peer-deps` to resolve date-fns conflict
- ✅ Environment variables properly configured for Supabase integration
- ✅ Frontend workflow configured for port 5000 with webview output
- ✅ Deployment configuration set for autoscale with build step

## Environment Variables
Required environment variables (already configured):
- `VITE_SUPABASE_URL`: Supabase project URL
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Supabase public API key
- `VITE_SUPABASE_PROJECT_ID`: Supabase project identifier

## Features
- User authentication (sign up/login via Supabase Auth)
- Product catalog browsing
- Credit purchasing system
- Admin dashboard for product management
- Payment integration (KPay, Wave Pay)
- Multi-operator support (MPT, Ooredoo, Atom, MyTel)

## Development
- Run `npm run dev` to start development server
- Application runs on `http://localhost:5000`
- Hot module replacement enabled via Vite

## Deployment
Configured for autoscale deployment:
- Build command: `npm run build`
- Serves static assets from dist folder

## Recent Changes (Setup)
- Fixed Vite configuration for Replit environment
- Updated Supabase client to use environment variables
- Resolved dependency conflicts
- Configured proper hosting and port settings
- Set up deployment configuration

## Project Structure
- `src/pages/`: Application pages (Auth, Dashboard, Admin, etc.)
- `src/components/`: Reusable UI components
- `src/integrations/supabase/`: Supabase client and types
- `src/hooks/`: Custom React hooks
- `src/lib/`: Utility functions
- `public/`: Static assets
- `supabase/migrations/`: Database migration files