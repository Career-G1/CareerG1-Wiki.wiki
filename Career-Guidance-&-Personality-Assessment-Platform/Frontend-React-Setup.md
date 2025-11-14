Frontend Development Setup Guide
================================

Purpose and Overview
--------------------

This guide explains how the frontend team will build the user interface (UI) independently without waiting for the backend or database teams. The frontend will communicate with the backend exclusively through REST API URLs (web service endpoints). The frontend will never directly access or manipulate the database.
**Key Principle:** Frontend and backend are separate systems that communicate only through well-defined API contracts.

* * *

1. Frontend Technology Stack (All Open-Source)
----------------------------------------------

Below is the complete list of tools and libraries we will use to build the frontend application. Each tool serves a specific purpose in our development workflow.
| Layer | Tool | What It Does |
| --- | --- | --- |
| Framework | **React + TypeScript** | React builds user interfaces with reusable components. TypeScript adds type safety to catch errors early. |
| Build tool | **Vite** | Fast build tool that bundles your code and provides a development server with hot reload. |
| UI styling | **TailwindCSS** | Utility-first CSS framework for styling components without writing custom CSS files. |
| Component library | **dev21st components** | Pre-built, reusable UI components (buttons, inputs, cards) with consistent styling. |
| State / Data | **React Query, Redux** | React Query manages server data and caching. Redux manages complex application state. |
| Forms | **React Hook Form** | Simplifies form creation, validation, and submission with minimal re-renders. |
| Routing | **React Router** | Enables navigation between different pages (routes) in your single-page application. |
| Mock APIs | **MSW (Mock Service Worker)** | Intercepts API requests and returns fake data, allowing frontend development without a working backend. |
| API calls | **Fetch / Axios** | Libraries for making HTTP requests to the backend API endpoints. |
| Component docs | **Storybook** | Documents and showcases UI components in isolation for easier development and testing. |
| Tests | **Vitest** | Fast unit testing framework for testing React components and business logic. |
**Why Mock APIs Matter:** With MSW, the frontend team can develop all features using simulated API responses. This means backend development will not block frontend progress.

* * *

2. Project Structure (Simple & Scalable)
----------------------------------------

Understanding the folder structure helps you know where to place your code. Here's the recommended organization:

    /frontend                    # Root directory of the frontend project
      /public                    # Static assets (images, icons, fonts)
      /src                       # All source code lives here
        /components              # Reusable UI components (Button, Input, Card, Modal)
        /features                # Feature-based modules (each feature has its own folder)
          /auth                  # Authentication feature (login, signup pages)
          /assessment            # Assessment/survey pages and components
          /dashboard             # User dashboard and overview pages
          /mentor                # Mentor search and profile pages
        /services                # API client configuration and service functions
        /mocks                   # MSW mock API handlers (fake backend responses)
        /routes                  # Route definitions and protected route logic
        /types                   # TypeScript type definitions and interfaces
        /utils                   # Helper functions and utilities
        App.tsx                  # Main application component (root)
        main.tsx                 # Application entry point (renders App)
      package.json               # Project dependencies and scripts
      tsconfig.json              # TypeScript configuration
      vite.config.ts             # Vite build tool configuration
      .env                       # Environment variables (API URLs, etc.)
    

**What Each Folder Does:**
*   **components**: Store reusable pieces like buttons, inputs, and cards that are used across multiple pages.
*   **features**: Each major feature (like authentication or assessment) gets its own folder with all related components, hooks, and logic.
*   **services**: Contains the Axios configuration and functions that make API calls to the backend.
*   **mocks**: Contains fake API responses used during development when the backend isn't ready.
*   **types**: Defines TypeScript interfaces for data structures (User, Assessment, Career, etc.).

* * *

3. How to Start the Frontend (Step-by-Step Setup)
-------------------------------------------------

Follow these steps exactly to set up your development environment. Each step builds on the previous one.

### Step 1: Create the Project

This command creates a new React project using Vite with TypeScript template.

    npm create vite@latest frontend --template react-ts
    cd frontend
    npm install
    

**What happens:**
*   Creates a new folder called `frontend` with a basic React + TypeScript setup
*   Installs core dependencies needed for React and Vite

### Step 2: Install Essential Libraries

Install all the tools we need for routing, state management, styling, and testing.

    # Core functionality
    npm install react-router-dom @tanstack/react-query axios
    
    # Styling
    npm install -D tailwindcss postcss autoprefixer
    
    # Forms
    npm install react-hook-form
    
    # Mocking and Testing
    npm install -D msw
    npm install -D vitest @testing-library/react
    

**What each library does:**
*   **react-router-dom**: Enables page navigation (e.g., from login page to dashboard)
*   **@tanstack/react-query**: Manages API data fetching, caching, and synchronization
*   **axios**: Makes HTTP requests to backend APIs (alternative to native fetch)
*   **tailwindcss**: Utility CSS framework for styling
*   **react-hook-form**: Simplifies form handling and validation
*   **msw**: Creates mock API responses for development
*   **vitest**: Runs unit tests for your components

### Step 3: Setup Tailwind CSS

Configure Tailwind to work with your project.

    npx tailwindcss init -p
    

This creates two files: `tailwind.config.js` and `postcss.config.js`.
Edit `tailwind.config.js` to tell Tailwind where to find your components:

    /** @type {import('tailwindcss').Config} */
    export default {
      content: [
        "./index.html",
        "./src/**/*.{ts,tsx}",  // Scan all TypeScript and TSX files for Tailwind classes
      ],
      theme: {
        extend: {},
      },
      plugins: [],
    }
    

Add Tailwind directives to your `src/index.css`:

    @tailwind base;        /* Resets default browser styles */
    @tailwind components;  /* Adds component classes */
    @tailwind utilities;   /* Adds utility classes like px-4, text-blue-500 */
    

**What this does:** Allows you to use Tailwind utility classes like `bg-blue-500`, `p-4`, `rounded-lg` directly in your JSX.

### Step 4: Setup dev21st Components

Create a wrapper components library with consistent styling. This ensures all buttons, inputs, and cards look the same throughout the application.
Example: `src/components/Button.tsx`

    import React from 'react';
    
    interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
      variant?: 'primary' | 'secondary' | 'danger';
      children: React.ReactNode;
    }
    
    export const Button: React.FC<ButtonProps> = ({ 
      children, 
      variant = 'primary',
      className = '',
      ...props 
    }) => {
      const baseStyles = "px-4 py-2 rounded-lg font-medium transition-colors";
      
      const variantStyles = {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-gray-200 text-gray-800 hover:bg-gray-300",
        danger: "bg-red-600 text-white hover:bg-red-700"
      };
    
      return (
        <button 
          className={`${baseStyles} ${variantStyles[variant]} ${className}`}
          {...props}
        >
          {children}
        </button>
      );
    };
    

Create similar components for:
*   **Input.tsx**: Text inputs with labels and error messages
*   **Card.tsx**: Container component for grouping related content
*   **Modal.tsx**: Popup dialogs for confirmations or forms
*   **Spinner.tsx**: Loading indicators
**Why do this:** Instead of writing `<button className="...">` everywhere, you write `<Button variant="primary">`, which is cleaner and ensures consistency.

### Step 5: Add Routing (Page Navigation)

Set up React Router to handle navigation between different pages.
Example: `src/App.tsx`

    import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
    import Login from "./features/auth/Login";
    import Signup from "./features/auth/Signup";
    import AssessmentPage from "./features/assessment/AssessmentPage";
    import Dashboard from "./features/dashboard/Dashboard";
    import MentorSearch from "./features/mentor/MentorSearch";
    
    function App() {
      return (
        <BrowserRouter>
          <Routes>
            {/* Authentication Routes */}
            <Route path="/" element={<Navigate to="/login" replace />} />
            <Route path="/login" element={<Login />} />
            <Route path="/signup" element={<Signup />} />
            
            {/* Protected Routes (require authentication) */}
            <Route path="/dashboard" element={<Dashboard />} />
            <Route path="/assessment" element={<AssessmentPage />} />
            <Route path="/mentors" element={<MentorSearch />} />
            
            {/* Catch all - redirect to login */}
            <Route path="*" element={<Navigate to="/login" replace />} />
          </Routes>
        </BrowserRouter>
      );
    }
    
    export default App;
    

**What this does:**
*   When user visits `/login`, they see the Login component
*   When user visits `/assessment`, they see the AssessmentPage component
*   Routes can be protected (require authentication) using custom wrapper components

### Step 6: Setup API Client (Axios Configuration)

Create a centralized API client that all components will use to communicate with the backend.
`src/services/api.ts`

    import axios from "axios";
    
    // Create an Axios instance with default configuration
    export const api = axios.create({
      baseURL: import.meta.env.VITE_API_URL,  // e.g., "http://localhost:8000/api/v1"
      headers: {
        'Content-Type': 'application/json',
      },
      timeout: 10000,  // Request timeout after 10 seconds
    });
    
    // Request interceptor: Add authentication token to all requests
    api.interceptors.request.use(
      (config) => {
        const token = localStorage.getItem('access_token');
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => {
        return Promise.reject(error);
      }
    );
    
    // Response interceptor: Handle common errors
    api.interceptors.response.use(
      (response) => response,
      (error) => {
        if (error.response?.status === 401) {
          // Unauthorized - redirect to login
          localStorage.removeItem('access_token');
          window.location.href = '/login';
        }
        return Promise.reject(error);
      }
    );
    

**What this does:**
*   Creates a single API client that all components import and use
*   Automatically adds authentication tokens to requests
*   Handles common errors like expired sessions
*   Uses environment variables for the API URL (different for dev/staging/production)

* * *

4. How Frontend Integrates with Backend
---------------------------------------

### Architecture Overview

The integration follows a simple, clear architecture:
**Frontend → HTTP Request → Backend API → Database**
*   **Frontend**: User interface built with React
*   **Backend API**: FastAPI server that processes requests and business logic
*   **Database**: PostgreSQL database that stores all data
**Critical Rules:**
1.  Frontend NEVER directly connects to the database
2.  Frontend ONLY communicates through REST API endpoints
3.  All data flows through the backend API layer

### Understanding REST APIs

A REST API is a way for frontend and backend to communicate using standard HTTP methods:
*   **GET**: Retrieve data (e.g., get user profile, get assessment results)
*   **POST**: Create new data (e.g., submit assessment, create account)
*   **PUT/PATCH**: Update existing data (e.g., update profile information)
*   **DELETE**: Remove data (e.g., delete saved career)

### Example API Calls

#### Login Request

    // src/features/auth/Login.tsx
    import { api } from '../../services/api';
    
    const handleLogin = async (email: string, password: string) => {
      try {
        // Send POST request to backend login endpoint
        const response = await api.post("/auth/login", {
          email: email,
          password: password
        });
        
        // Backend returns access token and user data
        const { access_token, user } = response.data;
        
        // Store token for future requests
        localStorage.setItem('access_token', access_token);
        localStorage.setItem('user', JSON.stringify(user));
        
        // Navigate to dashboard
        navigate('/dashboard');
      } catch (error) {
        console.error('Login failed:', error);
        setError('Invalid email or password');
      }
    };
    

#### Submit Assessment

    // src/features/assessment/AssessmentPage.tsx
    import { api } from '../../services/api';
    
    const submitAssessment = async (answers: AssessmentAnswers) => {
      try {
        // Send assessment answers to backend
        const response = await api.post("/assessments", {
          answers: answers,
          completed_at: new Date().toISOString()
        });
        
        // Backend processes answers, stores in database, returns assessment ID
        const { assessment_id } = response.data;
        
        // Navigate to results page
        navigate(`/results/${assessment_id}`);
      } catch (error) {
        console.error('Failed to submit assessment:', error);
      }
    };
    

#### Get Career Recommendations

    // src/features/dashboard/RecommendationsPanel.tsx
    import { api } from '../../services/api';
    import { useQuery } from '@tanstack/react-query';
    
    const RecommendationsPanel = ({ assessmentId }: { assessmentId: string }) => {
      // React Query automatically fetches and caches data
      const { data, isLoading, error } = useQuery({
        queryKey: ['recommendations', assessmentId],
        queryFn: async () => {
          const response = await api.get(`/careers/recommendations?assessment_id=${assessmentId}`);
          return response.data;
        }
      });
    
      if (isLoading) return <Spinner />;
      if (error) return <div>Failed to load recommendations</div>;
    
      return (
        <div>
          {data.recommendations.map((career) => (
            <CareerCard key={career.id} career={career} />
          ))}
        </div>
      );
    };
    

### How Backend Connects to Database

The backend uses the following stack (frontend developers don't need to worry about these details):
*   **FastAPI**: Python web framework for building APIs
*   **SQLAlchemy/SQLModel**: ORM (Object-Relational Mapping) to interact with database using Python code
*   **PostgreSQL**: Relational database for storing structured data
*   **pgvector**: PostgreSQL extension for storing and querying AI embeddings
**Frontend developers only need to know:**
1.  The API endpoint URL (e.g., `/api/v1/assessments`)
2.  The expected request format (JSON structure)
3.  The response format (JSON structure)

* * *

5. Environment Variables
------------------------

Environment variables store configuration that changes between environments (development, staging, production).
Create a `.env` file in the `frontend/` directory:

    # API Configuration
    VITE_API_URL=http://localhost:8000/api/v1
    
    # Feature Flags
    VITE_ENABLE_ANALYTICS=false
    
    # External Services
    VITE_GOOGLE_MAPS_API_KEY=your_key_here
    

**Important:**
*   Vite requires all environment variables to start with `VITE_`
*   Never commit `.env` files with real API keys to version control
*   Use `.env.example` to document required variables
Access environment variables in your code:

    const apiUrl = import.meta.env.VITE_API_URL;
    

* * *

6. Mock API for Frontend Development
------------------------------------

MSW (Mock Service Worker) allows you to develop the entire frontend without a working backend. It intercepts network requests and returns fake data.

### Setup MSW

Initialize MSW in your project:

    npx msw init ./public --save
    

This creates a service worker file in your `public` folder.

### Create Mock Handlers

`src/mocks/handlers.ts`

    import { http, HttpResponse } from 'msw';
    
    export const handlers = [
      // Mock login endpoint
      http.post('/api/v1/auth/login', async ({ request }) => {
        const body = await request.json();
        
        // Simulate authentication logic
        if (body.email === 'test@example.com' && body.password === 'password123') {
          return HttpResponse.json({
            access_token: 'mock-jwt-token-12345',
            token_type: 'bearer',
            user: {
              id: 1,
              email: 'test@example.com',
              full_name: 'Test User'
            }
          });
        }
        
        // Return error for invalid credentials
        return HttpResponse.json(
          { detail: 'Invalid credentials' },
          { status: 401 }
        );
      }),
    
      // Mock assessment submission
      http.post('/api/v1/assessments', async ({ request }) => {
        const body = await request.json();
        
        return HttpResponse.json({
          assessment_id: 'assessment-123',
          status: 'completed',
          created_at: new Date().toISOString()
        });
      }),
    
      // Mock get assessment results
      http.get('/api/v1/assessments/:id', ({ params }) => {
        return HttpResponse.json({
          id: params.id,
          status: 'completed',
          result_summary: 'You are analytical and strategic with strong problem-solving skills.',
          personality_type: 'INTJ',
          top_skills: ['Critical Thinking', 'Data Analysis', 'Strategic Planning'],
          completed_at: '2024-01-15T10:30:00Z'
        });
      }),
    
      // Mock career recommendations
      http.get('/api/v1/careers/recommendations', ({ request }) => {
        const url = new URL(request.url);
        const assessmentId = url.searchParams.get('assessment_id');
        
        return HttpResponse.json({
          assessment_id: assessmentId,
          recommendations: [
            {
              id: 1,
              title: 'Data Scientist',
              match_score: 92,
              description: 'Analyze complex data to help organizations make better decisions.',
              avg_salary: '$120,000',
              growth_rate: '35%'
            },
            {
              id: 2,
              title: 'Software Engineer',
              match_score: 88,
              description: 'Design and build software applications and systems.',
              avg_salary: '$110,000',
              growth_rate: '25%'
            }
          ]
        });
      }),
    ];
    

### Setup Mock Server

`src/mocks/browser.ts`

    import { setupWorker } from 'msw/browser';
    import { handlers } from './handlers';
    
    export const worker = setupWorker(...handlers);
    

### Enable Mocks in Development

`src/main.tsx`

    import React from 'react';
    import ReactDOM from 'react-dom/client';
    import App from './App';
    import './index.css';
    
    // Enable MSW in development only
    async function enableMocking() {
      if (import.meta.env.MODE !== 'development') {
        return;
      }
    
      const { worker } = await import('./mocks/browser');
      return worker.start({
        onUnhandledRequest: 'bypass',  // Don't warn about unhandled requests
      });
    }
    
    enableMocking().then(() => {
      ReactDOM.createRoot(document.getElementById('root')!).render(
        <React.StrictMode>
          <App />
        </React.StrictMode>
      );
    });
    

**What this does:**
*   In development mode, MSW intercepts all API requests
*   Returns fake data instantly without needing a real backend
*   Frontend team can build complete features independently

* * *

7. Switching from Mock to Real API
----------------------------------

When the backend is ready, switching is simple:

### Step 1: Update Environment Variable

Change `.env`:

    # Before (using mocks)
    VITE_API_URL=http://localhost:8000/api/v1
    
    # After (using real backend)
    VITE_API_URL=https://api.yourdomain.com/api/v1
    

### Step 2: Disable MSW

Comment out MSW initialization in `src/main.tsx`:

    // Disable mocking
    // enableMocking().then(() => {
      ReactDOM.createRoot(document.getElementById('root')!).render(
        <React.StrictMode>
          <App />
        </React.StrictMode>
      );
    // });
    

**That's it!** No code changes needed. All API calls automatically go to the real backend.

* * *

8. Frontend Developer Daily Workflow
------------------------------------

### Build UI Components

Create pages for each feature:
1.  **Authentication Pages**
    *   Login form with email/password
    *   Signup form with validation
    *   Password reset flow
    *   Email verification
2.  **Onboarding Flow**
    *   Welcome screen
    *   Profile setup
    *   Interest selection
3.  **Assessment Pages**
    *   Multi-step assessment form
    *   Progress indicator
    *   Save and resume functionality
4.  **Dashboard**
    *   User overview
    *   Recent assessments
    *   Career recommendations summary
5.  **Career Recommendations**
    *   List of recommended careers
    *   Detailed career information
    *   Comparison tool
6.  **Mentor Search**
    *   Search and filter mentors
    *   Mentor profiles
    *   Booking/contact system

### Use dev21st Components

Replace HTML elements with your custom components:

    // Instead of:
    <button className="px-4 py-2 bg-blue-600 text-white rounded">
      Submit
    </button>
    
    // Use:
    <Button variant="primary">
      Submit
    </Button>
    

### Use React Query for Data Fetching

React Query simplifies API calls and caching:

    import { useQuery, useMutation } from '@tanstack/react-query';
    import { api } from '../services/api';
    
    // Fetching data
    const { data, isLoading, error, refetch } = useQuery({
      queryKey: ['assessment', assessmentId],
      queryFn: async () => {
        const response = await api.get(`/assessments/${assessmentId}`);
        return response.data;
      },
      staleTime: 5 * 60 * 1000,  // Data stays fresh for 5 minutes
      refetchOnWindowFocus: false,  // Don't refetch when window regains focus
    });
    
    // Mutating data (POST, PUT, DELETE)
    const mutation = useMutation({
      mutationFn: async (newAssessment) => {
        return api.post('/assessments', newAssessment);
      },
      onSuccess: () => {
        // Invalidate and refetch
        queryClient.invalidateQueries({ queryKey: ['assessments'] });
      },
    });
    

### Use React Hook Form for Forms

Simplify form handling with validation:

    import { useForm } from 'react-hook-form';
    
    interface LoginForm {
      email: string;
      password: string;
    }
    
    const Login = () => {
      const { register, handleSubmit, formState: { errors } } = useForm<LoginForm>();
    
      const onSubmit = async (data: LoginForm) => {
        try {
          await api.post('/auth/login', data);
          navigate('/dashboard');
        } catch (error) {
          console.error('Login failed:', error);
        }
      };
    
      return (
        <form onSubmit={handleSubmit(onSubmit)}>
          <Input
            {...register('email', { 
              required: 'Email is required',
              pattern: {
                value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
                message: 'Invalid email address'
              }
            })}
            error={errors.email?.message}
          />
          
          <Input
            type="password"
            {...register('password', { 
              required: 'Password is required',
              minLength: {
                value: 8,
                message: 'Password must be at least 8 characters'
              }
            })}
            error={errors.password?.message}
          />
          
          <Button type="submit">Login</Button>
        </form>
      );
    };
    

* * *

9. Frontend Responsibilities (Clear Boundaries)
-----------------------------------------------

### What Frontend Team Delivers

#### 1. Figma to React Implementation

Convert all Figma designs into working React components:
*   Pixel-perfect implementation of designs
*   Responsive layouts (mobile, tablet, desktop)
*   Interactive states (hover, focus, disabled)
*   Animations and transitions

#### 2. Complete Page Flows

Build all user journeys:
*   Authentication (login, signup, password reset)
*   Onboarding (profile setup, preferences)
*   Assessment (multi-step forms, progress tracking)
*   Dashboard (data visualization, quick actions)
*   Recommendations (career cards, filtering, sorting)
*   Mentor system (search, profiles, messaging)

#### 3. API Integration

Integrate with backend using REST APIs:
*   Make HTTP requests using Axios
*   Handle loading states
*   Display error messages
*   Implement retry logic
*   Cache responses appropriately

#### 4. State Management

Manage application state:
*   User authentication state
*   Form data
*   UI state (modals, dropdowns, etc.)
*   Server data caching

### What Frontend Team Does NOT Do

Frontend developers do not work on:
*   **No SQL Queries**: No direct database access or writing SQL
*   **No Backend Logic**: No business rules, data processing, or algorithms
*   **No Database Migrations**: No schema changes or database management
*   **No Vector Storage**: No AI embeddings or vector database operations
*   **No AI/ML Logic**: No model training, inference, or data science tasks
Frontend communicates with backend only through HTTP requests.

* * *

10. Golden Rule: Frontend Independence
--------------------------------------

### Core Principle

**Frontend development does not wait for backend completion.**

### How We Achieve This

1.  **API Contract First**: Backend and frontend teams agree on API structure (endpoints, request/response formats) before implementation
    
2.  **Mock Everything**: Use MSW to create fake API responses matching the agreed contract
    
3.  **Develop in Parallel**: Frontend builds UI with mocks while backend builds real APIs
    
4.  **Seamless Integration**: When backend is ready, change the API URL - no code changes needed
    

### Example Workflow

**Week 1:**
*   Backend team designs API contracts (documents endpoints and data structures)
*   Frontend team creates MSW mocks based on contracts
*   Both teams start implementation simultaneously
**Week 2-3:**
*   Frontend team completes all UI using mock data
*   Backend team implements real APIs
**Week 4:**
*   Frontend switches from mock to real API
*   Integration testing begins
*   Bug fixes and refinements

### Benefits

*   **Faster Development**: No waiting for dependencies
*   **Early Testing**: UI can be tested and iterated quickly
*   **Parallel Work**: Maximum team efficiency
*   **Clear Contracts**: Forces teams to agree on interfaces upfront

* * *

Quick Reference: Common Commands
--------------------------------

### Project Setup

    # Create new React + TypeScript project
    npm create vite@latest frontend --template react-ts
    
    # Navigate to project
    cd frontend
    
    # Install dependencies
    npm install
    
    # Install routing, state management, and HTTP client
    npm install react-router-dom @tanstack/react-query axios
    
    # Install styling
    npm install -D tailwindcss postcss autoprefixer
    
    # Install form handling
    npm install react-hook-form
    
    # Install mocking and testing
    npm install -D msw vitest @testing-library/react
    
    # Initialize Tailwind CSS
    npx tailwindcss init -p
    
    # Initialize Mock Service Worker
    npx msw init ./public --save
    

### Development Commands

    # Start development server (with hot reload)
    npm run dev
    
    # Build for production
    npm run build
    
    # Preview production build locally
    npm run preview
    
    # Run tests
    npm run test
    
    # Run tests in watch mode
    npm run test:watch
    
    # Type check (TypeScript)
    npx tsc --noEmit
    

### Common Development Tasks

    # Install a new package
    npm install package-name
    
    # Install a dev dependency
    npm install -D package-name
    
    # Remove a package
    npm uninstall package-name
    
    # Update all packages
    npm update
    
    # Check for outdated packages
    npm outdated
    

* * *

Troubleshooting Common Issues
-----------------------------

### MSW Not Intercepting Requests

**Problem**: API calls go to real backend instead of mocks
**Solution**:
1.  Check that MSW is initialized before React renders
2.  Verify `worker.start()` is called in `main.tsx`
3.  Check browser console for MSW initialization messages

### CORS Errors

**Problem**: Browser blocks API requests
**Solution**:
*   In development with MSW: CORS doesn't apply (requests are intercepted)
*   With real backend: Backend must configure CORS headers
*   Add proxy in `vite.config.ts` as temporary workaround:

    export default defineConfig({
      server: {
        proxy: {
          '/api': {
            target: 'http://localhost:8000',
            changeOrigin: true,
          },
        },
      },
    });
    

### TypeScript Errors

**Problem**: Type errors in components
**Solution**:
1.  Define proper interfaces for all data structures
2.  Use proper typing for props and state
3.  Run `npx tsc --noEmit` to see all type errors

### Build Fails

**Problem**: Production build fails but dev works
**Solution**:
1.  Check for unused imports
2.  Fix all TypeScript errors
3.  Ensure all environment variables are defined
4.  Check for console.logs that reference undefined variables

* * *

Next Steps
----------

1.  **Set up your development environment** following steps 1-6
2.  **Create your first component** using the Button example
3.  **Set up routing** for your main pages
4.  **Configure MSW** with mock data
5.  **Build your first feature** (e.g., login page)
6.  **Test with mock API** until it works perfectly
7.  **Switch to real API** when backend is ready
Remember: The goal is to build a complete, working frontend independently. Use mocks liberally and don't wait for the backend!