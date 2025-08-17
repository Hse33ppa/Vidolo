# replit.md

## Overview

This is a full-stack web application for Vidolo, a charity organization focused on empowering underprivileged students through public speaking and education. Vidolo is a fusion of two Sanskrit words – "Vidya" (knowledge/learning) and "Bolo" (ability to speak). The application showcases the organization's mission to provide free public speaking workshops and educational opportunities to students who haven't had access to these transformative skills.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React 18+** with TypeScript for type safety
- **Wouter** for client-side routing (lightweight React router)
- **Tailwind CSS** for styling with CSS custom properties for theming
- **shadcn/ui** component library with Radix UI primitives
- **TanStack React Query** for server state management
- **Vite** as the build tool and development server

### Backend Architecture
- **Express.js** server with TypeScript
- RESTful API structure with routes prefixed under `/api`
- Middleware for request logging and JSON parsing
- Error handling with standardized error responses
- Development-only Vite integration for hot module replacement

### Database Architecture
- **PostgreSQL** as the primary database
- **Drizzle ORM** for database operations and migrations
- **Neon Database** as the serverless PostgreSQL provider
- Database schema defined in TypeScript with Zod validation
- Migration support through Drizzle Kit

## Key Components

### Frontend Components
- **Header**: Responsive navigation with mobile menu (hamburger)
- **Footer**: Contact information and quick links
- **Pages**: Home (with integrated founder letter), About, Team, Get Involved, Contact, and 404
- **UI Components**: Comprehensive shadcn/ui component library
- **Animations**: Intersection Observer-based animated counters
- **Responsive Design**: Mobile-first approach with Tailwind breakpoints

### Backend Components
- **Storage Interface**: Abstracted storage layer with in-memory implementation
- **Route Registration**: Centralized route management system
- **Middleware Stack**: Request logging, JSON parsing, error handling
- **Development Tools**: Vite integration for development mode

### Database Schema
- **Users Table**: Basic user management with username/password
- **Schema Validation**: Drizzle-Zod integration for type-safe operations
- **Migration System**: Version-controlled database changes

## Data Flow

1. **Client Requests**: React components make API calls through TanStack Query
2. **API Processing**: Express routes handle requests with middleware processing
3. **Data Layer**: Storage interface abstracts database operations
4. **Database Operations**: Drizzle ORM manages PostgreSQL interactions
5. **Response Flow**: JSON responses with standardized error handling

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL client
- **drizzle-orm** & **drizzle-kit**: Database ORM and migration tools
- **express**: Web application framework
- **react** & **react-dom**: Frontend framework
- **@tanstack/react-query**: Server state management
- **wouter**: Lightweight React router

### UI Dependencies
- **@radix-ui/***: Primitive UI components
- **tailwindcss**: Utility-first CSS framework
- **lucide-react**: Icon library
- **class-variance-authority**: Component variant management

### Development Dependencies
- **vite**: Build tool and development server
- **typescript**: Type checking and compilation
- **tsx**: TypeScript execution for Node.js

## Deployment Strategy

### Build Process
1. **Frontend Build**: Vite builds React application to `dist/public`
2. **Backend Build**: esbuild compiles TypeScript server to `dist/index.js`
3. **Database Migration**: Drizzle pushes schema changes to production database

### Environment Configuration
- **Development**: Uses Vite dev server with HMR and Replit integration
- **Production**: Serves static files through Express with compiled backend
- **Database**: Requires `DATABASE_URL` environment variable for PostgreSQL connection

### Scripts
- `npm run dev`: Development mode with hot reloading
- `npm run build`: Production build for both frontend and backend
- `npm run start`: Production server startup
- `npm run db:push`: Push database schema changes

## Recent Changes (July 30-31, 2025)

### Content Updates
- **About Page**: Updated with authentic Vidolo content explaining the organization's mission of empowering students through public speaking

- **Get Involved Page**: Replaced generic volunteer content with specific 5 reasons to volunteer at Vidolo, focused on public speaking empowerment
- **Home Page**: Updated hero section to reflect Vidolo's focus on public speaking rather than general education/healthcare


### Design Updates
- **Logo**: Replaced generic heart icon with custom Vidolo logo
- **Header**: Made header opaque with solid white background and subtle backdrop blur
- **Typography**: Implemented sharp, Vogue-style typography:
  - Headlines use Playfair Display (elegant serif)
  - Body text uses Inter (crisp sans-serif)
  - Enhanced font rendering with optimized letter spacing and font features
  - Applied text sharpening across navigation and key content areas

### Team Structure Updates (July 31, 2025)
- **Global Chapter**: 6 authentic C-suite leaders with real photos
  - Aadit Amit Sureka (Founder), Mostafa Ramadan (CFO), Manaal Khan (CMO), Samara Deshnoor (CCO), Adithyanarayan Rajesh (CTO), Ahaan Chowdhury (COO)
- **US Chapter**: 3 authentic executive team members
  - Andy Stahlman (Chief Executive Officer), Jack McGuane (CCO), Zaki Shamsi (COO)
- **Thailand Chapter**: 5 complete executive structure members
  - Laura (CEO), Devyanshi (CMO), Tyne (CCO), Rose (COO), PJ (Director of Education)
- **Hong Kong Chapter**: 5 executive team members
  - Jason Tang (Chief Executive Officer), Cyann (CMO), Eugene (CFO), Isaiah (CCO), Maximillien Sautede (COO)
- **Technical**: Removed all placeholder team members, replaced with authentic photos and real team member data
- **Latest Addition**: Added Ahaan Chowdhury as Global Chief of Operations (July 31, 2025)

### Page Content Structure
- **About**: What is Vidolo, mission explanation, two core pillars (education + public speaking empowerment)

- **Get Involved**: Five specific reasons to volunteer, call-to-action with founder's quote
- **Team**: Dynamic chapter-based team page with authentic leadership across 4 global chapters

## Technical Specifications

### Color Scheme
- **Primary**: Navy Blue (#3B4A7A)
- **Background**: Light Yellow-Cream (#F9F7CE)
- **Foreground**: Dark Blue-Gray (#434773)
- **Secondary**: Cream (#F5F2E8)

### Responsive Breakpoints
- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

### Performance Considerations
- Lazy loading with React Query
- Optimized bundle splitting through Vite
- Intersection Observer for animations
- Serverless database for scaling