# Student Management System

## Overview

A comprehensive full-stack student management system built with React, Express.js, and PostgreSQL. The application provides role-based access for students, teachers, and administrators to manage academic records, grades, and feedback within an educational institution.

The system features a modern UI built with shadcn/ui components, real-time data management with React Query, and a robust backend API with JWT authentication. It supports student registration, grade tracking, performance analytics, and teacher-student feedback systems.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **UI Library**: shadcn/ui components built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with CSS custom properties for theming and responsive design
- **State Management**: TanStack React Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js
- **Database ORM**: Drizzle ORM for type-safe database operations and migrations
- **Authentication**: JWT-based authentication with bcrypt for password hashing
- **Session Management**: Express sessions with PostgreSQL session store
- **API Design**: RESTful API endpoints organized by resource with middleware-based authentication

### Database Design
- **Primary Database**: PostgreSQL with Neon serverless hosting
- **Schema Management**: Drizzle Kit for database migrations and schema evolution
- **Core Entities**:
  - Users (with role-based access: student, teacher, admin)
  - Students with academic information and class assignments
  - Teachers with department and specialization details
  - Subjects with grading criteria and maximum marks
  - Marks linking students, subjects, and teachers with performance data
  - Feedback system for student-teacher communication

### Authentication & Authorization
- **Multi-role System**: Role-based access control for students, teachers, and administrators
- **JWT Implementation**: Stateless authentication with token-based session management
- **Route Protection**: Middleware-based route protection with role validation
- **Password Security**: bcrypt hashing with salt rounds for secure password storage

### Key Architectural Decisions
- **Monorepo Structure**: Shared schema definitions between client and server for type consistency
- **Component-Based UI**: Modular component architecture with shadcn/ui for maintainability
- **Type Safety**: End-to-end TypeScript implementation with strict compiler options
- **Development Experience**: Vite with HMR, ESLint, and TypeScript for rapid development cycles
- **Database-First Design**: Schema-driven development with Drizzle ORM for type generation

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: PostgreSQL serverless database connection for Neon hosting
- **drizzle-orm**: Type-safe ORM for database operations and query building
- **@tanstack/react-query**: Server state management and caching solution
- **bcrypt**: Password hashing and verification for secure authentication
- **jsonwebtoken**: JWT token generation and verification for stateless auth

### UI and Component Libraries
- **@radix-ui/***: Comprehensive set of accessible UI primitives and components
- **tailwindcss**: Utility-first CSS framework for responsive design
- **class-variance-authority**: Type-safe variant API for component styling
- **clsx**: Conditional className utility for dynamic styling

### Form and Validation
- **react-hook-form**: Performant form library with minimal re-renders
- **@hookform/resolvers**: Resolver library for form validation integration
- **zod**: TypeScript-first schema validation library
- **drizzle-zod**: Automatic Zod schema generation from Drizzle schemas

### Development and Build Tools
- **vite**: Fast build tool and development server with HMR
- **typescript**: Type checking and compilation
- **esbuild**: Fast JavaScript bundler for server-side code
- **tsx**: TypeScript execution environment for development

### Charting and Analytics
- **chart.js**: Flexible charting library for performance analytics
- **react-chartjs-2**: React wrapper for Chart.js integration

### Session and Storage
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **date-fns**: Modern date utility library for date manipulation