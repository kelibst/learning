# PHP Basics Exercises

*Refresh modern PHP 8.2+ concepts before diving into Laravel*

## Exercise 1: Modern PHP Syntax Practice

**File**: `syntax-practice.php`

**Goals**:
- Practice PHP 8.0+ features (named arguments, match expressions, union types)
- Use PHP 8.1+ features (enums, readonly properties)
- Implement PHP 8.2+ features (readonly classes, DNF types)

**Tasks**:
1. Create an `OrderStatus` enum with methods
2. Build a `Product` class using constructor property promotion
3. Implement a `calculateTotal()` function using match expressions
4. Use union types for flexible parameter handling
5. Practice named arguments in function calls

---

## Exercise 2: OOP Patterns

**File**: `oop-patterns.php`

**Goals**:
- Understand modern PHP OOP concepts
- Practice interfaces, abstract classes, and traits
- Implement proper namespacing

**Tasks**:
1. Create an interface for `PaymentProcessor`
2. Implement multiple payment processors using the interface
3. Use an abstract `User` class with concrete implementations
4. Create a trait for `Timestampable` functionality
5. Organize code with proper namespaces

---

## Exercise 3: Error Handling

**File**: `error-handling.php`

**Goals**:
- Master PHP exception handling
- Create custom exceptions
- Implement proper error logging

**Tasks**:
1. Create domain-specific exception classes
2. Implement try/catch patterns
3. Use finally blocks appropriately
4. Practice exception chaining
5. Implement error logging strategies

---

## Exercise 4: Composer & Autoloading

**Directory**: `composer-autoloading/`

**Goals**:
- Understand PSR-4 autoloading
- Practice Composer dependency management
- Organize code with proper file structure

**Tasks**:
1. Create a `composer.json` file with PSR-4 autoloading
2. Organize classes in proper directory structure
3. Use Composer to manage dependencies
4. Implement autoloading for multiple namespaces
5. Create a simple application entry point

---

## Getting Started

1. **Create each exercise file** in this directory
2. **Implement the tasks** for each exercise
3. **Test your code** by running each file
4. **Check solutions** if you get stuck (coming soon)
5. **Move to Laravel fundamentals** once comfortable with modern PHP

## Success Criteria

Before moving to Laravel exercises, you should be comfortable with:
- ✅ PHP 8.2+ syntax and features
- ✅ Object-oriented programming concepts
- ✅ Exception handling patterns
- ✅ Composer and autoloading
- ✅ Modern PHP development practices

## Helpful Commands

```bash
# Run a PHP file
php syntax-practice.php

# Check PHP syntax
php -l syntax-practice.php

# Start with composer autoloading
cd composer-autoloading
composer install
php index.php
```

Ready to refresh your PHP skills? Start with `syntax-practice.php`! 🚀