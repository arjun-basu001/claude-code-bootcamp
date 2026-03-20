# ✅ Testing Guide: Writing Tests with Claude's Assistance

**Master testing strategies and leverage Claude for comprehensive test coverage**

---

## 📋 Table of Contents

1. [Testing Fundamentals](#testing-fundamentals)
2. [Unit Testing](#unit-testing)
3. [Integration Testing](#integration-testing)
4. [End-to-End Testing](#end-to-end-testing)
5. [Frontend Testing](#frontend-testing)
6. [Backend Testing](#backend-testing)
7. [Test-Driven Development (TDD)](#test-driven-development-tdd)
8. [Testing Best Practices](#testing-best-practices)
9. [Test Coverage](#test-coverage)
10. [Testing Prompts Library](#testing-prompts-library)

---

## 🎯 Testing Fundamentals

### The Testing Pyramid

```
       /\        E2E Tests (Few)
      /  \       - Test complete user flows
     /    \      - Slow, expensive
    /------\     
   / Integr \    Integration Tests (Some)
  /  ation   \   - Test component interactions
 /____________\  
/    Unit      \ Unit Tests (Many)
\    Tests     / - Test individual functions
 \____________/  - Fast, cheap
```

### Testing Principles

1. **Arrange-Act-Assert (AAA)**
   - Arrange: Set up test data and conditions
   - Act: Execute the code being tested
   - Assert: Verify the results

2. **FIRST Principles**
   - **F**ast: Tests should run quickly
   - **I**ndependent: Tests shouldn't depend on each other
   - **R**epeatable: Same results every time
   - **S**elf-validating: Pass or fail, no manual checking
   - **T**imely: Written at the right time (ideally before code)

3. **Test One Thing**
   - Each test should verify one specific behavior
   - Makes failures easier to diagnose

---

## 🧪 Unit Testing

### What to Unit Test

- ✅ Pure functions
- ✅ Business logic
- ✅ Utility functions
- ✅ Data transformations
- ✅ Validation logic
- ✅ Calculations

### Unit Testing Prompt Template

```
Generate comprehensive unit tests for this function:

[Paste your function]

Requirements:
- Test framework: [Jest, Mocha, etc.]
- Language: [TypeScript, JavaScript, etc.]
- Test all code paths
- Test edge cases
- Test error conditions
- Use descriptive test names
- Mock external dependencies
- Aim for 100% code coverage

Include:
1. Test setup and teardown
2. Happy path tests
3. Edge case tests
4. Error handling tests
5. Mock implementations
6. Assertions for all expected behaviors
```

### Example: Testing a Utility Function

**Prompt:**
```
Generate unit tests for this password validation function:

```typescript
function validatePassword(password: string): {
  isValid: boolean;
  errors: string[];
} {
  const errors: string[] = [];
  
  if (password.length < 8) {
    errors.push('Password must be at least 8 characters');
  }
  
  if (!/[A-Z]/.test(password)) {
    errors.push('Password must contain an uppercase letter');
  }
  
  if (!/[a-z]/.test(password)) {
    errors.push('Password must contain a lowercase letter');
  }
  
  if (!/[0-9]/.test(password)) {
    errors.push('Password must contain a number');
  }
  
  return {
    isValid: errors.length === 0,
    errors
  };
}
```

Use Jest with TypeScript. Test all validation rules and edge cases.
```

### Example: Testing Business Logic

**Prompt:**
```
Generate unit tests for this shopping cart calculation logic:

```typescript
function calculateCartTotal(items: CartItem[]): CartTotal {
  const subtotal = items.reduce((sum, item) => 
    sum + (item.price * item.quantity), 0
  );
  
  const tax = subtotal * 0.1; // 10% tax
  const shipping = subtotal >= 50 ? 0 : 5; // Free shipping over $50
  const total = subtotal + tax + shipping;
  
  return { subtotal, tax, shipping, total };
}
```

Test framework: Jest with TypeScript

Test cases should cover:
- Empty cart
- Single item
- Multiple items
- Free shipping threshold
- Below free shipping threshold
- Calculation accuracy
- Edge cases (very large numbers, decimals)
```

---

## 🔗 Integration Testing

### What to Integration Test

- ✅ API endpoints
- ✅ Database operations
- ✅ Authentication flows
- ✅ Service interactions
- ✅ External API integrations

### Integration Testing Prompt Template

```
Generate integration tests for this API endpoint:

Endpoint: [METHOD] /api/path

Code:
[Paste endpoint code]

Requirements:
- Test framework: [Jest + Supertest, etc.]
- Database: [PostgreSQL, MongoDB, etc.]
- Test database setup and teardown
- Test authentication if required
- Test all success scenarios
- Test all error scenarios
- Test validation
- Test authorization
- Verify database state after operations

Include:
1. Test database setup
2. Authentication helpers
3. Test data fixtures
4. All test cases
5. Cleanup after tests
```

### Example: Testing API Endpoints

**Prompt:**
```
Generate integration tests for this product API endpoint:

```typescript
// POST /api/products
router.post('/products', 
  authenticate,
  authorize('admin'),
  validateProduct,
  async (req, res) => {
    const product = await prisma.product.create({
      data: req.body
    });
    res.status(201).json(product);
  }
);
```

Test framework: Jest + Supertest
Database: PostgreSQL with Prisma

Test scenarios:
1. Admin can create product with valid data
2. Non-admin gets 403 Forbidden
3. Unauthenticated request gets 401 Unauthorized
4. Invalid data returns 400 with validation errors
5. Duplicate SKU returns appropriate error
6. Product is actually created in database

Include:
- Test database setup/teardown
- Helper to create admin and regular user tokens
- Test data fixtures
- All test cases with proper assertions
```

### Example: Testing Database Operations

**Prompt:**
```
Generate integration tests for this database service:

```typescript
class ProductService {
  async createProduct(data: CreateProductInput): Promise<Product> {
    // Validate SKU is unique
    const existing = await prisma.product.findUnique({
      where: { sku: data.sku }
    });
    
    if (existing) {
      throw new Error('SKU already exists');
    }
    
    return prisma.product.create({ data });
  }
  
  async updateStock(productId: string, quantity: number): Promise<Product> {
    return prisma.product.update({
      where: { id: productId },
      data: { stockQuantity: { increment: quantity } }
    });
  }
}
```

Test framework: Jest
Database: PostgreSQL with Prisma

Test:
- Product creation with valid data
- Duplicate SKU handling
- Stock updates (increment and decrement)
- Non-existent product handling
- Concurrent stock updates
- Database constraints

Use a test database and clean up after each test.
```

---

## 🌐 End-to-End Testing

### What to E2E Test

- ✅ Critical user flows
- ✅ Complete checkout process
- ✅ User registration and login
- ✅ Key business workflows

### E2E Testing Prompt Template

```
Generate end-to-end tests for this user flow:

Flow: [Description of user journey]

Steps:
1. [Step 1]
2. [Step 2]
3. [Step 3]

Test framework: [Playwright, Cypress, etc.]

Requirements:
- Test the complete flow from start to finish
- Verify UI elements at each step
- Test both success and failure paths
- Handle async operations
- Take screenshots on failure
- Use page object pattern

Include:
1. Page object classes
2. Test setup
3. Complete flow test
4. Error scenario tests
5. Cleanup
```

### Example: E2E Checkout Flow

**Prompt:**
```
Generate E2E tests for the complete checkout flow:

User Journey:
1. Browse products
2. Add product to cart
3. View cart
4. Proceed to checkout
5. Enter shipping information
6. Enter payment information (mocked)
7. Review order
8. Place order
9. See confirmation

Test framework: Playwright with TypeScript

Requirements:
- Use page object pattern
- Test successful checkout
- Test validation errors
- Test cart updates
- Verify order in database
- Test as both guest and logged-in user

Include:
- Page object classes for each page
- Helper functions
- Complete test suite
- Setup and teardown
```

---

## ⚛️ Frontend Testing

### Component Testing Prompt Template

```
Generate tests for this React component:

[Paste component code]

Test framework: Jest + React Testing Library

Test:
- Component renders correctly
- Props are handled properly
- User interactions work
- State updates correctly
- API calls are made (mock them)
- Loading states
- Error states
- Accessibility

Include:
1. Render tests
2. Interaction tests
3. State tests
4. Mock setup for API calls
5. Accessibility tests
```

### Example: Testing a Product Card

**Prompt:**
```
Generate tests for this ProductCard component:

```typescript
interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
}

function ProductCard({ product, onAddToCart }: ProductCardProps) {
  const [isAdding, setIsAdding] = useState(false);
  
  const handleAddToCart = async () => {
    setIsAdding(true);
    await onAddToCart(product.id);
    setIsAdding(false);
  };
  
  return (
    <div className="product-card">
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
      <p>${product.price}</p>
      <button 
        onClick={handleAddToCart}
        disabled={isAdding || product.stockQuantity === 0}
      >
        {isAdding ? 'Adding...' : 'Add to Cart'}
      </button>
      {product.stockQuantity === 0 && <p>Out of Stock</p>}
    </div>
  );
}
```

Test framework: Jest + React Testing Library

Test:
- Renders product information correctly
- Add to cart button works
- Loading state during add to cart
- Out of stock products show message and disabled button
- Button is disabled while adding
- onAddToCart callback is called with correct product ID
- Image has proper alt text (accessibility)
```

### Example: Testing a Form

**Prompt:**
```
Generate tests for this login form component:

```typescript
function LoginForm({ onSubmit }: { onSubmit: (data: LoginData) => Promise<void> }) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<LoginData>();
  const [apiError, setApiError] = useState<string | null>(null);
  
  const onSubmitForm = async (data: LoginData) => {
    try {
      setApiError(null);
      await onSubmit(data);
    } catch (error) {
      setApiError(error.message);
    }
  };
  
  return (
    <form onSubmit={handleSubmit(onSubmitForm)}>
      <input 
        {...register('email', { 
          required: 'Email is required',
          pattern: {
            value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
            message: 'Invalid email address'
          }
        })}
        placeholder="Email"
      />
      {errors.email && <span>{errors.email.message}</span>}
      
      <input 
        type="password"
        {...register('password', { required: 'Password is required' })}
        placeholder="Password"
      />
      {errors.password && <span>{errors.password.message}</span>}
      
      {apiError && <div className="error">{apiError}</div>}
      
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}
```

Test framework: Jest + React Testing Library

Test:
- Form renders correctly
- Validation errors show for empty fields
- Email validation works
- Form submits with valid data
- onSubmit is called with correct data
- Loading state during submission
- API errors are displayed
- Button is disabled during submission
- User can type in inputs
```

---

## 🔧 Backend Testing

### Testing Authentication

**Prompt:**
```
Generate tests for this authentication service:

```typescript
class AuthService {
  async register(email: string, password: string): Promise<User> {
    // Check if user exists
    const existing = await prisma.user.findUnique({ where: { email } });
    if (existing) {
      throw new Error('User already exists');
    }
    
    // Hash password
    const passwordHash = await bcrypt.hash(password, 10);
    
    // Create user
    return prisma.user.create({
      data: { email, passwordHash }
    });
  }
  
  async login(email: string, password: string): Promise<{ user: User; token: string }> {
    // Find user
    const user = await prisma.user.findUnique({ where: { email } });
    if (!user) {
      throw new Error('Invalid credentials');
    }
    
    // Verify password
    const valid = await bcrypt.compare(password, user.passwordHash);
    if (!valid) {
      throw new Error('Invalid credentials');
    }
    
    // Generate token
    const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET!);
    
    return { user, token };
  }
}
```

Test framework: Jest
Database: PostgreSQL with Prisma

Test:
- User registration with valid data
- Registration fails with duplicate email
- Password is hashed (not stored in plain text)
- Login with correct credentials
- Login fails with wrong password
- Login fails with non-existent user
- JWT token is generated correctly
- Token contains correct user ID

Mock bcrypt and jwt for unit tests.
Use test database for integration tests.
```

### Testing Complex Business Logic

**Prompt:**
```
Generate tests for this order processing service:

```typescript
class OrderService {
  async createOrder(userId: string, cartItems: CartItem[]): Promise<Order> {
    return prisma.$transaction(async (tx) => {
      // Validate stock availability
      for (const item of cartItems) {
        const product = await tx.product.findUnique({
          where: { id: item.productId }
        });
        
        if (!product || product.stockQuantity < item.quantity) {
          throw new Error(`Insufficient stock for ${product?.name}`);
        }
      }
      
      // Calculate totals
      const subtotal = cartItems.reduce((sum, item) => 
        sum + (item.price * item.quantity), 0
      );
      const tax = subtotal * 0.1;
      const shipping = subtotal >= 50 ? 0 : 5;
      const total = subtotal + tax + shipping;
      
      // Create order
      const order = await tx.order.create({
        data: {
          userId,
          subtotal,
          tax,
          shipping,
          total,
          status: 'pending'
        }
      });
      
      // Create order items and update stock
      for (const item of cartItems) {
        await tx.orderItem.create({
          data: {
            orderId: order.id,
            productId: item.productId,
            quantity: item.quantity,
            unitPrice: item.price,
            subtotal: item.price * item.quantity
          }
        });
        
        await tx.product.update({
          where: { id: item.productId },
          data: { stockQuantity: { decrement: item.quantity } }
        });
      }
      
      // Clear cart
      await tx.cartItem.deleteMany({ where: { userId } });
      
      return order;
    });
  }
}
```

Test framework: Jest
Database: PostgreSQL with Prisma

Test:
- Order creation with valid cart
- Stock validation (insufficient stock)
- Total calculations (subtotal, tax, shipping)
- Free shipping threshold
- Order items are created
- Stock is decremented
- Cart is cleared
- Transaction rollback on error
- Concurrent order handling

Use test database with proper setup/teardown.
```

---

## 🔴 Test-Driven Development (TDD)

### TDD Workflow with Claude

**Step 1: Write Test First**

**Prompt:**
```
I want to implement a function that [description].

Using TDD, first generate the test cases for this function:

Function signature:
[Expected function signature]

Requirements:
- [Requirement 1]
- [Requirement 2]

Test framework: [Jest, etc.]

Generate:
1. Test cases for all requirements
2. Edge case tests
3. Error case tests

Do NOT implement the function yet, only the tests.
```

**Step 2: Implement to Pass Tests**

**Prompt:**
```
Here are my tests:

[Paste tests]

Now implement the function to make these tests pass.

Requirements:
- Implement only what's needed to pass the tests
- Keep it simple
- Follow best practices
```

**Step 3: Refactor**

**Prompt:**
```
My tests are passing. Here's the implementation:

[Paste implementation]

Refactor this code to improve:
- Readability
- Performance
- Maintainability

Ensure all tests still pass.
```

### TDD Example: Shopping Cart

**Prompt for Tests:**
```
Using TDD, generate tests for a ShoppingCart class with these methods:

- addItem(product: Product, quantity: number): void
- removeItem(productId: string): void
- updateQuantity(productId: string, quantity: number): void
- getTotal(): number
- getItemCount(): number
- clear(): void

Requirements:
- Cart starts empty
- Can add items with quantity
- Adding same item twice increases quantity
- Can remove items
- Can update quantities
- Removing item with quantity 0 removes it
- Total calculates correctly
- Item count is sum of all quantities

Test framework: Jest with TypeScript

Generate comprehensive tests. Do NOT implement the class yet.
```

---

## 📊 Test Coverage

### Analyzing Coverage

**Prompt:**
```
My test coverage report shows:

[Paste coverage report]

Help me:
1. Identify untested code paths
2. Determine which areas need more tests
3. Prioritize what to test next
4. Generate tests for critical untested code
5. Explain if 100% coverage is necessary
```

### Improving Coverage

**Prompt:**
```
This function has low test coverage:

[Paste function]

Current tests:
[Paste existing tests]

Coverage report shows these lines are untested:
[Lines or branches]

Generate additional tests to cover:
- Untested branches
- Edge cases
- Error paths

Aim for 100% coverage while keeping tests meaningful.
```

---

## 🎯 Testing Best Practices

### Test Naming

**Good Test Names:**
```typescript
// ✅ Descriptive and clear
describe('validatePassword', () => {
  it('should return valid for password meeting all requirements', () => {});
  it('should return error when password is too short', () => {});
  it('should return error when password lacks uppercase letter', () => {});
});

// ❌ Vague
describe('password', () => {
  it('works', () => {});
  it('test 1', () => {});
});
```

### Test Organization

**Prompt:**
```
Reorganize these tests for better structure:

[Paste tests]

Improve:
- Group related tests with describe blocks
- Use descriptive names
- Extract common setup to beforeEach
- Remove duplication
- Follow AAA pattern (Arrange, Act, Assert)
```

### Mocking Strategy

**Prompt:**
```
Help me create a mocking strategy for testing this code:

[Paste code]

External dependencies:
- Database (Prisma)
- External API
- File system
- Date/time

Provide:
1. What to mock and why
2. Mock implementations
3. How to inject mocks
4. When to use real implementations
5. Mock setup and teardown
```

---

## 📚 Testing Prompts Library

### Quick Test Generation

```
Generate tests for this code:

[Paste code]

Test framework: [framework]
Coverage: [unit/integration/e2e]

Include:
- Happy path
- Edge cases
- Error cases
- Mocks if needed
```

### Test Debugging

```
This test is failing:

[Paste test]

Error:
[Paste error]

Code being tested:
[Paste code]

Help me:
1. Understand why it's failing
2. Fix the test or code
3. Improve the test
```

### Test Refactoring

```
Refactor these tests to be more maintainable:

[Paste tests]

Issues:
- Duplication
- Hard to read
- Brittle
- Slow

Improve:
- DRY principle
- Readability
- Reliability
- Performance
```

### Snapshot Testing

```
Should I use snapshot testing for this component?

[Paste component]

Provide:
1. Recommendation (yes/no and why)
2. If yes, generate snapshot tests
3. If no, suggest alternative testing approach
4. Best practices for snapshot testing
```

### Performance Testing

```
Generate performance tests for this function:

[Paste function]

Requirements:
- Test with various input sizes
- Measure execution time
- Identify performance bottlenecks
- Set performance budgets
- Test memory usage

Test framework: [Jest, etc.]
```

---

## 🎓 Testing Exercises

### Exercise 1: Write Tests First

Implement a `Cart` class using TDD:

1. Ask Claude to generate tests for the requirements
2. Implement the class to pass the tests
3. Refactor while keeping tests green

### Exercise 2: Improve Test Coverage

Take existing code with low coverage:

1. Analyze coverage report
2. Ask Claude to identify gaps
3. Generate tests for untested code
4. Achieve 90%+ coverage

### Exercise 3: Test a Bug Fix

1. Find a bug in your code
2. Write a failing test that reproduces the bug
3. Fix the bug
4. Verify the test passes
5. Add more tests to prevent regression

---

## 💡 Testing Tips

### General Tips

1. **Test Behavior, Not Implementation**: Focus on what the code does, not how
2. **Keep Tests Simple**: Tests should be easier to understand than the code
3. **One Assertion Per Test**: Makes failures easier to diagnose
4. **Test Edge Cases**: Empty arrays, null values, boundary conditions
5. **Use Descriptive Names**: Test name should describe the scenario
6. **Avoid Test Interdependence**: Each test should run independently
7. **Fast Tests**: Optimize for speed, use mocks for slow operations

### Claude-Specific Tips

1. **Provide Context**: Share the code being tested and its purpose
2. **Specify Framework**: Mention Jest, Mocha, React Testing Library, etc.
3. **Request Explanations**: Ask Claude to explain testing strategies
4. **Iterate**: Start with basic tests, then ask for more comprehensive coverage
5. **Ask for Best Practices**: Request testing patterns and anti-patterns
6. **Review Generated Tests**: Understand what each test does

---

## 🎯 Testing Checklist

### Before Committing Code

- [ ] All tests pass
- [ ] New code has tests
- [ ] Tests cover happy path
- [ ] Tests cover error cases
- [ ] Tests cover edge cases
- [ ] No skipped or disabled tests (without good reason)
- [ ] Test names are descriptive
- [ ] Tests are independent
- [ ] Mocks are used appropriately
- [ ] Coverage meets project standards

### Code Review Checklist

- [ ] Tests are included with code changes
- [ ] Tests actually test the new functionality
- [ ] Tests are readable and maintainable
- [ ] No unnecessary mocking
- [ ] Tests follow project conventions
- [ ] Edge cases are covered
- [ ] Tests will catch regressions

---

**Remember:** Good tests are an investment in code quality and developer confidence. Use Claude to accelerate test writing, but always understand what your tests are doing!

Happy testing! ✅
