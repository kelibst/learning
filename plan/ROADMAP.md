# Laravel Learning Roadmap

## Phase 1: PHP Refresher (1-2 days)
*Since you used PHP 7 years ago, let's refresh modern PHP concepts*

### Day 1: Modern PHP Fundamentals
- [ ] **PHP 8.2+ Features**
  - Named arguments, union types, readonly properties
  - Match expressions, nullsafe operator
  - Attributes (PHP's decorators)
  - Enums
- [ ] **Composer & Autoloading**
  - PSR-4 autoloading standards
  - Dependency management
  - Scripts and hooks
- [ ] **Modern OOP in PHP**
  - Namespaces and use statements
  - Abstract classes vs interfaces
  - Traits and composition
  - Type declarations and return types

### Day 2: PHP Best Practices
- [ ] **Error Handling**
  - Exceptions vs errors
  - Try/catch patterns
  - Custom exceptions
- [ ] **PHP Standards**
  - PSR-12 coding style
  - PHPDoc standards
  - Static analysis tools

---

## Phase 2: Laravel Fundamentals (1 week)

### Day 3-4: Core Architecture
- [ ] **MVC Pattern in Laravel**
  - Controllers (compare to Next.js API routes)
  - Models (compare to Prisma models)
  - Views (Blade vs React components)
- [ ] **Routing System**
  - Route definitions vs Next.js file-based routing
  - Route parameters and constraints
  - Named routes and URL generation
  - Route groups and middleware

### Day 5-6: Controllers & Middleware
- [ ] **Controller Patterns**
  - Resource controllers
  - Single action controllers
  - Controller middleware
- [ ] **Request Handling**
  - Request validation (compare to Zod)
  - Form requests
  - Response types (JSON, redirects, views)

### Day 7-9: Service Container & Dependencies
- [ ] **Dependency Injection**
  - Service container basics
  - Binding and resolution
  - Auto-resolution
- [ ] **Service Providers**
  - Registering services
  - Bootstrapping application

---

## Phase 3: Database & Models (1 week)

### Day 10-11: Database Foundations
- [ ] **Migrations**
  - Creating and running migrations
  - Schema builder
  - Database seeding
- [ ] **Query Builder**
  - Fluent query interface
  - Joins and subqueries
  - Raw queries when needed

### Day 12-14: Eloquent ORM
- [ ] **Model Basics**
  - Active Record pattern (compare to Rails)
  - Mass assignment protection
  - Accessors and mutators
  - Casting attributes
- [ ] **Relationships**
  - One-to-one, one-to-many, many-to-many
  - Polymorphic relationships
  - Eager loading (N+1 problem)
- [ ] **Advanced Eloquent**
  - Scopes and query scopes
  - Model events and observers
  - Collections and higher order messages

### Day 15-16: Database Advanced Topics
- [ ] **Performance**
  - Query optimization
  - Database indexes
  - Pagination
- [ ] **Testing Database Code**
  - Database testing patterns
  - Factories and seeders

---

## Phase 4: Frontend Integration (1 week)

### Day 17-18: Inertia.js Deep Dive
- [ ] **Inertia Concepts**
  - Server-side routing with client-side navigation
  - Shared data and props
  - Forms and validation
- [ ] **React Integration**
  - Page components vs layouts
  - Using Laravel data in React
  - State management patterns

### Day 19-20: Building Interactive Features
- [ ] **Real-time Features**
  - Laravel Echo and broadcasting
  - WebSocket integration
  - Live updates
- [ ] **File Handling**
  - File uploads with Laravel
  - Storage and file systems
  - Image processing

### Day 21-23: Advanced Frontend
- [ ] **API Development**
  - RESTful APIs with Laravel
  - API resources and transformers
  - Rate limiting and throttling
- [ ] **SPA Patterns**
  - Authentication in SPAs
  - CSRF protection
  - Error handling

---

## Phase 5: Advanced Laravel Features (2 weeks)

### Week 4: Authentication & Authorization
- [ ] **Laravel Fortify**
  - User registration and login
  - Password reset flows
  - Two-factor authentication
- [ ] **Authorization**
  - Gates and policies
  - Role-based permissions
  - API authentication with Sanctum

### Week 5: Production Features
- [ ] **Background Jobs**
  - Queue system basics
  - Job classes and dispatching
  - Failed job handling
- [ ] **Events & Listeners**
  - Event-driven architecture
  - Event broadcasting
  - Observer pattern
- [ ] **Caching**
  - Cache drivers and strategies
  - Model caching
  - Redis integration

### Week 6: Testing & Deployment
- [ ] **Testing with Pest**
  - Unit tests vs feature tests
  - Database testing
  - HTTP testing
  - Mocking and fakes
- [ ] **Performance & Optimization**
  - Profiling and debugging
  - Query optimization
  - Caching strategies
- [ ] **Deployment**
  - Production configuration
  - Database migrations in production
  - CI/CD patterns

---

## Learning Resources by Phase

### PHP Refresher
- [PHP 8.2 Documentation](https://www.php.net/releases/8.2/en.php)
- [PSR Standards](https://www.php-fig.org/psr/)

### Laravel Fundamentals
- [Laravel 12 Documentation](https://laravel.com/docs/12.x)
- [Laracasts](https://laracasts.com) (video tutorials)

### Advanced Topics
- [Laravel News](https://laravel-news.com)
- [Laravel Beyond CRUD](https://laravel-beyond-crud.com)

## Success Metrics
- [ ] Complete a full CRUD application
- [ ] Build an API with authentication
- [ ] Implement real-time features
- [ ] Write comprehensive tests
- [ ] Deploy to production

## Next Steps After Completion
- Explore Laravel ecosystem (Nova, Horizon, Telescope)
- Learn Laravel design patterns
- Contribute to open source Laravel packages
- Build a production application