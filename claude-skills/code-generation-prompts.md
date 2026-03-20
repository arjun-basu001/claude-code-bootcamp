# 💻 Code Generation Prompts: Effective Templates for Claude Code

**Master the art of prompting Claude for high-quality code generation**

---

## 📋 Table of Contents

1. [Prompting Principles](#prompting-principles)
2. [Project Setup Prompts](#project-setup-prompts)
3. [Backend Development Prompts](#backend-development-prompts)
4. [Frontend Development Prompts](#frontend-development-prompts)
5. [Database Design Prompts](#database-design-prompts)
6. [API Design Prompts](#api-design-prompts)
7. [Testing Prompts](#testing-prompts)
8. [Refactoring Prompts](#refactoring-prompts)
9. [Documentation Prompts](#documentation-prompts)
10. [Advanced Patterns](#advanced-patterns)

---

## 🎯 Prompting Principles

### The Anatomy of a Good Prompt

A well-structured prompt for code generation includes:

1. **Context**: What you're building and why
2. **Requirements**: Specific functionality needed
3. **Constraints**: Technology stack, patterns, limitations
4. **Examples**: Input/output examples or similar code
5. **Quality Criteria**: Performance, security, testing needs

### Template Structure

```
[CONTEXT]
I'm building [project description] using [tech stack].

[TASK]
I need to [specific task].

[REQUIREMENTS]
- Requirement 1
- Requirement 2
- Requirement 3

[CONSTRAINTS]
- Use [specific technology/pattern]
- Follow [coding standard]
- Include [specific feature]

[QUALITY CRITERIA]
- Include error handling
- Add TypeScript types
- Write unit tests
- Follow [security/performance] best practices
```

### Best Practices

✅ **DO:**
- Be specific about requirements
- Mention the tech stack explicitly
- Request error handling and edge cases
- Ask for explanations of complex logic
- Specify code style preferences
- Request tests alongside code

❌ **DON'T:**
- Be vague ("make it work")
- Assume Claude knows your entire codebase
- Skip mentioning important constraints
- Forget to specify the language/framework
- Ask for too many unrelated things at once

---

## 🚀 Project Setup Prompts

### 1. Initialize Full-Stack Project

```
I'm starting a new ecommerce application called MiniCart. I need to set up a full-stack project structure.

Tech Stack:
- Backend: Node.js with Express and TypeScript
- Frontend: React with TypeScript
- Database: PostgreSQL with Prisma ORM
- Testing: Jest

Please generate:
1. Project folder structure for both frontend and backend
2. package.json for both with all necessary dependencies
3. TypeScript configuration (tsconfig.json) for both
4. ESLint and Prettier configuration
5. .gitignore file
6. .env.example with required environment variables
7. Basic README with setup instructions

Follow modern best practices and include scripts for development, build, and testing.
```

### 2. Docker Setup

```
Create a Docker setup for my Node.js + React + PostgreSQL application.

Requirements:
- Dockerfile for backend (Node.js 18)
- Dockerfile for frontend (React with Nginx for production)
- docker-compose.yml for local development with:
  - Backend service
  - Frontend service
  - PostgreSQL database
  - Redis (optional, for caching)
- Include volume mounts for hot reloading in development
- Set up proper networking between services
- Include health checks

Provide both development and production configurations.
```

### 3. CI/CD Pipeline

```
Generate a GitHub Actions CI/CD pipeline for my full-stack application.

Requirements:
- Run on push to main and pull requests
- Backend workflow:
  - Install dependencies
  - Run linting
  - Run type checking
  - Run unit and integration tests
  - Build the application
- Frontend workflow:
  - Install dependencies
  - Run linting
  - Run type checking
  - Run tests
  - Build for production
- Deploy to Heroku (backend) and Vercel (frontend) on main branch
- Use caching for faster builds
- Run database migrations before deployment

Include proper secrets management and environment variables.
```

---

## 🔧 Backend Development Prompts

### 1. Authentication System

```
Implement a secure user authentication system for an Express.js API with TypeScript.

Requirements:
- User registration with email and password
- Login with JWT token generation (access + refresh tokens)
- Password hashing with bcrypt (10 salt rounds)
- Token refresh endpoint
- Logout functionality (token invalidation)
- Authentication middleware for protected routes
- Password validation (min 8 chars, uppercase, lowercase, number)
- Email validation
- Rate limiting for auth endpoints (5 attempts per 15 minutes)

Security:
- Follow OWASP guidelines
- Prevent timing attacks
- Secure token storage recommendations
- Input sanitization

Include:
- TypeScript interfaces for User and tokens
- Error handling with appropriate status codes
- Validation middleware
- Unit tests for all functions

Database: PostgreSQL with Prisma ORM
```

### 2. RESTful API Endpoints

```
Create RESTful API endpoints for product management in an ecommerce application.

Endpoints needed:
- GET /api/products - List products with pagination, filtering, sorting
- GET /api/products/:id - Get single product
- POST /api/products - Create product (admin only)
- PUT /api/products/:id - Update product (admin only)
- DELETE /api/products/:id - Soft delete product (admin only)

Features:
- Pagination (default 20 per page, max 100)
- Filtering by: category, price range, in-stock status
- Sorting by: price, name, created date (asc/desc)
- Search by name and description
- Input validation with Zod
- Role-based authorization (admin vs customer)
- Proper error handling
- Request logging

Tech Stack:
- Express.js with TypeScript
- PostgreSQL with Prisma
- JWT authentication

Include:
- Controller functions
- Service layer for business logic
- Validation schemas
- Middleware for auth and authorization
- TypeScript types/interfaces
- Integration tests
```

### 3. Complex Business Logic

```
Implement shopping cart functionality with complex business logic.

Operations:
1. Add item to cart
   - Validate product exists and is active
   - Check stock availability
   - Handle quantity limits (max 10 per item)
   - Merge with existing cart item if already present

2. Update cart item quantity
   - Validate new quantity against stock
   - Recalculate totals
   - Remove item if quantity is 0

3. Remove item from cart

4. Get cart with calculated totals
   - Subtotal
   - Tax (10%)
   - Shipping (flat $5, free over $50)
   - Total

5. Validate cart before checkout
   - Check all items still exist and are active
   - Verify stock availability
   - Update prices if changed
   - Remove unavailable items

Edge Cases:
- Handle concurrent cart updates
- Deal with price changes between add and checkout
- Handle out-of-stock scenarios
- Merge anonymous cart with user cart on login

Tech Stack: Express.js, TypeScript, PostgreSQL with Prisma

Include:
- Service layer with all business logic
- Database transactions where needed
- Comprehensive error handling
- TypeScript interfaces
- Unit tests for all edge cases
```

### 4. Database Transactions

```
Implement order creation with proper transaction handling.

Process:
1. Validate cart and calculate totals
2. Create order record
3. Create order items (snapshot product data)
4. Deduct inventory from products
5. Clear user's cart
6. Process payment (mocked)
7. Send confirmation (mocked)

Requirements:
- Use database transaction (all or nothing)
- Rollback on any failure
- Handle race conditions (concurrent orders)
- Lock inventory rows during update
- Validate stock availability within transaction
- Generate unique order number
- Proper error handling with specific error types

Tech Stack: PostgreSQL with Prisma, TypeScript

Include:
- Transaction implementation
- Error handling and rollback logic
- Inventory locking mechanism
- TypeScript types
- Integration tests with transaction scenarios
```

---

## ⚛️ Frontend Development Prompts

### 1. Component Architecture

```
Design a React component architecture for an ecommerce product listing page.

Components needed:
- ProductList (container)
- ProductGrid (layout)
- ProductCard (individual product)
- ProductFilters (sidebar)
- ProductSearch (search bar)
- Pagination (controls)
- LoadingState (skeleton)
- ErrorBoundary (error handling)

Requirements:
- Use TypeScript with proper prop types
- Implement React hooks (useState, useEffect, useCallback, useMemo)
- Fetch data from API with error handling
- Handle loading and error states
- Implement debounced search
- URL-based filtering (query parameters)
- Responsive design (mobile-first)
- Accessibility (ARIA labels, keyboard navigation)

State Management: React Context or Redux Toolkit
Styling: Tailwind CSS

Include:
- All component files with TypeScript
- Custom hooks for data fetching
- Type definitions
- Component tests with React Testing Library
```

### 2. Form Handling

```
Create a multi-step checkout form in React with comprehensive validation.

Steps:
1. Shipping Information
   - Full name, address, city, state, postal code, country, phone
2. Payment Information (mocked)
   - Card number, expiry date, CVV, cardholder name
3. Order Review
   - Display all information for confirmation

Requirements:
- Use React Hook Form for form management
- Zod for validation schemas
- Step navigation (next, back, progress indicator)
- Form state persistence (localStorage)
- Real-time validation with error messages
- Disable next button until current step is valid
- Submit to API on final step
- Handle API errors gracefully
- Loading state during submission
- Success redirect to confirmation page

Validation Rules:
- Email format
- Phone number format
- Postal code format by country
- Card number (Luhn algorithm for mock)
- Required fields

Tech Stack: React, TypeScript, React Hook Form, Zod, Tailwind CSS

Include:
- All form components
- Validation schemas
- Custom hooks for form state
- TypeScript types
- Component tests
```

### 3. State Management

```
Implement global state management for shopping cart in a React application.

Requirements:
- Use Redux Toolkit
- Cart state:
  - Items array (product, quantity, subtotal)
  - Totals (subtotal, tax, shipping, total)
  - Loading states
  - Error states
- Actions:
  - Add item to cart
  - Update item quantity
  - Remove item from cart
  - Clear cart
  - Fetch cart from API (for logged-in users)
  - Sync cart with backend
- Selectors:
  - Get cart items
  - Get cart totals
  - Get item count
  - Get item by product ID
- Middleware:
  - Sync cart to localStorage for anonymous users
  - Sync cart to API for logged-in users
  - Handle optimistic updates

Tech Stack: React, TypeScript, Redux Toolkit, RTK Query

Include:
- Redux slice with reducers and actions
- Selectors
- API integration with RTK Query
- TypeScript types
- Redux store configuration
- Unit tests for reducers and selectors
```

### 4. Data Fetching Patterns

```
Create a custom React hook for data fetching with advanced features.

Hook: useApi<T>(url: string, options?: RequestOptions)

Features:
- Generic TypeScript support
- Loading, error, and data states
- Automatic retries (3 attempts with exponential backoff)
- Request cancellation on unmount
- Caching with configurable TTL
- Refetch function
- Polling support (optional)
- Optimistic updates
- Error handling with specific error types
- Request deduplication

Options:
- method (GET, POST, PUT, DELETE)
- body
- headers
- retry config
- cache config
- polling interval

Include:
- Hook implementation
- TypeScript types and interfaces
- Usage examples
- Unit tests
- Integration with authentication (JWT tokens)
```

---

## 🗄️ Database Design Prompts

### 1. Schema Design

```
Design a PostgreSQL database schema for an ecommerce application.

Entities:
- Users (customers and admins)
- Categories
- Products
- Cart Items
- Orders
- Order Items

Requirements:
- Proper relationships (foreign keys)
- Indexes for performance
- Constraints (unique, not null, check)
- Timestamps (created_at, updated_at)
- Soft deletes where appropriate
- UUID primary keys
- JSONB fields for flexible data (product specs, addresses)

Specific Fields:
- Users: email, password_hash, first_name, last_name, role, is_active
- Products: name, slug, description, price, sku, stock_quantity, images (JSONB), specifications (JSONB), category_id
- Orders: order_number, user_id, status, subtotal, tax, shipping, total, shipping_address (JSONB), payment_status
- Order Items: order_id, product_id, product_snapshot (JSONB), quantity, unit_price, subtotal

Generate:
1. SQL CREATE TABLE statements
2. Indexes for frequently queried columns
3. Foreign key constraints
4. Check constraints for data integrity
5. Prisma schema (if using Prisma)
6. ER diagram description

Optimizations:
- Index strategy for common queries
- Partitioning recommendations for large tables
- Denormalization considerations
```

### 2. Migration Files

```
Create database migration files for the ecommerce schema.

Requirements:
- Use Prisma migrations (or raw SQL if preferred)
- Separate migrations for:
  1. Initial schema creation
  2. Seed data (categories, sample products, admin user)
  3. Indexes and constraints
- Idempotent migrations (can run multiple times safely)
- Rollback scripts for each migration
- Data migration for any schema changes

Seed Data:
- 5 categories (Electronics, Clothing, Home & Garden, Books, Sports)
- 50 sample products across categories
- 1 admin user (email: admin@minicart.com, password: Admin123!)
- 3 test customer accounts

Include:
- Migration files (up and down)
- Seed scripts
- Instructions for running migrations
- TypeScript types generated from schema
```

### 3. Query Optimization

```
Optimize this slow database query for product listing:

[Provide your slow query]

Current issues:
- Takes 2+ seconds with 10,000 products
- N+1 query problem with categories
- No pagination
- Full table scan

Requirements:
- Reduce query time to < 200ms
- Add proper indexes
- Implement efficient pagination
- Eager load relationships
- Use query builder (Prisma or raw SQL)
- Explain the optimization strategy

Provide:
1. Optimized query
2. Required indexes
3. EXPLAIN ANALYZE output interpretation
4. Before/after performance comparison
5. TypeScript implementation
```

---

## 🔌 API Design Prompts

### 1. API Structure

```
Design a RESTful API structure for the MiniCart ecommerce application.

Requirements:
- Follow REST conventions
- Consistent naming (plural nouns for collections)
- Proper HTTP methods (GET, POST, PUT, DELETE)
- Appropriate status codes
- Versioning strategy (v1)
- Error response format
- Success response format
- Pagination format
- Filtering and sorting conventions

Endpoint Categories:
- Authentication (/api/auth/*)
- Products (/api/products/*)
- Categories (/api/categories/*)
- Cart (/api/cart/*)
- Orders (/api/orders/*)
- Admin (/api/admin/*)
- Users (/api/users/*)

For each endpoint, specify:
- HTTP method
- URL pattern
- Request body schema
- Response schema
- Status codes
- Authentication requirements
- Rate limiting

Provide:
1. Complete API specification (OpenAPI/Swagger format)
2. Example requests and responses
3. Error handling conventions
4. Authentication flow
```

### 2. API Documentation

```
Generate comprehensive API documentation for the product endpoints.

Endpoints:
- GET /api/products
- GET /api/products/:id
- POST /api/products
- PUT /api/products/:id
- DELETE /api/products/:id

For each endpoint, document:
- Description and purpose
- Authentication requirements
- Request parameters (path, query, body)
- Request examples (curl, JavaScript fetch)
- Response schema with examples
- Possible error responses
- Rate limiting
- Notes and best practices

Format: Markdown with code examples

Include:
- Authentication section (how to obtain and use tokens)
- Common error codes and meanings
- Pagination explanation
- Filtering and sorting guide
- Postman collection (JSON)
```

---

## 🧪 Testing Prompts

### 1. Unit Tests

```
Generate comprehensive unit tests for this authentication service:

[Provide your code]

Requirements:
- Use Jest with TypeScript
- Test all functions
- Mock external dependencies (database, bcrypt, JWT)
- Test success cases
- Test error cases
- Test edge cases
- Achieve 100% code coverage
- Use descriptive test names
- Group related tests with describe blocks

Test Cases:
- User registration with valid data
- Registration fails with duplicate email
- Registration fails with invalid email
- Registration fails with weak password
- Password is hashed correctly
- Login succeeds with correct credentials
- Login fails with incorrect password
- Login fails with non-existent user
- JWT token is generated correctly
- Token refresh works
- Token refresh fails with invalid token

Include:
- Test file with all test cases
- Mock setup
- Test utilities
- Coverage report interpretation
```

### 2. Integration Tests

```
Create integration tests for the product API endpoints.

Endpoints to test:
- GET /api/products
- GET /api/products/:id
- POST /api/products (admin)
- PUT /api/products/:id (admin)
- DELETE /api/products/:id (admin)

Requirements:
- Use Jest + Supertest
- Test against real database (test database)
- Set up and tear down test data
- Test authentication and authorization
- Test all query parameters (pagination, filtering, sorting)
- Test validation errors
- Test success and error responses
- Verify database state after operations

Test Scenarios:
- List products with default pagination
- List products with custom pagination
- Filter products by category
- Filter products by price range
- Search products by name
- Sort products by price
- Get single product by ID
- Get non-existent product (404)
- Create product as admin (success)
- Create product as non-admin (403)
- Create product with invalid data (400)
- Update product as admin
- Delete product as admin

Include:
- Test setup and teardown
- Test data fixtures
- Helper functions for authentication
- All test cases
- Instructions for running tests
```

---

## 🔄 Refactoring Prompts

### 1. Code Improvement

```
Refactor this code to improve quality and maintainability:

[Provide your code]

Issues to address:
- Poor error handling
- Lack of type safety
- Repeated code (DRY violations)
- Poor naming
- Missing validation
- No separation of concerns
- Hard to test

Refactoring goals:
- Add TypeScript types
- Extract reusable functions
- Implement proper error handling
- Add input validation
- Separate business logic from controllers
- Make code testable
- Follow SOLID principles
- Add comments for complex logic

Provide:
1. Refactored code
2. Explanation of changes
3. Before/after comparison
4. Unit tests for refactored code
```

### 2. Performance Optimization

```
Optimize this React component for better performance:

[Provide your component]

Performance issues:
- Unnecessary re-renders
- Expensive calculations on every render
- Large bundle size
- Slow initial load
- Memory leaks

Optimization techniques to apply:
- React.memo for component memoization
- useMemo for expensive calculations
- useCallback for function memoization
- Code splitting with React.lazy
- Virtualization for long lists
- Debouncing for search inputs
- Proper dependency arrays
- Cleanup in useEffect

Provide:
1. Optimized component
2. Performance comparison (before/after)
3. Explanation of optimizations
4. Profiling recommendations
```

---

## 📚 Documentation Prompts

### 1. Code Documentation

```
Add comprehensive documentation to this code:

[Provide your code]

Requirements:
- JSDoc comments for all functions
- Explain parameters and return types
- Document complex logic
- Add usage examples
- Note any side effects
- Document error cases
- Add TypeScript types if missing

Format:
- Use JSDoc syntax
- Include @param, @returns, @throws, @example
- Keep comments concise but clear
- Update existing comments if outdated

Provide:
1. Fully documented code
2. Generated documentation (if using a doc generator)
```

### 2. README Generation

```
Create a comprehensive README for the MiniCart project.

Sections:
1. Project title and description
2. Features list
3. Tech stack
4. Prerequisites
5. Installation instructions
6. Environment variables
7. Running the application (dev and prod)
8. Running tests
9. Project structure
10. API documentation link
11. Contributing guidelines
12. License

Requirements:
- Clear and concise
- Step-by-step instructions
- Code examples where helpful
- Troubleshooting section
- Screenshots (placeholders)
- Badges (build status, coverage, etc.)

Format: Markdown with proper formatting
```

---

## 🚀 Advanced Patterns

### 1. Microservices Architecture

```
Design a microservices architecture for scaling the MiniCart application.

Services to create:
1. Auth Service (user authentication)
2. Product Service (product catalog)
3. Cart Service (shopping cart)
4. Order Service (order processing)
5. Payment Service (payment processing)
6. Notification Service (emails, SMS)

Requirements:
- Service communication (REST, gRPC, or message queue)
- API Gateway pattern
- Service discovery
- Shared database vs database per service
- Event-driven architecture for async operations
- Distributed transactions (Saga pattern)
- Monitoring and logging
- Fault tolerance and circuit breakers

Provide:
1. Architecture diagram description
2. Service boundaries and responsibilities
3. Communication patterns
4. Data consistency strategy
5. Deployment strategy (Docker, Kubernetes)
6. Sample implementation for one service
```

### 2. Real-time Features

```
Implement real-time order status updates using WebSockets.

Requirements:
- WebSocket server (Socket.io or native WebSockets)
- Client-side connection management
- Authentication for WebSocket connections
- Room-based messaging (user-specific updates)
- Reconnection logic with exponential backoff
- Heartbeat/ping-pong for connection health
- Graceful degradation (fallback to polling)
- Scale across multiple servers (Redis adapter)

Events:
- order:created
- order:status_updated
- order:shipped
- order:delivered

Tech Stack: Node.js, Socket.io, React, TypeScript

Provide:
1. WebSocket server implementation
2. Client-side hook for WebSocket connection
3. Authentication middleware
4. Event handlers
5. Reconnection logic
6. Testing strategy for real-time features
```

### 3. Caching Strategy

```
Implement a comprehensive caching strategy for the MiniCart API.

Caching Layers:
1. Application-level caching (Redis)
2. Database query caching
3. HTTP caching (ETags, Cache-Control headers)
4. CDN caching for static assets

Data to cache:
- Product listings (5 min TTL)
- Individual products (10 min TTL)
- Categories (1 hour TTL)
- User cart (session-based)
- Search results (5 min TTL)

Requirements:
- Redis integration
- Cache invalidation strategy
- Cache warming for popular products
- Cache-aside pattern
- Distributed caching for multiple servers
- Cache hit/miss metrics
- Graceful degradation if cache is down

Tech Stack: Node.js, Redis, TypeScript

Provide:
1. Redis client setup
2. Caching middleware
3. Cache utility functions (get, set, delete, invalidate)
4. Cache invalidation on data updates
5. Monitoring and metrics
6. Configuration for different environments
```

---

## 💡 Tips for Effective Prompting

### Iterative Refinement

1. **Start Broad, Then Narrow**
   ```
   First prompt: "Create a user authentication system"
   Follow-up: "Add rate limiting to prevent brute force attacks"
   Follow-up: "Implement refresh token rotation"
   ```

2. **Ask for Explanations**
   ```
   "Explain why you chose this approach over alternatives"
   "What are the trade-offs of this implementation?"
   "How would this scale to 1 million users?"
   ```

3. **Request Alternatives**
   ```
   "Show me 3 different ways to implement this feature"
   "What's a simpler version of this for an MVP?"
   "How would you implement this with [alternative technology]?"
   ```

### Context Building

```
Provide context in your prompts:

"I'm building an ecommerce API. I already have:
- Express.js server with TypeScript
- PostgreSQL database with Prisma
- JWT authentication
- User and Product models

Now I need to add shopping cart functionality that:
- [specific requirements]

The cart should integrate with my existing auth middleware and follow the same patterns as my product endpoints."
```

### Asking for Best Practices

```
"Implement [feature] following:
- SOLID principles
- Clean Code practices
- Security best practices (OWASP Top 10)
- Performance optimization
- Accessibility standards (WCAG 2.1)

Explain any trade-offs or decisions made."
```

---

## 🎯 Practice Exercises

### Exercise 1: Improve This Prompt

**Bad Prompt:**
```
Make a login page
```

**Your Task:** Rewrite this prompt to be specific and effective.

**Good Prompt Example:**
```
Create a login page component for a React application with TypeScript.

Requirements:
- Email and password inputs
- Form validation (email format, required fields)
- Submit to POST /api/auth/login
- Display error messages from API
- Loading state during submission
- Redirect to dashboard on success
- "Forgot password" link
- "Remember me" checkbox
- Responsive design with Tailwind CSS
- Accessibility (ARIA labels, keyboard navigation)

Include:
- React component with TypeScript
- Form handling with React Hook Form
- API integration
- Error handling
- Component tests
```

### Exercise 2: Debug This Prompt

Identify what's wrong with this prompt and fix it:

```
Create an API that does everything for my ecommerce site. Make it fast and secure. Use the latest technologies.
```

**Issues:**
- Too vague ("everything")
- No specific requirements
- No tech stack specified
- No clear deliverables

---

## 📝 Prompt Templates Cheat Sheet

### Quick Reference

```
# New Feature
"Implement [feature] for [project] using [tech stack].

Requirements:
- [requirement 1]
- [requirement 2]

Include [tests/docs/types] and follow [best practices]."

# Bug Fix
"This code has [issue]. Fix it while:
- Maintaining [existing functionality]
- Adding [improvements]
- Following [patterns]"

# Refactoring
"Refactor this code to:
- Improve [aspect]
- Follow [principle]
- Make it [quality]

[Provide code]"

# Optimization
"Optimize this [code/query/component] for:
- [Performance metric]
- [Resource usage]

Current issues: [list issues]
Target: [specific goal]"

# Documentation
"Document this code with:
- [Documentation type]
- [Specific sections]
- [Format]

[Provide code]"
```

---

**Remember:** The quality of Claude's output is directly related to the quality of your prompts. Be specific, provide context, and don't hesitate to iterate!

Use these templates as starting points and adapt them to your specific needs. Happy coding! 🚀
