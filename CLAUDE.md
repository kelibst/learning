# Laravel Learning Project

## Learning Context
- **Background**: 7 years of Next.js experience, basic Ruby on Rails MVC knowledge
- **PHP Experience**: Used PHP 7 years ago, need refresher on modern PHP 8.2+
- **Goal**: Master Laravel framework and modern PHP development practices
- **Current Stack**: Laravel 12 + Inertia.js + React (familiar territory from Next.js)

## Project Setup
- Laravel React Starter Kit with Inertia.js
- PHP 8.2+, Laravel 12
- Frontend: React with TypeScript, Vite
- Testing: Pest PHP
- Code Style: Laravel Pint

## Learning Approach
1. **Progressive Learning**: Start with PHP refresher, build up to advanced Laravel concepts
2. **Practical Exercises**: Each concept practiced in `exercise/` folder
3. **Knowledge Mapping**: Connect Laravel concepts to known Next.js/Rails patterns
4. **Activity Tracking**: Document progress in `plan/ACTIVITIES.md`

## Development Commands
```bash
# Development server with hot reload
composer run dev

# Run tests
composer run test

# Code formatting
./vendor/bin/pint

# Database operations
php artisan migrate
php artisan migrate:fresh --seed
```

## Key Differences from Next.js/Rails to Remember
- **Routing**: Laravel routes vs Next.js file-based routing
- **Components**: Blade templates vs React components (using Inertia.js bridge)
- **Data Fetching**: Eloquent ORM vs Prisma/Active Record
- **State Management**: Laravel session/cache vs React state/Zustand
- **API**: Laravel API routes vs Next.js API routes

## Coding Standards
- Follow PSR-12 coding standards
- Use Laravel naming conventions
- Keep controllers thin, use service classes for business logic
- Write tests for all new features
- Use type hints and return types consistently