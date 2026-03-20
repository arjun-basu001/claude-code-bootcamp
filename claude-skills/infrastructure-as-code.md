# 🏗️ Infrastructure as Code: Templates and Examples with Claude

**Master deployment and infrastructure setup with AI assistance**

---

## 📋 Table of Contents

1. [IaC Fundamentals](#iac-fundamentals)
2. [Docker & Containerization](#docker--containerization)
3. [Docker Compose](#docker-compose)
4. [CI/CD Pipelines](#cicd-pipelines)
5. [Cloud Deployment](#cloud-deployment)
6. [Environment Configuration](#environment-configuration)
7. [Monitoring & Logging](#monitoring--logging)
8. [Security & Secrets](#security--secrets)
9. [Scaling & Performance](#scaling--performance)
10. [IaC Prompts Library](#iac-prompts-library)

---

## 🎯 IaC Fundamentals

### What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through code rather than manual processes.

**Benefits:**
- ✅ Version control for infrastructure
- ✅ Reproducible environments
- ✅ Automated deployments
- ✅ Consistency across environments
- ✅ Easy rollbacks
- ✅ Documentation through code

### IaC Tools

- **Containerization**: Docker, Docker Compose
- **CI/CD**: GitHub Actions, GitLab CI, Jenkins
- **Cloud Platforms**: AWS, Google Cloud, Azure, Heroku
- **Orchestration**: Kubernetes, Docker Swarm
- **Configuration**: Terraform, Ansible

---

## 🐳 Docker & Containerization

### Dockerfile Prompt Template

```
Generate a Dockerfile for my [application type].

Application:
- Language/Runtime: [Node.js, Python, etc.]
- Framework: [Express, React, etc.]
- Dependencies: [list key dependencies]
- Build process: [if applicable]

Requirements:
- Use official base image
- Multi-stage build (if applicable)
- Optimize for size
- Security best practices
- Non-root user
- Health check
- Proper layer caching

Environment: [development/production]

Include:
1. Dockerfile with comments
2. .dockerignore file
3. Build and run commands
4. Explanation of optimization choices
```

### Example: Node.js Backend Dockerfile

**Prompt:**
```
Generate a production-ready Dockerfile for my Node.js Express API.

Details:
- Node.js 18
- TypeScript (needs compilation)
- Uses Prisma (needs generation)
- Port 3000
- Environment variables from .env

Requirements:
- Multi-stage build
- Minimize image size
- Security best practices
- Run as non-root user
- Include health check
- Optimize layer caching for faster rebuilds

Also provide:
- .dockerignore
- Build command
- Run command
```

**Expected Output:**
```dockerfile
# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY prisma ./prisma/

# Install dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# Copy source code
COPY . .

# Generate Prisma client and build TypeScript
RUN npx prisma generate && \
    npm run build

# Production stage
FROM node:18-alpine

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy built application
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/prisma ./prisma
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

# Start application
CMD ["node", "dist/index.js"]
```

### Example: React Frontend Dockerfile

**Prompt:**
```
Generate a production Dockerfile for my React application.

Details:
- React 18 with TypeScript
- Vite as build tool
- Needs to serve static files
- Use Nginx for serving

Requirements:
- Multi-stage build (build stage + nginx stage)
- Optimize for size
- Nginx configuration for SPA routing
- Security headers
- Gzip compression

Provide:
- Dockerfile
- nginx.conf
- .dockerignore
- Build and run commands
```

---

## 🐙 Docker Compose

### Docker Compose Prompt Template

```
Generate a docker-compose.yml for my application.

Services needed:
- [Service 1: e.g., Backend API]
- [Service 2: e.g., Frontend]
- [Service 3: e.g., Database]
- [Service 4: e.g., Redis]

Requirements:
- Development environment
- Hot reloading where applicable
- Volume mounts for development
- Environment variables
- Service dependencies
- Health checks
- Networking
- Persistent data volumes

Include:
1. docker-compose.yml
2. .env.example
3. Instructions to run
4. Explanation of configuration
```

### Example: Full-Stack Application

**Prompt:**
```
Generate a docker-compose.yml for my MiniCart ecommerce application.

Services:
1. Backend (Node.js + Express + TypeScript)
   - Port 3000
   - Depends on database
   - Hot reload with nodemon
   - Environment variables from .env

2. Frontend (React + Vite)
   - Port 5173
   - Hot reload
   - Proxy API requests to backend

3. Database (PostgreSQL)
   - Port 5432
   - Persistent volume
   - Initial database creation

4. Redis (for caching)
   - Port 6379
   - Persistent volume

Requirements:
- Development environment
- Volume mounts for code (hot reload)
- Persistent volumes for data
- Health checks
- Proper service dependencies
- Network for inter-service communication

Also provide:
- .env.example with all required variables
- Commands to start/stop
- Database initialization script
```

**Expected Output:**
```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:password@db:5432/minicart
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=${JWT_SECRET}
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    command: npm run dev
    networks:
      - minicart-network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    ports:
      - "5173:5173"
    environment:
      - VITE_API_URL=http://localhost:3000
    volumes:
      - ./frontend:/app
      - /app/node_modules
    depends_on:
      - backend
    command: npm run dev
    networks:
      - minicart-network

  db:
    image: postgres:14-alpine
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=minicart
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./backend/prisma/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - minicart-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes
    networks:
      - minicart-network

volumes:
  postgres-data:
  redis-data:

networks:
  minicart-network:
    driver: bridge
```

---

## 🔄 CI/CD Pipelines

### GitHub Actions Prompt Template

```
Generate a GitHub Actions workflow for my application.

Application: [description]
Language/Framework: [Node.js, Python, etc.]

Workflow triggers:
- [ ] Push to main
- [ ] Pull requests
- [ ] Manual trigger
- [ ] Scheduled

Steps needed:
1. Checkout code
2. Setup environment
3. Install dependencies
4. Run linting
5. Run type checking
6. Run tests
7. Build application
8. Deploy (if main branch)

Deployment target: [Heroku, Vercel, AWS, etc.]

Requirements:
- Caching for faster builds
- Run tests in parallel if possible
- Only deploy on main branch
- Use secrets for sensitive data
- Notify on failure

Include:
1. Complete workflow file
2. Required secrets documentation
3. Badge for README
```

### Example: Full-Stack CI/CD

**Prompt:**
```
Generate GitHub Actions workflows for my MiniCart application.

Repositories:
- Monorepo with /backend and /frontend directories

Backend (Node.js + TypeScript):
- Install dependencies
- Run ESLint
- Run TypeScript type checking
- Run unit tests
- Run integration tests (needs test database)
- Build
- Deploy to Heroku (main branch only)

Frontend (React + TypeScript):
- Install dependencies
- Run ESLint
- Run TypeScript type checking
- Run tests
- Build
- Deploy to Vercel (main branch only)

Requirements:
- Run backend and frontend jobs in parallel
- Cache node_modules
- Use test database for integration tests
- Only deploy if all tests pass
- Different workflows for PR vs main branch

Provide:
1. Workflow files
2. Required secrets list
3. Setup instructions
```

**Expected Output:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  backend:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: minicart_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json
      
      - name: Install dependencies
        working-directory: ./backend
        run: npm ci
      
      - name: Run linting
        working-directory: ./backend
        run: npm run lint
      
      - name: Run type checking
        working-directory: ./backend
        run: npm run type-check
      
      - name: Run unit tests
        working-directory: ./backend
        run: npm run test:unit
      
      - name: Run integration tests
        working-directory: ./backend
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/minicart_test
        run: |
          npx prisma migrate deploy
          npm run test:integration
      
      - name: Build
        working-directory: ./backend
        run: npm run build
      
      - name: Deploy to Heroku
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        uses: akhileshns/heroku-deploy@v3.12.12
        with:
          heroku_api_key: ${{secrets.HEROKU_API_KEY}}
          heroku_app_name: ${{secrets.HEROKU_APP_NAME}}
          heroku_email: ${{secrets.HEROKU_EMAIL}}
          appdir: backend

  frontend:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      
      - name: Install dependencies
        working-directory: ./frontend
        run: npm ci
      
      - name: Run linting
        working-directory: ./frontend
        run: npm run lint
      
      - name: Run type checking
        working-directory: ./frontend
        run: npm run type-check
      
      - name: Run tests
        working-directory: ./frontend
        run: npm run test
      
      - name: Build
        working-directory: ./frontend
        env:
          VITE_API_URL: ${{secrets.API_URL}}
        run: npm run build
      
      - name: Deploy to Vercel
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{secrets.VERCEL_TOKEN}}
          vercel-org-id: ${{secrets.VERCEL_ORG_ID}}
          vercel-project-id: ${{secrets.VERCEL_PROJECT_ID}}
          working-directory: ./frontend
```

---

## ☁️ Cloud Deployment

### Heroku Deployment

**Prompt:**
```
Generate deployment configuration for Heroku.

Application: Node.js + Express + PostgreSQL

Requirements:
- Procfile
- Database migrations on deploy
- Environment variables setup
- Buildpacks configuration
- Release phase commands

Provide:
1. Procfile
2. app.json (for review apps)
3. Deployment commands
4. Environment variables list
5. Post-deployment steps
```

### Vercel Deployment

**Prompt:**
```
Generate Vercel deployment configuration for my React app.

Application: React + Vite + TypeScript

Requirements:
- vercel.json configuration
- Build settings
- Environment variables
- Redirects for SPA routing
- Custom headers (security)

Provide:
1. vercel.json
2. Deployment commands
3. Environment variables setup
4. Custom domain configuration
```

### AWS Deployment

**Prompt:**
```
Generate AWS deployment configuration for my application.

Application: [description]

AWS Services:
- [ ] EC2
- [ ] ECS (Docker)
- [ ] RDS (Database)
- [ ] S3 (Static files)
- [ ] CloudFront (CDN)
- [ ] Route 53 (DNS)

Requirements:
- Infrastructure as code (CloudFormation or Terraform)
- Auto-scaling
- Load balancing
- SSL/TLS certificates
- Monitoring and logging

Provide:
1. Infrastructure code
2. Deployment scripts
3. Configuration files
4. Setup instructions
```

---

## ⚙️ Environment Configuration

### Environment Variables Management

**Prompt:**
```
Generate environment configuration for my application.

Environments:
- Development
- Staging
- Production

Variables needed:
- Database connection
- API keys
- JWT secrets
- External service URLs
- Feature flags

Provide:
1. .env.example with all variables
2. .env.development
3. .env.production (template)
4. Documentation for each variable
5. Validation script
6. Loading strategy in code
```

### Configuration Validation

**Prompt:**
```
Generate a configuration validation script.

Requirements:
- Check all required environment variables are set
- Validate format (URLs, emails, etc.)
- Check for common mistakes
- Provide helpful error messages
- Run on application startup

Language: [TypeScript, JavaScript, etc.]

Provide:
1. Validation script
2. Type definitions
3. Error messages
4. Usage instructions
```

---

## 📊 Monitoring & Logging

### Logging Setup

**Prompt:**
```
Set up structured logging for my application.

Application: [Node.js, Python, etc.]

Requirements:
- Structured JSON logs
- Different log levels (debug, info, warn, error)
- Request logging (HTTP)
- Error logging with stack traces
- Performance logging
- Correlation IDs for request tracing
- Log rotation
- Environment-specific configuration

Logging service: [Winston, Pino, etc.]

Provide:
1. Logger configuration
2. Middleware for request logging
3. Error logging utility
4. Usage examples
5. Log format specification
```

### Health Checks

**Prompt:**
```
Implement health check endpoints for my application.

Application: [description]

Checks needed:
- Basic liveness check
- Readiness check (dependencies ready)
- Database connectivity
- External API connectivity
- Disk space
- Memory usage

Requirements:
- /health endpoint (basic)
- /health/ready endpoint (detailed)
- JSON response format
- Appropriate status codes
- Timeout handling

Provide:
1. Health check implementation
2. Endpoint routes
3. Response format
4. Usage in Docker/Kubernetes
```

---

## 🔒 Security & Secrets

### Secrets Management

**Prompt:**
```
Implement secure secrets management for my application.

Secrets to manage:
- Database credentials
- API keys
- JWT secrets
- OAuth credentials

Environment: [Development, Production]

Options:
- [ ] Environment variables
- [ ] AWS Secrets Manager
- [ ] HashiCorp Vault
- [ ] Docker secrets

Requirements:
- Secure storage
- Rotation strategy
- Access control
- Audit logging
- Development vs production approach

Provide:
1. Secrets management setup
2. Access code
3. Rotation scripts
4. Best practices documentation
```

### Security Headers

**Prompt:**
```
Implement security headers for my web application.

Application: [Express, Nginx, etc.]

Headers needed:
- Content Security Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- X-XSS-Protection
- Referrer-Policy
- Permissions-Policy

Provide:
1. Middleware/configuration
2. Explanation of each header
3. Recommended values
4. Testing instructions
```

---

## 📈 Scaling & Performance

### Load Balancing

**Prompt:**
```
Set up load balancing for my application.

Application: [description]
Expected traffic: [requests per second]

Load balancer: [Nginx, AWS ALB, etc.]

Requirements:
- Distribute traffic across multiple instances
- Health checks
- SSL termination
- Session persistence (if needed)
- Rate limiting
- Caching

Provide:
1. Load balancer configuration
2. Backend configuration
3. Health check setup
4. SSL configuration
5. Scaling strategy
```

### Caching Strategy

**Prompt:**
```
Implement a caching strategy for my application.

Application: [description]

Caching layers:
- [ ] Application cache (Redis)
- [ ] Database query cache
- [ ] HTTP cache (CDN)
- [ ] Browser cache

Data to cache:
- [List data types]

Requirements:
- Cache invalidation strategy
- TTL configuration
- Cache warming
- Fallback on cache miss
- Monitoring cache hit rates

Provide:
1. Redis setup
2. Caching middleware
3. Cache utility functions
4. Invalidation logic
5. Configuration
```

---

## 📚 IaC Prompts Library

### Quick Dockerfile

```
Generate a Dockerfile for [application type] with [requirements].

Optimize for [size/speed/security].
```

### Quick Docker Compose

```
Generate docker-compose.yml for:
- [Service 1]
- [Service 2]
- [Service 3]

Development environment with hot reload.
```

### Quick CI/CD

```
Generate [GitHub Actions/GitLab CI] workflow for [application].

Steps: lint, test, build, deploy to [platform].
```

### Quick Deployment

```
How do I deploy [application] to [platform]?

Provide step-by-step instructions and configuration files.
```

### Infrastructure Debugging

```
My [Docker/CI/deployment] is failing with this error:

[Error message]

Configuration:
[Paste configuration]

Help me fix it.
```

---

## 🎯 IaC Best Practices

### General Principles

1. **Version Everything**: All infrastructure code in version control
2. **Environment Parity**: Dev, staging, and prod should be similar
3. **Immutable Infrastructure**: Replace, don't modify
4. **Automate Everything**: No manual steps
5. **Security First**: Secrets management, least privilege
6. **Monitor and Log**: Observability from day one
7. **Document**: README, comments, diagrams

### Docker Best Practices

- Use official base images
- Multi-stage builds for smaller images
- Run as non-root user
- Use .dockerignore
- Layer caching optimization
- Health checks
- Security scanning

### CI/CD Best Practices

- Fast feedback (parallel jobs)
- Fail fast (run quick tests first)
- Caching for speed
- Secrets management
- Deployment gates
- Rollback strategy
- Notifications

---

## 🎓 IaC Exercises

### Exercise 1: Containerize Your App

1. Create Dockerfile for your application
2. Create docker-compose.yml with all services
3. Test locally
4. Optimize image size
5. Add health checks

### Exercise 2: Set Up CI/CD

1. Create GitHub Actions workflow
2. Add linting and testing
3. Add deployment step
4. Test with a pull request
5. Deploy to production

### Exercise 3: Deploy to Cloud

1. Choose a cloud platform
2. Set up infrastructure
3. Deploy your application
4. Configure custom domain
5. Set up monitoring

---

## 💡 IaC Tips

### General Tips

1. **Start Simple**: Basic setup first, optimize later
2. **Test Locally**: Docker Compose before cloud deployment
3. **Automate Early**: CI/CD from the beginning
4. **Monitor Everything**: Logs, metrics, alerts
5. **Document**: Future you will thank you
6. **Security**: Never commit secrets

### Claude-Specific Tips

1. **Be Specific**: Mention exact tools and versions
2. **Provide Context**: Share your stack and requirements
3. **Ask for Explanations**: Understand the configuration
4. **Request Alternatives**: Compare different approaches
5. **Iterate**: Start basic, then add complexity
6. **Ask for Best Practices**: Learn industry standards

---

**Remember:** Infrastructure as Code is about automation, reproducibility, and reliability. Use Claude to accelerate setup, but always understand what your infrastructure is doing!

Happy deploying! 🚀
