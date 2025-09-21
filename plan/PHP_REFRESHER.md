# PHP Refresher Guide

*A quick refresher on modern PHP for developers coming from 7+ years ago*

## What's New Since PHP 7

### PHP 8.0+ Game Changers

#### 1. **Named Arguments** (PHP 8.0)
```php
// Old way
function createUser($name, $email, $verified = false, $admin = false) {
    // ...
}
createUser('John', 'john@example.com', false, true); // What does true mean?

// New way - much clearer!
createUser(
    name: 'John',
    email: 'john@example.com',
    admin: true
);
```

#### 2. **Union Types** (PHP 8.0)
```php
// Before: using docblocks
/**
 * @param string|int $id
 */
function findUser($id) { }

// Now: native union types
function findUser(string|int $id): User|null {
    return $id ? new User() : null;
}
```

#### 3. **Match Expression** (PHP 8.0)
```php
// Old switch
switch ($status) {
    case 'pending':
        return 'Waiting';
    case 'approved':
        return 'Active';
    default:
        return 'Unknown';
}

// New match - returns value directly
return match($status) {
    'pending' => 'Waiting',
    'approved' => 'Active',
    default => 'Unknown',
};
```

#### 4. **Attributes** (PHP 8.0) - Like Decorators
```php
// Laravel uses these heavily
#[Route('/users/{id}')]
#[Middleware(['auth', 'verified'])]
class UserController
{
    #[Cache(ttl: 3600)]
    public function show(int $id): User
    {
        return User::find($id);
    }
}
```

#### 5. **Constructor Property Promotion** (PHP 8.0)
```php
// Old verbose way
class User {
    public string $name;
    public string $email;

    public function __construct(string $name, string $email) {
        $this->name = $name;
        $this->email = $email;
    }
}

// New concise way
class User {
    public function __construct(
        public string $name,
        public string $email,
    ) {}
}
```

#### 6. **Enums** (PHP 8.1)
```php
// Before: constants or class constants
class Status {
    const PENDING = 'pending';
    const APPROVED = 'approved';
}

// Now: proper enums
enum Status: string {
    case PENDING = 'pending';
    case APPROVED = 'approved';
    case REJECTED = 'rejected';

    public function label(): string {
        return match($this) {
            self::PENDING => 'Waiting for Review',
            self::APPROVED => 'Active',
            self::REJECTED => 'Denied',
        };
    }
}

// Usage
$status = Status::PENDING;
echo $status->label(); // "Waiting for Review"
```

#### 7. **Readonly Properties** (PHP 8.1)
```php
class User {
    public function __construct(
        public readonly string $id,
        public readonly string $email,
    ) {}
}

$user = new User('123', 'john@example.com');
// $user->id = '456'; // Error! Cannot modify readonly property
```

---

## Essential Modern PHP Concepts

### 1. **Strict Types** (Always Use This!)
```php
<?php
declare(strict_types=1);

// This prevents PHP from auto-converting types
function addNumbers(int $a, int $b): int {
    return $a + $b;
}

// addNumbers('2', '3'); // TypeError in strict mode
addNumbers(2, 3); // ✓ Works
```

### 2. **Type Declarations Everywhere**
```php
// Always specify parameter and return types
class UserService {
    public function __construct(
        private UserRepository $repository,
        private EmailService $emailService,
    ) {}

    public function createUser(array $data): User {
        $user = $this->repository->create($data);
        $this->emailService->sendWelcome($user);
        return $user;
    }

    public function findUsers(int $limit = 10): Collection {
        return $this->repository->paginate($limit);
    }
}
```

### 3. **Nullsafe Operator** (PHP 8.0)
```php
// Before - lots of checks
if ($user && $user->profile && $user->profile->address) {
    echo $user->profile->address->city;
}

// After - nullsafe operator
echo $user?->profile?->address?->city;
```

### 4. **Array Destructuring & Spread**
```php
// Destructuring
$user = ['John', 'Doe', 30];
[$firstName, $lastName, $age] = $user;

// Spread operator in arrays
$baseConfig = ['debug' => false];
$config = [...$baseConfig, 'cache' => true];

// In function calls
function logMessage(string $level, string $message, array $context = []) {
    // ...
}
$params = ['error', 'Something went wrong'];
logMessage(...$params);
```

---

## Modern PHP Patterns for Laravel

### 1. **Service Classes**
```php
class OrderService {
    public function __construct(
        private PaymentService $payment,
        private EmailService $email,
        private OrderRepository $orders,
    ) {}

    public function processOrder(Order $order): bool {
        try {
            $this->payment->charge($order);
            $this->orders->markAsPaid($order);
            $this->email->sendReceipt($order);
            return true;
        } catch (PaymentException $e) {
            $this->orders->markAsFailed($order, $e->getMessage());
            return false;
        }
    }
}
```

### 2. **Data Transfer Objects (DTOs)**
```php
class CreateUserRequest {
    public function __construct(
        public readonly string $name,
        public readonly string $email,
        public readonly string $password,
        public readonly bool $isAdmin = false,
    ) {}

    public static function fromArray(array $data): self {
        return new self(
            name: $data['name'],
            email: $data['email'],
            password: $data['password'],
            isAdmin: $data['is_admin'] ?? false,
        );
    }
}
```

### 3. **Value Objects**
```php
class Email {
    private string $value;

    public function __construct(string $email) {
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException('Invalid email format');
        }
        $this->value = strtolower($email);
    }

    public function toString(): string {
        return $this->value;
    }

    public function domain(): string {
        return substr($this->value, strpos($this->value, '@') + 1);
    }
}
```

---

## Error Handling Best Practices

### 1. **Custom Exceptions**
```php
// Domain-specific exceptions
class UserNotFoundException extends Exception {
    public function __construct(int $userId) {
        parent::__construct("User with ID {$userId} not found");
    }
}

class ValidationException extends Exception {
    public function __construct(
        public readonly array $errors,
        string $message = 'Validation failed'
    ) {
        parent::__construct($message);
    }
}
```

### 2. **Exception Handling Patterns**
```php
class UserController {
    public function show(int $id): JsonResponse {
        try {
            $user = $this->userService->findById($id);
            return response()->json($user);
        } catch (UserNotFoundException $e) {
            return response()->json(['error' => $e->getMessage()], 404);
        } catch (Exception $e) {
            logger()->error('Unexpected error in UserController::show', [
                'user_id' => $id,
                'error' => $e->getMessage(),
            ]);
            return response()->json(['error' => 'Internal server error'], 500);
        }
    }
}
```

---

## PHP 8.2+ Quality of Life Improvements

### 1. **Dynamic Properties Deprecation**
```php
// This is now deprecated (generates warning)
$user = new stdClass();
$user->name = 'John'; // Warning in PHP 8.2+

// Use proper classes or arrays instead
class User {
    public string $name;
}
```

### 2. **Readonly Classes** (PHP 8.2)
```php
readonly class UserData {
    public function __construct(
        public string $name,
        public string $email,
        public int $age,
    ) {}
}

// All properties are automatically readonly
```

### 3. **Disjunctive Normal Form Types** (PHP 8.2)
```php
// More complex union types
function process((A&B)|C $input): (X&Y)|Z {
    // Complex type combinations
}
```

---

## Tools You Should Know

### 1. **Composer** (Essential)
```bash
# Install dependencies
composer install

# Add new package
composer require laravel/sanctum

# Development dependencies
composer require --dev pestphp/pest

# Autoload optimization
composer dump-autoload -o
```

### 2. **PHP CodeSniffer & Laravel Pint**
```bash
# Laravel Pint (Laravel's code formatter)
./vendor/bin/pint

# Custom rules
./vendor/bin/pint --config=pint.json
```

### 3. **PHPStan/Psalm** (Static Analysis)
```bash
# Install PHPStan
composer require --dev phpstan/phpstan

# Run analysis
./vendor/bin/phpstan analyse
```

---

## Next Steps

1. **Practice Modern Syntax**: Rewrite old PHP code using new features
2. **Learn Laravel Conventions**: How Laravel uses these PHP features
3. **Set Up Development Environment**: Proper IDE support for PHP 8.2+
4. **Read Laravel Source**: See how Laravel itself uses modern PHP

Remember: Laravel embraces all these modern PHP features, so understanding them will make you much more effective with the framework!