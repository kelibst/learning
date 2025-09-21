# Laravel Fundamentals Exercises

*Master core Laravel concepts through hands-on practice*

## Exercise 1: Routing Mastery

**Directory**: `routing/`

**Goals**:
- Understand Laravel's routing system vs Next.js file-based routing
- Practice route parameters, constraints, and groups
- Implement route model binding

**Tasks**:
1. **Basic Routes** - Define GET, POST, PUT, DELETE routes
2. **Route Parameters** - Required and optional parameters with constraints
3. **Named Routes** - Create named routes and generate URLs
4. **Route Groups** - Group routes with shared middleware and prefixes
5. **Route Model Binding** - Automatic model injection
6. **Resource Routes** - Use resource controllers for CRUD operations

**Files to Create**:
- `routes/exercise.php` - Practice route definitions
- `app/Http/Controllers/ExerciseController.php` - Simple controller
- `tests/Feature/RoutingTest.php` - Test your routes

---

## Exercise 2: Controllers & Actions

**Directory**: `controllers/`

**Goals**:
- Learn Laravel controller patterns
- Practice different controller types
- Understand request/response cycle

**Tasks**:
1. **Resource Controller** - Full CRUD controller with all actions
2. **Single Action Controller** - Controllers with one responsibility
3. **API Controller** - Controllers that return JSON responses
4. **Controller Middleware** - Applying middleware to controllers
5. **Dependency Injection** - Injecting services into controllers

**Files to Create**:
- `app/Http/Controllers/BlogController.php` - Resource controller
- `app/Http/Controllers/LoginController.php` - Single action
- `app/Http/Controllers/Api/PostController.php` - API controller
- `tests/Feature/ControllerTest.php` - Controller testing

---

## Exercise 3: Middleware Deep Dive

**Directory**: `middleware/`

**Goals**:
- Understand Laravel's middleware pipeline
- Create custom middleware
- Learn middleware execution order

**Tasks**:
1. **Authentication Middleware** - Check if user is logged in
2. **Rate Limiting Middleware** - Limit requests per user
3. **Request Logging Middleware** - Log all incoming requests
4. **Response Transformation** - Modify response before sending
5. **Conditional Middleware** - Apply middleware based on conditions

**Files to Create**:
- `app/Http/Middleware/CheckUserRole.php` - Role-based access
- `app/Http/Middleware/LogRequests.php` - Request logging
- `app/Http/Middleware/TransformApiResponse.php` - Response modification
- `tests/Feature/MiddlewareTest.php` - Middleware testing

---

## Exercise 4: Service Container & Dependency Injection

**Directory**: `service-container/`

**Goals**:
- Master Laravel's service container
- Practice dependency injection patterns
- Create and bind services

**Tasks**:
1. **Service Classes** - Create business logic services
2. **Interface Binding** - Bind interfaces to implementations
3. **Singleton Services** - Services that persist across requests
4. **Service Providers** - Register and bootstrap services
5. **Method Injection** - Inject dependencies into methods

**Files to Create**:
- `app/Services/UserService.php` - Business logic service
- `app/Contracts/PaymentProcessor.php` - Interface contract
- `app/Services/StripePaymentProcessor.php` - Implementation
- `app/Providers/PaymentServiceProvider.php` - Service provider
- `tests/Unit/ServiceContainerTest.php` - Container testing

---

## Exercise 5: Request Validation & Form Handling

**Directory**: `validation/`

**Goals**:
- Master Laravel's validation system
- Create form request classes
- Handle validation errors gracefully

**Tasks**:
1. **Form Request Classes** - Centralized validation logic
2. **Custom Validation Rules** - Create reusable validation rules
3. **Conditional Validation** - Rules based on other field values
4. **File Upload Validation** - Validate uploaded files
5. **API Validation** - Different validation for API endpoints

**Files to Create**:
- `app/Http/Requests/CreateUserRequest.php` - Form request
- `app/Rules/StrongPassword.php` - Custom validation rule
- `app/Http/Controllers/UserRegistrationController.php` - Handle registration
- `tests/Feature/ValidationTest.php` - Validation testing

---

## Real-World Practice Project

### Mini Blog System

**Goal**: Build a simple blog to practice all fundamental concepts

**Features**:
- User authentication (register/login)
- Create, read, update, delete blog posts
- Comment on posts
- Role-based permissions (admin vs user)

**Implementation Requirements**:
- Use resource controllers for posts and comments
- Implement proper route organization
- Add middleware for authentication and authorization
- Create form request classes for validation
- Use service classes for business logic

**Files Structure**:
```
app/
├── Http/
│   ├── Controllers/
│   │   ├── PostController.php
│   │   ├── CommentController.php
│   │   └── Auth/AuthController.php
│   ├── Requests/
│   │   ├── StorePostRequest.php
│   │   └── StoreCommentRequest.php
│   └── Middleware/
│       └── CheckPostOwnership.php
├── Models/
│   ├── Post.php
│   ├── Comment.php
│   └── User.php
└── Services/
    └── BlogService.php
```

---

## Success Criteria

Before moving to database exercises, you should have:
- ✅ Built a complete CRUD system using Laravel conventions
- ✅ Created and tested custom middleware
- ✅ Implemented proper validation with form requests
- ✅ Used dependency injection effectively
- ✅ Written feature tests for your controllers

## Next Steps

Once you've completed these exercises and the mini blog project, move on to the `database/` exercises to learn Eloquent ORM and database relationships.

## Helpful Artisan Commands

```bash
# Create controllers
php artisan make:controller PostController --resource
php artisan make:controller LoginController --invokable

# Create middleware
php artisan make:middleware CheckUserRole

# Create form requests
php artisan make:request StorePostRequest

# Create service providers
php artisan make:provider PaymentServiceProvider

# Run tests
php artisan test tests/Feature/RoutingTest.php
```

Ready to master Laravel fundamentals? Start with the routing exercises! 🎯