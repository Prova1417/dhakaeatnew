# Food Delivery Web Application

## Overview

This is a modern full-stack food delivery web application built with React, Express.js, and PostgreSQL. The application provides a platform for customers to browse restaurants, view menus, add items to cart, and place orders. It features a responsive design with a clean user interface similar to popular food delivery platforms like Foodpanda or Uber Eats.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite for fast development and building
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: React Context API for cart management and React Query for server state
- **UI Components**: Radix UI primitives with custom styling using Tailwind CSS
- **Styling**: Tailwind CSS with CSS variables for theming and shadcn/ui component library

### Backend Architecture
- **Server**: Express.js with TypeScript running on Node.js
- **API Design**: RESTful endpoints for restaurants, menu items, and orders
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Validation**: Zod schemas for request/response validation
- **Session Management**: Express sessions with PostgreSQL store

### Data Storage
- **Database**: PostgreSQL with Neon serverless hosting
- **Schema**: Relational design with tables for users, restaurants, menu items, and orders
- **Migrations**: Drizzle Kit for database schema management
- **Data Relationships**: Foreign key relationships between restaurants and menu items

### Key Features
- **Restaurant Browse**: Display of featured restaurants with filtering and sorting
- **Menu Management**: Category-based menu items with images and descriptions
- **Shopping Cart**: Persistent cart with local storage and real-time updates
- **Order Processing**: Complete checkout flow with customer information and payment details
- **Responsive Design**: Mobile-first approach with adaptive layouts

### API Structure
- `GET /api/restaurants` - Fetch all restaurants
- `GET /api/restaurants/:id` - Get restaurant details with menu items
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Retrieve order details

### Development Tools
- **Build System**: Vite with TypeScript compilation
- **Development**: Hot module replacement and runtime error overlay
- **Code Quality**: TypeScript strict mode with path mapping for clean imports

## External Dependencies

### Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database client with schema validation

### UI Libraries
- **Radix UI**: Accessible component primitives for dialogs, dropdowns, and form controls
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Lucide React**: Icon library for consistent iconography

### Development Dependencies
- **React Query**: Server state management with caching and synchronization
- **React Hook Form**: Form validation and submission handling
- **Date-fns**: Date manipulation and formatting utilities

### Build and Deployment
- **Vite**: Fast build tool with TypeScript support
- **ESBuild**: JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS and Autoprefixer

### Session and Security
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **CORS**: Cross-origin resource sharing configuration
- **Environment Variables**: Secure configuration management for database connections
