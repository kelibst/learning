# Database & Eloquent ORM Exercises

*Master Laravel's database layer and Eloquent ORM*

## Exercise 1: Database Design & Migrations

**Directory**: `migrations/`

**Goals**:
- Design relational database schemas
- Master Laravel migrations
- Practice database relationships

**Tasks**:
1. **Blog System Schema** - Users, posts, comments, categories, tags
2. **E-commerce Schema** - Products, orders, customers, categories
3. **Social Media Schema** - Users, posts, likes, follows, messages
4. **Complex Relationships** - Many-to-many with pivot tables
5. **Migration Rollbacks** - Practice up/down methods

**Schema to Implement**:
```sql
-- Blog System
users (id, name, email, email_verified_at, password, created_at, updated_at)
posts (id, user_id, title, content, published_at, created_at, updated_at)
comments (id, post_id, user_id, content, created_at, updated_at)
categories (id, name, slug, created_at, updated_at)
tags (id, name, slug, created_at, updated_at)
post_category (post_id, category_id)
post_tag (post_id, tag_id)
```

**Artisan Commands**:
```bash
php artisan make:migration create_posts_table
php artisan make:migration create_post_category_pivot_table
php artisan migrate
php artisan migrate:rollback
```

---

## Exercise 2: Eloquent Models & Relationships

**Directory**: `models/`

**Goals**:
- Create Eloquent models with proper relationships
- Understand different relationship types
- Practice model configuration

**Tasks**:
1. **Basic Models** - User, Post, Comment models
2. **One-to-Many** - User has many posts, Post has many comments
3. **Many-to-Many** - Posts belong to many categories and tags
4. **Polymorphic** - Comments can belong to posts or other comments (replies)
5. **Through Relationships** - Get all comments for a user through posts

**Model Relationships to Implement**:
```php
// User.php
public function posts() // hasMany
public function comments() // hasMany
public function publishedPosts() // hasMany with conditions

// Post.php
public function user() // belongsTo
public function comments() // hasMany
public function categories() // belongsToMany
public function tags() // belongsToMany

// Comment.php
public function user() // belongsTo
public function post() // belongsTo
public function commentable() // morphTo (for polymorphic)
public function replies() // hasMany (self-referencing)
```

---

## Exercise 3: Database Seeding & Factories

**Directory**: `seeders/`

**Goals**:
- Create realistic test data
- Master factory patterns
- Seed databases efficiently

**Tasks**:
1. **Model Factories** - Create factories for all models
2. **Relationship Seeding** - Seed related models together
3. **Realistic Data** - Use Faker for believable content
4. **Seeder Classes** - Organize seeding logic
5. **Production Seeds** - Safe seeding for production

**Factory Examples**:
```php
// UserFactory.php
public function definition()
{
    return [
        'name' => fake()->name(),
        'email' => fake()->unique()->safeEmail(),
        'email_verified_at' => now(),
        'password' => Hash::make('password'),
    ];
}

// PostFactory.php
public function definition()
{
    return [
        'title' => fake()->sentence(),
        'content' => fake()->paragraphs(3, true),
        'published_at' => fake()->optional()->dateTimeBetween('-1 year'),
    ];
}
```

**Seeder Usage**:
```bash
php artisan make:factory PostFactory
php artisan make:seeder BlogSeeder
php artisan db:seed --class=BlogSeeder
```

---

## Exercise 4: Advanced Eloquent Queries

**Directory**: `queries/`

**Goals**:
- Write complex database queries
- Optimize query performance
- Master Eloquent query builder

**Tasks**:
1. **Complex Queries** - Multi-table joins and subqueries
2. **Query Scopes** - Reusable query logic
3. **Eager Loading** - Prevent N+1 query problems
4. **Aggregations** - Count, sum, average calculations
5. **Raw Queries** - When Eloquent isn't enough

**Query Examples to Implement**:
```php
// Find popular posts (most comments)
Post::withCount('comments')
    ->orderBy('comments_count', 'desc')
    ->take(10)
    ->get();

// Get users with their published posts and comment counts
User::with(['posts' => function ($query) {
    $query->whereNotNull('published_at')
          ->withCount('comments');
}])->get();

// Find posts in multiple categories
Post::whereHas('categories', function ($query) {
    $query->whereIn('slug', ['laravel', 'php']);
})->get();

// Complex aggregation
User::selectRaw('users.*, COUNT(posts.id) as post_count, AVG(comments_count) as avg_comments')
    ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
    ->leftJoin('comments', 'posts.id', '=', 'comments.post_id')
    ->groupBy('users.id')
    ->havingRaw('post_count > ?', [5])
    ->get();
```

---

## Exercise 5: Model Events & Observers

**Directory**: `observers/`

**Goals**:
- React to model lifecycle events
- Implement cross-cutting concerns
- Maintain data consistency

**Tasks**:
1. **Model Events** - Listen to creating, created, updating, etc.
2. **Observer Classes** - Organize event handlers
3. **Data Consistency** - Update related models automatically
4. **Audit Logging** - Track model changes
5. **Cache Invalidation** - Clear cache when models change

**Observer Example**:
```php
// PostObserver.php
class PostObserver
{
    public function creating(Post $post)
    {
        // Set default values, validate data
    }

    public function created(Post $post)
    {
        // Send notifications, update counters
    }

    public function updated(Post $post)
    {
        // Clear cache, audit changes
    }

    public function deleting(Post $post)
    {
        // Clean up related data
    }
}
```

---

## Exercise 6: Database Performance & Optimization

**Directory**: `performance/`

**Goals**:
- Identify and fix N+1 query problems
- Optimize database queries
- Implement caching strategies

**Tasks**:
1. **Query Optimization** - Use EXPLAIN to analyze queries
2. **Eager Loading** - Load relationships efficiently
3. **Database Indexes** - Add indexes for common queries
4. **Query Caching** - Cache expensive queries
5. **Pagination** - Handle large datasets efficiently

**Performance Techniques**:
```php
// N+1 Problem Example and Solution
// BAD: N+1 queries
$posts = Post::all();
foreach ($posts as $post) {
    echo $post->user->name; // New query for each post
}

// GOOD: Eager loading
$posts = Post::with('user')->get();
foreach ($posts as $post) {
    echo $post->user->name; // No additional queries
}

// Complex eager loading
Post::with([
    'user:id,name,email',
    'comments.user:id,name',
    'categories:id,name'
])->paginate(15);

// Query caching
Cache::remember('popular-posts', 3600, function () {
    return Post::withCount('comments')
               ->orderBy('comments_count', 'desc')
               ->take(10)
               ->get();
});
```

---

## Real-World Practice Project

### Complete Blog System with Dashboard

**Goal**: Build a feature-complete blog with admin dashboard

**Features**:
- **Public Blog**: List posts, view post details, comments
- **Admin Dashboard**: Manage posts, categories, tags, users
- **Author Area**: Authors can manage their own posts
- **Analytics**: Post views, comment statistics, user activity

**Advanced Database Features**:
- Full-text search on posts
- Post view tracking
- User activity logging
- Soft deletes for posts and comments
- Database transactions for complex operations

**Performance Requirements**:
- Handle 1000+ posts efficiently
- Implement proper pagination
- Cache popular content
- Optimize for mobile performance

---

## Success Criteria

Before moving to authentication exercises, you should have:
- ✅ Designed and implemented complex database schemas
- ✅ Created models with all relationship types
- ✅ Written efficient queries avoiding N+1 problems
- ✅ Implemented model observers for business logic
- ✅ Optimized database performance with caching and indexing
- ✅ Built a complete CRUD system with proper validation

## Helpful Commands

```bash
# Database operations
php artisan migrate:fresh --seed
php artisan db:seed --class=BlogSeeder

# Model creation
php artisan make:model Post -mfs  # Model + migration + factory + seeder
php artisan make:observer PostObserver

# Database debugging
php artisan tinker
>>> User::with('posts')->get()  # Test relationships in REPL

# Performance monitoring
composer require barryvdh/laravel-debugbar --dev
```

Ready to master Laravel's database layer? Start with designing your blog schema! 🗄️