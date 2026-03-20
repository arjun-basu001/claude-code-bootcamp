# 🛒 MiniCart: Ecommerce Application Specification

**Complete Technical Specification for the Claude Code Bootcamp Project**

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Technical Stack](#technical-stack)
3. [Feature Requirements](#feature-requirements)
4. [Database Schema](#database-schema)
5. [API Endpoints](#api-endpoints)
6. [User Stories](#user-stories)
7. [UI/UX Requirements](#uiux-requirements)
8. [Security Considerations](#security-considerations)
9. [Testing Requirements](#testing-requirements)
10. [Performance Requirements](#performance-requirements)
11. [Deployment Architecture](#deployment-architecture)

---

## 🎯 Project Overview

### Purpose
MiniCart is a fully-functional ecommerce platform designed to demonstrate modern web development practices and AI-assisted development workflows. It serves as the practical project for the Claude Code Bootcamp.

### Goals
- Build a production-ready ecommerce application
- Implement industry-standard security practices
- Create an intuitive user experience
- Demonstrate scalable architecture
- Practice AI-assisted development with Claude Code

### Scope
**In Scope:**
- User authentication and authorization
- Product catalog management
- Shopping cart functionality
- Order processing with mocked payments
- Admin dashboard
- Responsive web interface
- RESTful API
- Automated testing

**Out of Scope (Future Enhancements):**
- Real payment gateway integration
- Email notifications
- Product reviews and ratings
- Wishlist functionality
- Advanced analytics
- Mobile native apps
- Multi-language support

---

## 🛠️ Technical Stack

### Recommended Stack (Flexible)

#### Backend
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express.js or Fastify
- **Database**: PostgreSQL 14+ (or MongoDB for NoSQL preference)
- **ORM**: Prisma (for PostgreSQL) or Mongoose (for MongoDB)
- **Authentication**: JWT (jsonwebtoken) + bcrypt
- **Validation**: Zod or Joi
- **Testing**: Jest + Supertest

#### Frontend
- **Framework**: React 18+ with TypeScript
- **Routing**: React Router v6
- **State Management**: Redux Toolkit or Zustand
- **Styling**: Tailwind CSS or Styled Components
- **HTTP Client**: Axios or Fetch API
- **Forms**: React Hook Form + Zod
- **Testing**: Jest + React Testing Library

#### DevOps & Tools
- **Containerization**: Docker + Docker Compose
- **CI/CD**: GitHub Actions or GitLab CI
- **Code Quality**: ESLint + Prettier
- **Version Control**: Git
- **API Documentation**: Swagger/OpenAPI (optional)

#### Deployment Options
- **Backend**: Heroku, Railway, Render, AWS EC2/ECS
- **Frontend**: Vercel, Netlify, AWS S3 + CloudFront
- **Database**: Heroku Postgres, AWS RDS, Supabase

### Alternative Stacks
Feel free to use alternative technologies:
- **Backend**: Python (Flask/FastAPI), Go, Java (Spring Boot)
- **Frontend**: Vue.js, Svelte, Next.js
- **Database**: MySQL, SQLite (for development)

---

## ✨ Feature Requirements

### 1. User Authentication & Authorization

#### Registration
- Users can create accounts with email and password
- Required fields: email, password, first name, last name
- Email validation and uniqueness check
- Password strength requirements (min 8 chars, uppercase, lowercase, number)
- Automatic login after successful registration

#### Login
- Email and password authentication
- JWT token generation (access token + refresh token)
- Token expiration: access token (15 min), refresh token (7 days)
- "Remember me" functionality
- Failed login attempt tracking (rate limiting)

#### Password Management
- Change password (requires current password)
- Password reset flow (optional: can be mocked)

#### Authorization Roles
- **Customer**: Default role, can browse and purchase
- **Admin**: Can manage products, view all orders, access analytics

### 2. Product Catalog

#### Product Listing
- Display products in grid layout
- Show: image, name, price, brief description
- Pagination (20 products per page)
- Sort options: price (low to high, high to low), name (A-Z, Z-A), newest
- Filter by:
  - Category (Electronics, Clothing, Home & Garden, Books, etc.)
  - Price range (slider or input)
  - Availability (in stock only)

#### Product Search
- Search by product name and description
- Real-time search suggestions (optional)
- Display search results with same filtering/sorting options

#### Product Details
- Full product information:
  - Name, description, price
  - Multiple images (gallery)
  - Category
  - Stock quantity
  - SKU
  - Specifications (key-value pairs)
- "Add to Cart" button
- Quantity selector
- Stock availability indicator

### 3. Shopping Cart

#### Cart Operations
- Add product to cart (with quantity)
- Update item quantity
- Remove item from cart
- Clear entire cart
- View cart summary

#### Cart Persistence
- Anonymous users: Store cart in localStorage
- Logged-in users: Store cart in database
- Merge carts when anonymous user logs in

#### Cart Display
- List all cart items with:
  - Product image, name
  - Unit price
  - Quantity controls (+/-)
  - Subtotal per item
  - Remove button
- Cart summary:
  - Subtotal
  - Tax (calculated at 10%)
  - Shipping (flat rate: $5, free over $50)
  - Total

#### Cart Validation
- Check stock availability before checkout
- Update prices if changed
- Remove out-of-stock items with notification

### 4. Checkout & Order Processing

#### Checkout Flow
1. **Cart Review**: Display cart items and totals
2. **Shipping Information**: Collect address
3. **Payment Information**: Mocked payment form
4. **Order Review**: Final confirmation
5. **Order Confirmation**: Success page with order number

#### Shipping Information
- Required fields:
  - Full name
  - Address line 1
  - Address line 2 (optional)
  - City
  - State/Province
  - Postal code
  - Country
  - Phone number

#### Payment Processing (Mocked)
- Display payment form (card number, expiry, CVV)
- Mock validation (any 16-digit number accepted)
- Simulate processing delay (2 seconds)
- Random success/failure (95% success rate for testing)

#### Order Creation
- Generate unique order number
- Store order with:
  - User ID
  - Order items (snapshot of products at purchase time)
  - Shipping address
  - Payment status
  - Order status
  - Timestamps
- Deduct inventory from stock
- Clear user's cart

#### Order Status
- **Pending**: Payment processing
- **Confirmed**: Payment successful
- **Processing**: Being prepared
- **Shipped**: On the way
- **Delivered**: Completed
- **Cancelled**: Order cancelled

### 5. User Dashboard

#### Profile Management
- View and edit profile information
- Change password
- View account creation date

#### Order History
- List all past orders
- Display: order number, date, total, status
- Click to view order details:
  - Items ordered
  - Shipping address
  - Order timeline
  - Invoice (optional)

### 6. Admin Dashboard

#### Product Management
- **List Products**: Table view with search and filters
- **Add Product**: Form with all product fields
- **Edit Product**: Update existing product
- **Delete Product**: Soft delete (mark as inactive)
- **Bulk Operations**: Import products from CSV (optional)

#### Order Management
- **View All Orders**: Filterable table
- **Order Details**: Full order information
- **Update Order Status**: Change status with notes
- **Search Orders**: By order number, customer email, date range

#### Analytics Dashboard
- **Sales Metrics**:
  - Total revenue (today, this week, this month)
  - Number of orders
  - Average order value
- **Product Metrics**:
  - Top selling products
  - Low stock alerts
- **User Metrics**:
  - New registrations
  - Active users
- **Charts**: Line chart for sales over time, pie chart for category distribution

#### User Management
- List all users
- View user details and order history
- Deactivate/activate user accounts
- Promote users to admin (optional)

---

## 🗄️ Database Schema

### Entity Relationship Diagram

```
Users (1) ----< (M) Orders
Users (1) ----< (M) CartItems
Products (1) ----< (M) CartItems
Products (1) ----< (M) OrderItems
Orders (1) ----< (M) OrderItems
Categories (1) ----< (M) Products
```

### Tables

#### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  role VARCHAR(20) DEFAULT 'customer', -- 'customer' or 'admin'
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

#### categories
```sql
CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_categories_slug ON categories(slug);
```

#### products
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  sku VARCHAR(100) UNIQUE NOT NULL,
  stock_quantity INTEGER DEFAULT 0,
  images JSONB, -- Array of image URLs
  specifications JSONB, -- Key-value pairs
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_price ON products(price);
CREATE INDEX idx_products_active ON products(is_active);
```

#### cart_items
```sql
CREATE TABLE cart_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, product_id)
);

CREATE INDEX idx_cart_items_user ON cart_items(user_id);
```

#### orders
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_number VARCHAR(50) UNIQUE NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  status VARCHAR(20) DEFAULT 'pending', -- pending, confirmed, processing, shipped, delivered, cancelled
  subtotal DECIMAL(10, 2) NOT NULL,
  tax DECIMAL(10, 2) NOT NULL,
  shipping DECIMAL(10, 2) NOT NULL,
  total DECIMAL(10, 2) NOT NULL,
  shipping_address JSONB NOT NULL, -- Full address object
  payment_status VARCHAR(20) DEFAULT 'pending', -- pending, completed, failed
  payment_method VARCHAR(50), -- 'credit_card' (mocked)
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_number ON orders(order_number);
CREATE INDEX idx_orders_created ON orders(created_at);
```

#### order_items
```sql
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID REFERENCES products(id) ON DELETE SET NULL,
  product_snapshot JSONB NOT NULL, -- Store product details at time of purchase
  quantity INTEGER NOT NULL,
  unit_price DECIMAL(10, 2) NOT NULL,
  subtotal DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_order_items_order ON order_items(order_id);
```

### Seed Data Requirements

- **Categories**: At least 5 categories (Electronics, Clothing, Home & Garden, Books, Sports)
- **Products**: At least 50 products across categories
- **Users**: 1 admin user, 3-5 test customer accounts
- **Orders**: 10-20 sample orders for testing

---

## 🔌 API Endpoints

### Authentication Endpoints

#### POST /api/auth/register
**Description**: Register a new user

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response** (201):
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "customer"
  },
  "accessToken": "jwt_token",
  "refreshToken": "refresh_token"
}
```

#### POST /api/auth/login
**Description**: Authenticate user

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123"
}
```

**Response** (200):
```json
{
  "user": { /* user object */ },
  "accessToken": "jwt_token",
  "refreshToken": "refresh_token"
}
```

#### POST /api/auth/refresh
**Description**: Refresh access token

**Request Body**:
```json
{
  "refreshToken": "refresh_token"
}
```

**Response** (200):
```json
{
  "accessToken": "new_jwt_token"
}
```

#### POST /api/auth/logout
**Description**: Logout user (invalidate refresh token)

**Headers**: `Authorization: Bearer {token}`

**Response** (200):
```json
{
  "message": "Logged out successfully"
}
```

### Product Endpoints

#### GET /api/products
**Description**: Get paginated product list

**Query Parameters**:
- `page` (number, default: 1)
- `limit` (number, default: 20, max: 100)
- `category` (string, optional)
- `minPrice` (number, optional)
- `maxPrice` (number, optional)
- `search` (string, optional)
- `sortBy` (string: 'price' | 'name' | 'createdAt')
- `sortOrder` (string: 'asc' | 'desc')
- `inStock` (boolean, optional)

**Response** (200):
```json
{
  "products": [
    {
      "id": "uuid",
      "name": "Product Name",
      "slug": "product-name",
      "description": "Description",
      "price": 29.99,
      "images": ["url1", "url2"],
      "category": {
        "id": "uuid",
        "name": "Electronics"
      },
      "stockQuantity": 50,
      "isActive": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  }
}
```

#### GET /api/products/:id
**Description**: Get single product details

**Response** (200):
```json
{
  "id": "uuid",
  "name": "Product Name",
  "slug": "product-name",
  "description": "Full description",
  "price": 29.99,
  "sku": "PROD-001",
  "images": ["url1", "url2", "url3"],
  "specifications": {
    "brand": "BrandName",
    "weight": "1.5kg"
  },
  "category": {
    "id": "uuid",
    "name": "Electronics",
    "slug": "electronics"
  },
  "stockQuantity": 50,
  "isActive": true,
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-01T00:00:00Z"
}
```

#### POST /api/products
**Description**: Create new product (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Request Body**:
```json
{
  "name": "New Product",
  "description": "Description",
  "price": 49.99,
  "sku": "PROD-123",
  "categoryId": "uuid",
  "stockQuantity": 100,
  "images": ["url1", "url2"],
  "specifications": {
    "key": "value"
  }
}
```

**Response** (201): Product object

#### PUT /api/products/:id
**Description**: Update product (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Request Body**: Same as POST (all fields optional)

**Response** (200): Updated product object

#### DELETE /api/products/:id
**Description**: Delete product (Admin only, soft delete)

**Headers**: `Authorization: Bearer {admin_token}`

**Response** (200):
```json
{
  "message": "Product deleted successfully"
}
```

### Cart Endpoints

#### GET /api/cart
**Description**: Get user's cart

**Headers**: `Authorization: Bearer {token}`

**Response** (200):
```json
{
  "items": [
    {
      "id": "uuid",
      "product": {
        "id": "uuid",
        "name": "Product Name",
        "price": 29.99,
        "images": ["url"],
        "stockQuantity": 50
      },
      "quantity": 2,
      "subtotal": 59.98
    }
  ],
  "summary": {
    "subtotal": 59.98,
    "tax": 6.00,
    "shipping": 5.00,
    "total": 70.98,
    "itemCount": 2
  }
}
```

#### POST /api/cart/items
**Description**: Add item to cart

**Headers**: `Authorization: Bearer {token}`

**Request Body**:
```json
{
  "productId": "uuid",
  "quantity": 2
}
```

**Response** (201): Updated cart object

#### PUT /api/cart/items/:id
**Description**: Update cart item quantity

**Headers**: `Authorization: Bearer {token}`

**Request Body**:
```json
{
  "quantity": 3
}
```

**Response** (200): Updated cart object

#### DELETE /api/cart/items/:id
**Description**: Remove item from cart

**Headers**: `Authorization: Bearer {token}`

**Response** (200): Updated cart object

#### DELETE /api/cart
**Description**: Clear entire cart

**Headers**: `Authorization: Bearer {token}`

**Response** (200):
```json
{
  "message": "Cart cleared successfully"
}
```

### Order Endpoints

#### POST /api/orders
**Description**: Create new order (checkout)

**Headers**: `Authorization: Bearer {token}`

**Request Body**:
```json
{
  "shippingAddress": {
    "fullName": "John Doe",
    "addressLine1": "123 Main St",
    "addressLine2": "Apt 4B",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "USA",
    "phone": "+1234567890"
  },
  "paymentMethod": "credit_card",
  "paymentDetails": {
    "cardNumber": "4111111111111111",
    "expiryDate": "12/25",
    "cvv": "123"
  }
}
```

**Response** (201):
```json
{
  "order": {
    "id": "uuid",
    "orderNumber": "ORD-20240101-001",
    "status": "confirmed",
    "total": 70.98,
    "items": [ /* order items */ ],
    "shippingAddress": { /* address */ },
    "createdAt": "2024-01-01T00:00:00Z"
  }
}
```

#### GET /api/orders
**Description**: Get user's order history

**Headers**: `Authorization: Bearer {token}`

**Query Parameters**:
- `page` (number, default: 1)
- `limit` (number, default: 10)

**Response** (200):
```json
{
  "orders": [
    {
      "id": "uuid",
      "orderNumber": "ORD-20240101-001",
      "status": "delivered",
      "total": 70.98,
      "itemCount": 2,
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": { /* pagination info */ }
}
```

#### GET /api/orders/:id
**Description**: Get order details

**Headers**: `Authorization: Bearer {token}`

**Response** (200): Full order object with items

### Admin Endpoints

#### GET /api/admin/orders
**Description**: Get all orders (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Query Parameters**: Same as user orders + `status`, `userId`, `startDate`, `endDate`

**Response** (200): Paginated orders list

#### PUT /api/admin/orders/:id/status
**Description**: Update order status (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Request Body**:
```json
{
  "status": "shipped",
  "notes": "Shipped via FedEx, tracking: 123456"
}
```

**Response** (200): Updated order object

#### GET /api/admin/analytics
**Description**: Get analytics data (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Query Parameters**:
- `period` (string: 'today' | 'week' | 'month' | 'year')

**Response** (200):
```json
{
  "sales": {
    "revenue": 15000.00,
    "orderCount": 150,
    "averageOrderValue": 100.00
  },
  "products": {
    "topSelling": [ /* products */ ],
    "lowStock": [ /* products */ ]
  },
  "users": {
    "newRegistrations": 25,
    "activeUsers": 200
  },
  "chartData": {
    "salesOverTime": [ /* time series data */ ],
    "categoryDistribution": [ /* pie chart data */ ]
  }
}
```

#### GET /api/admin/users
**Description**: Get all users (Admin only)

**Headers**: `Authorization: Bearer {admin_token}`

**Response** (200): Paginated users list

### Category Endpoints

#### GET /api/categories
**Description**: Get all categories

**Response** (200):
```json
{
  "categories": [
    {
      "id": "uuid",
      "name": "Electronics",
      "slug": "electronics",
      "description": "Electronic devices and accessories",
      "productCount": 45
    }
  ]
}
```

---

## 👥 User Stories

### Customer Stories

1. **As a visitor**, I want to browse products without creating an account, so I can explore the store quickly.

2. **As a visitor**, I want to search for products by name, so I can find specific items I'm looking for.

3. **As a visitor**, I want to filter products by category and price range, so I can narrow down my options.

4. **As a visitor**, I want to view detailed product information, so I can make informed purchase decisions.

5. **As a visitor**, I want to add products to my cart, so I can purchase multiple items at once.

6. **As a customer**, I want to create an account, so I can track my orders and save my information.

7. **As a customer**, I want to log in to my account, so I can access my order history and saved cart.

8. **As a customer**, I want to update my cart items, so I can adjust quantities before checkout.

9. **As a customer**, I want to see cart totals including tax and shipping, so I know the final cost.

10. **As a customer**, I want to complete checkout with shipping information, so I can receive my order.

11. **As a customer**, I want to receive an order confirmation, so I know my purchase was successful.

12. **As a customer**, I want to view my order history, so I can track past purchases.

13. **As a customer**, I want to see the status of my orders, so I know when to expect delivery.

14. **As a customer**, I want to update my profile information, so I can keep my account current.

15. **As a customer**, I want to change my password, so I can maintain account security.

### Admin Stories

1. **As an admin**, I want to log in to the admin dashboard, so I can manage the store.

2. **As an admin**, I want to view all products in a table, so I can manage inventory efficiently.

3. **As an admin**, I want to add new products, so I can expand the catalog.

4. **As an admin**, I want to edit existing products, so I can update information and pricing.

5. **As an admin**, I want to delete products, so I can remove discontinued items.

6. **As an admin**, I want to view all orders, so I can monitor sales.

7. **As an admin**, I want to update order status, so customers know their order progress.

8. **As an admin**, I want to search orders by customer or order number, so I can quickly find specific orders.

9. **As an admin**, I want to view sales analytics, so I can understand business performance.

10. **As an admin**, I want to see top-selling products, so I can optimize inventory.

11. **As an admin**, I want to receive low stock alerts, so I can reorder products.

12. **As an admin**, I want to view user accounts, so I can manage customers.

13. **As an admin**, I want to deactivate user accounts if necessary, so I can handle policy violations.

---

## 🎨 UI/UX Requirements

### Design Principles
- **Clean and Modern**: Minimalist design with focus on products
- **Responsive**: Mobile-first approach, works on all screen sizes
- **Accessible**: WCAG 2.1 AA compliance
- **Fast**: Optimized loading times, lazy loading for images
- **Intuitive**: Clear navigation, obvious CTAs

### Color Scheme (Suggested)
- **Primary**: #3B82F6 (Blue)
- **Secondary**: #10B981 (Green)
- **Accent**: #F59E0B (Amber)
- **Neutral**: #6B7280 (Gray)
- **Background**: #F9FAFB (Light Gray)
- **Text**: #111827 (Dark Gray)
- **Error**: #EF4444 (Red)
- **Success**: #10B981 (Green)

### Typography
- **Headings**: Inter, Poppins, or Montserrat
- **Body**: Inter, Open Sans, or Roboto
- **Font Sizes**: 14px (body), 16px (large body), 20px (h3), 24px (h2), 32px (h1)

### Layout Components

#### Header/Navigation
- Logo (left)
- Search bar (center)
- Cart icon with item count (right)
- User menu (right): Login/Register or Profile dropdown
- Category navigation (below or hamburger menu on mobile)

#### Footer
- Links: About, Contact, Terms, Privacy
- Social media icons
- Copyright notice

#### Product Card
- Product image (square aspect ratio)
- Product name (truncated to 2 lines)
- Price (prominent)
- "Add to Cart" button
- Stock indicator (if low stock)

#### Product Detail Page
- Image gallery (main image + thumbnails)
- Product name (h1)
- Price (large, prominent)
- Stock status
- Quantity selector
- "Add to Cart" button (primary CTA)
- Product description (tabs or accordion)
- Specifications table

#### Cart Page
- Cart items list
- Item controls (quantity, remove)
- Cart summary sidebar (sticky on desktop)
- "Proceed to Checkout" button
- "Continue Shopping" link

#### Checkout Flow
- Progress indicator (steps)
- Form sections with clear labels
- Validation messages (inline)
- Order summary (always visible)
- "Place Order" button (final step)

#### Admin Dashboard
- Sidebar navigation
- Data tables with sorting and filtering
- Action buttons (edit, delete)
- Modal forms for add/edit
- Charts and metrics cards

### Responsive Breakpoints
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

### Interactions
- **Hover states**: All clickable elements
- **Loading states**: Spinners for async operations
- **Success/Error messages**: Toast notifications
- **Smooth transitions**: 200-300ms for state changes
- **Form validation**: Real-time feedback

---

## 🔒 Security Considerations

### Authentication & Authorization

1. **Password Security**
   - Hash passwords with bcrypt (salt rounds: 10)
   - Enforce strong password requirements
   - Never log or expose passwords

2. **JWT Tokens**
   - Use secure, random secret keys (min 256 bits)
   - Set appropriate expiration times
   - Store refresh tokens securely (httpOnly cookies or secure storage)
   - Implement token rotation

3. **Session Management**
   - Invalidate tokens on logout
   - Implement token blacklisting for compromised tokens
   - Use HTTPS only in production

### API Security

1. **Input Validation**
   - Validate all user inputs
   - Sanitize data to prevent XSS
   - Use parameterized queries to prevent SQL injection
   - Implement request size limits

2. **Rate Limiting**
   - Limit authentication attempts (5 per 15 minutes)
   - General API rate limiting (100 requests per minute per IP)
   - Stricter limits for expensive operations

3. **CORS Configuration**
   - Whitelist specific origins in production
   - Restrict allowed methods and headers

4. **Error Handling**
   - Don't expose stack traces in production
   - Use generic error messages for authentication failures
   - Log detailed errors server-side only

### Data Protection

1. **Sensitive Data**
   - Never store credit card details (even in mock)
   - Encrypt sensitive data at rest
   - Use HTTPS for all data in transit

2. **Database Security**
   - Use environment variables for credentials
   - Implement least privilege access
   - Regular backups
   - Encrypt database connections

3. **Authorization**
   - Verify user ownership for resource access
   - Implement role-based access control (RBAC)
   - Check permissions on every request

### Frontend Security

1. **XSS Prevention**
   - Sanitize user-generated content
   - Use React's built-in XSS protection
   - Set Content Security Policy headers

2. **CSRF Protection**
   - Use CSRF tokens for state-changing operations
   - Verify origin headers

3. **Secure Storage**
   - Don't store sensitive data in localStorage
   - Use httpOnly cookies for tokens when possible

### Dependency Security

1. **Regular Updates**
   - Keep dependencies up to date
   - Run `npm audit` regularly
   - Use Dependabot or similar tools

2. **Minimal Dependencies**
   - Only use necessary packages
   - Audit new dependencies before adding

---

## ✅ Testing Requirements

### Testing Strategy

#### Unit Tests
- **Coverage Target**: 80%+
- **Focus Areas**:
  - Utility functions
  - Business logic
  - Data transformations
  - Validation functions

#### Integration Tests
- **API Endpoints**: Test all endpoints
- **Database Operations**: Test CRUD operations
- **Authentication Flow**: Test login, register, token refresh
- **Business Workflows**: Test cart operations, checkout process

#### Component Tests (Frontend)
- **UI Components**: Test rendering and interactions
- **Forms**: Test validation and submission
- **State Management**: Test state updates

#### End-to-End Tests
- **Critical User Flows**:
  - Browse products → Add to cart → Checkout → Order confirmation
  - User registration → Login → Profile update
  - Admin login → Add product → Edit product

### Test Cases

#### Authentication Tests
```javascript
// Example test cases
- User can register with valid credentials
- Registration fails with invalid email
- Registration fails with weak password
- User can login with correct credentials
- Login fails with incorrect password
- JWT token is generated on successful login
- Protected routes require authentication
- Admin routes require admin role
```

#### Product Tests
```javascript
- Products can be listed with pagination
- Products can be filtered by category
- Products can be searched by name
- Product details can be retrieved
- Admin can create new product
- Admin can update product
- Admin can delete product
- Non-admin cannot modify products
```

#### Cart Tests
```javascript
- User can add product to cart
- Cart quantity can be updated
- Cart item can be removed
- Cart totals are calculated correctly
- Cart validates stock availability
- Cart persists for logged-in users
```

#### Order Tests
```javascript
- Order can be created from cart
- Inventory is deducted on order creation
- Order total is calculated correctly
- Order status can be updated by admin
- User can view their order history
- Admin can view all orders
```

### Testing Tools

#### Backend
- **Test Runner**: Jest
- **API Testing**: Supertest
- **Mocking**: Jest mocks
- **Database**: In-memory database or test database

#### Frontend
- **Test Runner**: Jest
- **Component Testing**: React Testing Library
- **E2E Testing**: Playwright or Cypress (optional)
- **Mocking**: MSW (Mock Service Worker)

### Test Organization

```
backend/
├── src/
│   ├── controllers/
│   │   ├── auth.controller.ts
│   │   └── auth.controller.test.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   └── auth.service.test.ts
│   └── utils/
│       ├── validation.ts
│       └── validation.test.ts
└── tests/
    ├── integration/
    │   ├── auth.test.ts
    │   ├── products.test.ts
    │   └── orders.test.ts
    └── setup.ts

frontend/
├── src/
│   ├── components/
│   │   ├── ProductCard.tsx
│   │   └── ProductCard.test.tsx
│   └── pages/
│       ├── ProductList.tsx
│       └── ProductList.test.tsx
└── tests/
    ├── e2e/
    │   └── checkout.spec.ts
    └── setup.ts
```

---

## ⚡ Performance Requirements

### Response Time Targets
- **API Endpoints**: < 200ms (p95)
- **Page Load**: < 2s (initial load)
- **Time to Interactive**: < 3s

### Optimization Strategies

#### Backend
- Database query optimization (indexes, query planning)
- Response caching (Redis for frequently accessed data)
- Pagination for large datasets
- Compression (gzip/brotli)

#### Frontend
- Code splitting (lazy loading routes)
- Image optimization (WebP, lazy loading, responsive images)
- Bundle size optimization (tree shaking, minification)
- Caching strategies (service workers optional)

#### Database
- Proper indexing on frequently queried columns
- Connection pooling
- Query optimization (avoid N+1 queries)

---

## 🚀 Deployment Architecture

### Development Environment
```
Docker Compose:
- Backend container (Node.js)
- Frontend container (React dev server)
- Database container (PostgreSQL)
- Redis container (optional, for caching)
```

### Production Architecture

```
┌─────────────┐
│   Users     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   CDN       │ (Frontend static files)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Load        │
│ Balancer    │
└──────┬──────┘
       │
       ├──────────┬──────────┐
       ▼          ▼          ▼
   ┌────────┐ ┌────────┐ ┌────────┐
   │Backend │ │Backend │ │Backend │
   │Instance│ │Instance│ │Instance│
   └───┬────┘ └───┬────┘ └───┬────┘
       │          │          │
       └──────────┴──────────┘
                  │
                  ▼
          ┌──────────────┐
          │  Database    │
          │  (Primary)   │
          └──────┬───────┘
                 │
                 ▼
          ┌──────────────┐
          │  Database    │
          │  (Replica)   │
          └──────────────┘
```

### Deployment Checklist

- [ ] Environment variables configured
- [ ] Database migrations run
- [ ] Seed data loaded (if needed)
- [ ] HTTPS/SSL certificates configured
- [ ] CORS configured for production domain
- [ ] Error logging set up (Sentry, LogRocket, etc.)
- [ ] Monitoring configured (uptime, performance)
- [ ] Backup strategy implemented
- [ ] CI/CD pipeline tested
- [ ] Health check endpoints working
- [ ] Rate limiting configured
- [ ] Security headers set

### Environment Variables

```bash
# Backend
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://...
JWT_SECRET=...
JWT_REFRESH_SECRET=...
CORS_ORIGIN=https://yourdomain.com

# Frontend
REACT_APP_API_URL=https://api.yourdomain.com
REACT_APP_ENV=production
```

---

## 📝 Additional Notes

### Development Best Practices

1. **Code Quality**
   - Follow consistent code style (ESLint + Prettier)
   - Write meaningful commit messages
   - Use TypeScript for type safety
   - Document complex logic

2. **Git Workflow**
   - Use feature branches
   - Write descriptive PR descriptions
   - Review code before merging
   - Keep commits atomic

3. **Error Handling**
   - Use try-catch blocks
   - Log errors appropriately
   - Return user-friendly error messages
   - Handle edge cases

4. **Documentation**
   - API documentation (Swagger/Postman)
   - README with setup instructions
   - Code comments for complex logic
   - Architecture decision records (ADRs)

### Future Enhancements

After completing the core features, consider:

1. **Real Payment Integration** (Stripe, PayPal)
2. **Email Notifications** (order confirmations, shipping updates)
3. **Product Reviews & Ratings**
4. **Wishlist Functionality**
5. **Advanced Search** (Elasticsearch)
6. **Recommendation Engine**
7. **Multi-language Support**
8. **Mobile Apps** (React Native)
9. **Social Login** (Google, Facebook)
10. **Inventory Management** (automatic reordering)

---

## 🎯 Success Metrics

Your MiniCart project is successful when:

✅ All core features are implemented and functional
✅ Test coverage is above 80%
✅ Application is deployed and accessible
✅ Security best practices are followed
✅ Code is well-organized and documented
✅ Performance targets are met
✅ UI is responsive and user-friendly
✅ You can confidently explain all architectural decisions

---

**Ready to build?** Use this specification as your guide throughout the bootcamp. Reference it frequently and use Claude Code to help implement each feature according to these requirements.

*Remember: This is a learning project. Focus on understanding the concepts and building good habits, not just completing features quickly.*
