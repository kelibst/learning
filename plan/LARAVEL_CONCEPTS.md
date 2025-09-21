# Laravel Concepts Mapped to Next.js/Rails Knowledge

*Understanding Laravel through the lens of frameworks you already know*

## Architecture Comparison

| Concept | Next.js | Rails | Laravel |
|---------|---------|-------|---------|
| **Routing** | File-based (`pages/` or `app/`) | `routes.rb` | `routes/web.php` |
| **Components** | React Components | Partials/Views | Blade Components |
| **Data Layer** | Prisma/SQL | Active Record | Eloquent ORM |
| **API Routes** | `pages/api/` or `app/api/` | Controllers | API Controllers |
| **Middleware** | Middleware functions | Filters/Concerns | Middleware classes |
| **State Management** | React State/Zustand | Session/Instance vars | Session/Cache |
| **Authentication** | NextAuth.js | Devise | Laravel Fortify |
| **Database Migrations** | Prisma migrate | Rails migrations | Artisan migrations |
| **Testing** | Jest/Vitest | RSpec/Minitest | Pest/PHPUnit |

---

## 1. Routing Systems

### Next.js (File-based)
```javascript
// pages/users/[id].js or app/users/[id]/page.js
export default function UserProfile({ params }) {
  return <div>User {params.id}</div>
}

// Automatic API route
// pages/api/users/[id].js
export default function handler(req, res) {
  res.json({ user: req.query.id })
}
```

### Rails (Convention-based)
```ruby
# config/routes.rb
Rails.application.routes.draw do
  resources :users, only: [:show, :index]
  namespace :api do
    resources :users
  end
end

# app/controllers/users_controller.rb
class UsersController < ApplicationController
  def show
    @user = User.find(params[:id])
  end
end
```

### Laravel (Explicit)
```php
// routes/web.php
Route::get('/users/{id}', [UserController::class, 'show'])->name('users.show');
Route::resource('users', UserController::class);

// routes/api.php
Route::apiResource('users', UserController::class);

// app/Http/Controllers/UserController.php
class UserController extends Controller
{
    public function show(User $user): View
    {
        return view('users.show', compact('user'));
    }
}
```

**Key Laravel Difference**: Routes are explicitly defined, giving you complete control but requiring more setup.

---

## 2. Data Fetching & Models

### Next.js (with Prisma)
```javascript
// lib/prisma.js
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

// pages/users/[id].js
export async function getServerSideProps({ params }) {
  const user = await prisma.user.findUnique({
    where: { id: params.id },
    include: { posts: true }
  })
  return { props: { user } }
}
```

### Rails (Active Record)
```ruby
# app/models/user.rb
class User < ApplicationRecord
  has_many :posts
  validates :email, presence: true, uniqueness: true
end

# In controller
def show
  @user = User.includes(:posts).find(params[:id])
end
```

### Laravel (Eloquent)
```php
// app/Models/User.php
class User extends Model
{
    protected $fillable = ['name', 'email'];

    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}

// In controller
public function show(User $user): View
{
    $user->load('posts'); // Eager loading
    return view('users.show', compact('user'));
}
```

**Key Similarities**:
- Laravel's Eloquent is very similar to Rails' Active Record
- Both use the "model" concept vs Next.js's more functional approach
- Relationships are defined in models, not at query time

---

## 3. Frontend Integration

### Next.js (Integrated)
```javascript
// Direct React components
export default function UserProfile({ user }) {
  const [editing, setEditing] = useState(false)

  return (
    <div>
      <h1>{user.name}</h1>
      {editing && <EditForm user={user} />}
    </div>
  )
}
```

### Rails (Traditional)
```erb
<!-- app/views/users/show.html.erb -->
<div>
  <h1><%= @user.name %></h1>
  <%= form_with model: @user do |form| %>
    <!-- form fields -->
  <% end %>
</div>
```

### Laravel (with Inertia.js - Best of Both Worlds!)
```php
// Controller
public function show(User $user): Response
{
    return Inertia::render('Users/Show', [
        'user' => $user->load('posts'),
        'canEdit' => auth()->user()->can('update', $user)
    ]);
}
```

```javascript
// resources/js/Pages/Users/Show.jsx
export default function Show({ user, canEdit }) {
  const [editing, setEditing] = useState(false)

  return (
    <div>
      <h1>{user.name}</h1>
      {canEdit && editing && <EditForm user={user} />}
    </div>
  )
}
```

**Key Advantage**: With your setup, you get React components (familiar from Next.js) + Laravel backend!

---

## 4. Form Handling & Validation

### Next.js
```javascript
// Client-side validation with libraries like Zod
import { z } from 'zod'

const userSchema = z.object({
  name: z.string().min(1),
  email: z.string().email()
})

function UserForm() {
  const handleSubmit = async (data) => {
    const result = userSchema.safeParse(data)
    if (result.success) {
      await fetch('/api/users', {
        method: 'POST',
        body: JSON.stringify(result.data)
      })
    }
  }
}
```

### Rails
```ruby
# app/models/user.rb
class User < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }
end

# Controller
def create
  @user = User.new(user_params)
  if @user.save
    redirect_to @user
  else
    render :new, status: :unprocessable_entity
  end
end
```

### Laravel
```php
// app/Http/Requests/StoreUserRequest.php
class StoreUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
        ];
    }
}

// Controller
public function store(StoreUserRequest $request): RedirectResponse
{
    $user = User::create($request->validated());
    return redirect()->route('users.show', $user);
}
```

**Key Laravel Feature**: Form Request classes centralize validation logic, similar to Zod schemas but server-side.

---

## 5. Authentication

### Next.js (NextAuth.js)
```javascript
// pages/api/auth/[...nextauth].js
export default NextAuth({
  providers: [
    CredentialsProvider({
      async authorize(credentials) {
        // Verify credentials
        return user
      }
    })
  ]
})

// Protecting pages
export { default } from 'next-auth/middleware'
export const config = { matcher: ['/dashboard/:path*'] }
```

### Rails (Devise)
```ruby
# Gemfile
gem 'devise'

# app/models/user.rb
class User < ApplicationRecord
  devise :database_authenticatable, :registerable
end

# Controller
before_action :authenticate_user!
```

### Laravel (Fortify + Inertia)
```php
// config/fortify.php - Features enabled
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
],

// Protecting routes
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});

// In React components
export default function Dashboard({ auth }) {
  // auth.user automatically passed by Inertia middleware
  return <div>Welcome {auth.user.name}</div>
}
```

**Key Advantage**: Your Laravel setup includes Fortify, which handles auth similar to Devise but integrates seamlessly with Inertia.js.

---

## 6. Database Migrations

### Next.js (Prisma)
```javascript
// prisma/schema.prisma
model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  posts Post[]
}

// Terminal
npx prisma migrate dev --name add_users_table
```

### Rails
```ruby
# Terminal
rails generate migration CreateUsers name:string email:string
rails db:migrate

# Migration file
class CreateUsers < ActiveRecord::Migration[7.0]
  def change
    create_table :users do |t|
      t.string :name
      t.string :email
      t.timestamps
    end
  end
end
```

### Laravel
```php
// Terminal
php artisan make:migration create_users_table

// Migration file
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamps();
        });
    }
};

// Run migrations
php artisan migrate
```

**Key Similarities**: Laravel migrations are very similar to Rails - both use classes and fluent APIs.

---

## 7. Testing

### Next.js (Jest/Vitest)
```javascript
// __tests__/user.test.js
import { render, screen } from '@testing-library/react'
import UserProfile from '../pages/users/[id]'

test('displays user name', () => {
  render(<UserProfile user={{ name: 'John' }} />)
  expect(screen.getByText('John')).toBeInTheDocument()
})
```

### Rails (RSpec)
```ruby
# spec/models/user_spec.rb
RSpec.describe User, type: :model do
  it 'validates email presence' do
    user = User.new(name: 'John')
    expect(user).not_to be_valid
    expect(user.errors[:email]).to include("can't be blank")
  end
end
```

### Laravel (Pest)
```php
// tests/Feature/UserTest.php
test('user profile displays name', function () {
    $user = User::factory()->create(['name' => 'John']);

    $this->actingAs($user)
         ->get(route('users.show', $user))
         ->assertSee('John');
});

// tests/Unit/UserTest.php
test('user validates email', function () {
    expect(fn() => User::create(['name' => 'John']))
        ->toThrow(ValidationException::class);
});
```

**Key Laravel Advantage**: Pest syntax is very clean and expressive, similar to Jest but for PHP.

---

## 8. Key Mental Shifts

### From Next.js to Laravel + Inertia.js

1. **Server-Side First**: While Next.js can be server-side, Laravel is server-first. Business logic lives in PHP, not JavaScript.

2. **Explicit vs Convention**: Laravel is more explicit than Rails but less convention-heavy than Rails.

3. **Type Safety**: With your React + TypeScript frontend and PHP 8.2+ backend, you get strong typing on both ends.

4. **State Management**: Instead of React state for everything, use Laravel's session, cache, and database more heavily.

### Mental Model Transition

```javascript
// Next.js thinking
const [users, setUsers] = useState([])
useEffect(() => {
  fetch('/api/users').then(setUsers)
}, [])

// Laravel + Inertia thinking
// Controller handles data fetching
public function index(): Response {
    return Inertia::render('Users/Index', [
        'users' => User::paginate(10)
    ]);
}

// React component receives data as props
export default function Index({ users }) {
    // No useState for initial data - it's passed as props
    return <UserList users={users} />
}
```

---

## What Makes Laravel Unique

1. **Artisan CLI**: Like Rails console but more extensive
2. **Service Container**: Advanced dependency injection (more powerful than most JS frameworks)
3. **Eloquent Collections**: Powerful data manipulation (like Lodash but built-in)
4. **Jobs & Queues**: Built-in background job processing
5. **Events & Broadcasting**: Real-time features out of the box

Your combination of Laravel + Inertia.js + React gives you the best of all worlds: Laravel's robust backend with React's interactive frontend!