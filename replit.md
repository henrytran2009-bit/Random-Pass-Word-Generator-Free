# Password Generator Application

## Overview

This is a modern password generator web application built with React and Express. The application provides a secure, user-friendly interface for generating cryptographically strong passwords with customizable options. It features a clean, responsive design using shadcn/ui components and Tailwind CSS styling.

Domain: randompasswordgeneratorfree.com - integrated throughout the application for branding and QR code generation.

## User Preferences

Preferred communication style: Simple, everyday language.
Mobile layout: Full-screen optimized with large text and touch-friendly buttons. All password generation tools positioned directly after search bar at top of page.
Desktop layout: Full-featured experience with complete illustration panel and all controls.
UI Requirements: Large, readable text and buttons on mobile for optimal user experience. Continuous operation with robust error handling and fallback mechanisms.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: React hooks for local state, TanStack Query for server state management
- **UI Framework**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **Form Handling**: React Hook Form with Zod validation via @hookform/resolvers

### Backend Architecture
- **Runtime**: Node.js with Express.js web framework
- **Language**: TypeScript with ES modules
- **Database ORM**: Drizzle ORM configured for PostgreSQL
- **Session Management**: Connect-pg-simple for PostgreSQL-backed sessions
- **Development**: Hot module replacement via Vite middleware in development mode

### Component Design Patterns
- **Atomic Design**: Components organized into ui/ directory following atomic design principles
- **Custom Hooks**: Reusable logic extracted into custom hooks (use-password-generator, use-toast, use-mobile)
- **Compound Components**: Complex UI patterns built using composition
- **Forward Refs**: All UI components properly forward refs for accessibility

### Security Features
- **Cryptographic Random Generation**: Uses crypto.getRandomValues() for secure password generation
- **Password Strength Analysis**: Real-time password strength evaluation and visualization
- **Secure Clipboard API**: Modern clipboard API with fallback for older browsers

### Data Layer
- **Database Schema**: PostgreSQL with Drizzle ORM schema definitions in shared/schema.ts
- **Type Safety**: Full end-to-end TypeScript with generated types from database schema
- **Storage Interface**: Abstract storage interface allowing for different implementations (currently in-memory)

### Development Architecture
- **Monorepo Structure**: Client and server code in separate directories with shared types
- **Path Aliases**: Configured path mapping for clean imports (@/, @shared/, @assets/)
- **Hot Reloading**: Vite dev server with Express middleware integration
- **Error Handling**: Global error boundary with development-time error overlay

## External Dependencies

### Core Framework Dependencies
- **@vitejs/plugin-react**: React integration for Vite build system
- **@tanstack/react-query**: Server state management and caching
- **wouter**: Lightweight routing library for React
- **express**: Node.js web application framework

### Database & ORM
- **@neondatabase/serverless**: Neon serverless PostgreSQL driver
- **drizzle-orm**: Type-safe ORM for PostgreSQL
- **drizzle-kit**: Schema management and migration tools
- **connect-pg-simple**: PostgreSQL session store for Express

### UI Component Libraries
- **@radix-ui/react-***: Comprehensive set of accessible UI primitives
- **cmdk**: Command menu component for search interfaces
- **embla-carousel-react**: Carousel/slider component
- **lucide-react**: Feather-inspired icon library

### Styling & Design System
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant API for component styling
- **clsx**: Conditional className utility
- **tailwind-merge**: Tailwind class merging utility

### Form & Validation
- **react-hook-form**: Performant forms library with minimal re-renders
- **@hookform/resolvers**: Integration layer for validation libraries
- **zod**: TypeScript-first schema validation
- **drizzle-zod**: Integration between Drizzle ORM and Zod schemas

### Development Tools
- **typescript**: Static type checking
- **tsx**: TypeScript execution for Node.js
- **esbuild**: Fast JavaScript bundler for production builds
- **@replit/vite-plugin-***: Replit-specific development enhancements