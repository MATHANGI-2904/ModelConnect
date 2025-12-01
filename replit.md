# Image to SVG Converter

## Overview

This is a web application that converts raster images (PNG, JPG, JPEG, WEBP) to scalable vector graphics (SVG) with automatic background removal capabilities. The application provides a clean, professional interface for uploading images, processing them, and downloading the resulting SVG files.

The application is built as a full-stack TypeScript solution with a React frontend and Express backend, emphasizing simplicity and user experience through drag-and-drop uploads and real-time processing feedback.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server for fast hot module replacement
- Wouter for lightweight client-side routing (single-page application)

**UI Component Library**
- Shadcn UI components built on Radix UI primitives, providing accessible, customizable components
- Tailwind CSS for utility-first styling with custom design tokens
- Design system follows "New York" style variant with neutral base colors
- Custom CSS variables for theming (light/dark mode support built into design tokens)

**State Management**
- TanStack Query (React Query) for server state management, caching, and data fetching
- Local React state for UI-specific interactions (drag-and-drop, file selection)
- Custom hooks for reusable logic (mobile detection, toast notifications)

**Design Philosophy**
- Hybrid approach combining utility-focused efficiency with visual-rich presentation
- Inspired by Linear (clean, professional) and Figma (design tool aesthetics)
- Workflow clarity: Visual progression through upload → process → compare → download
- Drag-and-drop first interaction pattern with minimal clicks to completion

### Backend Architecture

**Server Framework**
- Express.js for HTTP server and API routing
- TypeScript throughout for type safety and developer experience
- Custom logging middleware for request/response tracking

**API Design**
- RESTful endpoints for image upload and conversion
- File upload handling via Multer middleware with memory storage
- File validation: type checking (MIME types), size limits (5MB max)
- Response streaming for SVG downloads

**Image Processing Pipeline**
- Client uploads image → Server validates → Processes to SVG → Returns result
- In-memory processing (no persistent file storage during conversion)
- Image dimension extraction from binary buffer analysis (PNG, JPEG, WEBP support)
- SVG size validation (700KB limit) to ensure reasonable output sizes

**Session & Storage**
- In-memory storage (MemStorage class) for conversion results during session
- Temporary storage pattern: results stored by UUID for download retrieval
- No persistent database for image storage (privacy-focused, ephemeral processing)

### Data Storage

**Current Implementation**
- In-memory storage using Map-based data structure for conversion results
- No persistent database configured (conversion results are session-based)
- File uploads processed entirely in memory via Multer

**Database Configuration (Prepared but Not Active)**
- Drizzle ORM configured with PostgreSQL dialect
- Schema definitions ready in `shared/schema.ts`
- Connection setup for Neon serverless PostgreSQL (`@neondatabase/serverless`)
- Migration system configured via `drizzle-kit` with migration output to `./migrations`

**Design Decision**: The application currently operates without database persistence, treating image conversions as ephemeral operations. This approach prioritizes user privacy and reduces infrastructure complexity. The database infrastructure is scaffolded for future features like conversion history, user accounts, or analytics.

### External Dependencies

**Image Processing (Planned/Referenced)**
- VTracer references found in attached assets for vector tracing algorithms
- RemBG references for AI-powered background removal
- Note: Actual processing implementation appears to be Python-based utilities (evidenced by `.py` files in `attached_assets`)

**Frontend Libraries**
- Radix UI component primitives for accessibility-compliant UI elements
- Lucide React for icon system
- Class Variance Authority (CVA) for component variant management
- TanStack Query for data fetching and cache management

**Backend Services**
- Multer for multipart/form-data file upload handling
- Express session management (connect-pg-simple prepared for PostgreSQL sessions)
- Neon serverless PostgreSQL client ready for database operations

**Development Tools**
- Replit-specific plugins for development experience (error overlay, cartographer, dev banner)
- ESBuild for server bundling in production
- TypeScript compilation with path aliases for clean imports

**Build & Deployment Strategy**
- Separate client and server builds via custom build script
- Client: Vite builds to `dist/public`
- Server: ESBuild bundles to `dist/index.cjs` with selective dependency bundling
- Allowlist approach for commonly-used dependencies to reduce cold start times in production