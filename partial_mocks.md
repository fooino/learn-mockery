## Mockery Partial Mocks – A Practical Guide for Pest

Sometimes you need a mock that **partially** behaves like the real object. You want to mock *some* methods but let *other* methods execute their real code. This is where **partial mocks** come in.

Mockery offers three strategies for creating partial mocks:

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Runtime Partial Mocks (Recommended)

A **runtime partial mock** is the most flexible approach. You create a mock and then call `makePartial()` on it. The mock will:

- **Use your expectations** for methods you explicitly define
- **Defer to the real parent class** for any method you *don't* define expectations for

#### Creating a runtime partial

```php
$mock = Mockery::mock(UserService::class)->makePartial();
```

#### Real-world example

Imagine a `UserService` with two methods:
- `find()` – queries the database
- `sendWelcomeEmail()` – sends an actual email

You want to test `find()` without hitting the database, but you want `sendWelcomeEmail()` to run its real code.

```php
use App\Services\UserService;
use Mockery;

it('finds a user without hitting the database, but sends real email', function () {
    // Create a runtime partial mock
    $service = Mockery::mock(UserService::class)->makePartial();

    // Mock only the database method
    $service->shouldReceive('find')
            ->once()
            ->with(1)
            ->andReturn(['id' => 1, 'name' => 'Yan']);

    // This will call the REAL sendWelcomeEmail() implementation
    $service->sendWelcomeEmail(1);

    // And this returns our mocked data without hitting the DB
    $user = $service->find(1);
    expect($user['name'])->toBe('Yan');
});
```

**Key advantage:** You don't need to declare upfront which methods are mocked – Mockery figures it out based on your expectations.

---

### 2. Generated Partial Mocks (Traditional)

A **generated partial mock** defines **ahead of time** which methods will be mocked and which will remain real.

#### Creating a generated partial

Use square brackets to list the methods you want to mock:

```php
$mock = Mockery::mock('MyClass[foo,bar]');
```

Only `foo()` and `bar()` will be mocked – all other methods will call the real implementation.

#### With constructor arguments

If your class needs constructor arguments for unmocked methods to work properly:

```php
$mock = Mockery::mock('MyNamespace\MyClass[foo]', [$arg1, $arg2]);
```

#### Real-world example

```php
use App\Repositories\OrderRepository;
use Mockery;

it('mocks only specific methods', function () {
    // Only 'find' and 'save' are mocked – all other methods are real
    $repo = Mockery::mock('App\Repositories\OrderRepository[find,save]');

    // Set expectation for mocked methods
    $repo->shouldReceive('find')
         ->with(1)
         ->andReturn(['id' => 1, 'total' => 100]);

    // 'delete' is NOT mocked – it will call the real method
    $repo->delete(1);  // Real delete() runs

    $order = $repo->find(1);
    expect($order['total'])->toBe(100);
});
```

> ⚠️ **Important:** The Mockery documentation explicitly states: *"Even though we support generated partial test doubles, we do not recommend using them."* Prefer runtime partials instead.

---

### 3. Proxied Partial Mocks (For Final Classes)

A **proxied partial mock** is a "last resort". Use this when you need to mock a class that:

- Is marked `final` (cannot be extended)
- Has methods marked `final` (cannot be overridden)

#### Creating a proxied partial

Instead of passing a class name, pass an **actual instance**:

```php
$realObject = new MyClass();
$mock = Mockery::mock($realObject);
```

The mock acts as a **proxy** – it intercepts calls and routes them to the real object, *except* for methods where you've defined expectations.

#### Real-world example

```php
use App\Services\FinalPaymentGateway;
use Mockery;

it('mocks a final class method', function () {
    // FinalPaymentGateway is a final class – we can't extend it
    $realGateway = new FinalPaymentGateway();
    $mock = Mockery::mock($realGateway);

    // Mock the charge() method
    $mock->shouldReceive('charge')
         ->once()
         ->with(100)
         ->andReturn(['status' => 'success']);

    // Other methods (e.g., refund()) will call the REAL implementation
    $result = $mock->charge(100);
    expect($result['status'])->toBe('success');
});
```

**Tradeoff:** A proxied partial **will not pass typehint checks** for the class being mocked, because it doesn't extend that class – it's a separate proxy object.

---

### 4. The `passthru()` Expectation

With **any mock** (except Proxied Partials), you can use `passthru()` to call the real method while still verifying that the call happened.

This is useful when you want to:
- Verify a method was called
- **And** execute its real logic

```php
$mock = Mockery::mock(UserService::class)->makePartial();

// This will call the REAL method, but also verify it was called once
$mock->shouldReceive('calculateTotal')
     ->once()
     ->passthru();

$result = $mock->calculateTotal([10, 20, 30]);  // Real calculation runs
expect($result)->toBe(60);
```

**Compare with `andReturn()`:**

| | `passthru()` | `andReturn()` |
|---|---|---|
| Calls real method? | ✅ Yes | ❌ No |
| Returns real result? | ✅ Yes | ❌ Returns your fake value |
| Verifies call happened? | ✅ Yes | ✅ Yes |

---

### 5. Comparison Table

| Feature | Runtime Partial | Generated Partial | Proxied Partial |
|---------|----------------|-------------------|-----------------|
| **Syntax** | `mock()->makePartial()` | `mock('Class[method1,method2]')` | `mock(new Class())` |
| **When to mock** | At runtime (based on expectations) | Ahead of time (declared upfront) | At runtime |
| **Can mock final classes?** | ❌ No | ❌ No | ✅ Yes |
| **Can mock final methods?** | ❌ No | ❌ No | ✅ Yes |
| **Passes typehints?** | ✅ Yes | ✅ Yes | ❌ No |
| **Recommended?** | ✅ **Yes** | ❌ No | ⚠️ Last resort |

---

### 6. Complete Pest Example – Runtime Partial

Here's a full test showing a runtime partial in action:

```php
use App\Services\OrderService;
use App\Repositories\OrderRepository;
use App\Mail\InvoiceMailer;
use Mockery;

it('processes order with partial mock', function () {
    // Create a runtime partial mock of the service itself
    $service = Mockery::mock(OrderService::class)->makePartial();

    // Mock only the database call
    $service->shouldReceive('getOrderFromDb')
            ->once()
            ->with(1)
            ->andReturn(['id' => 1, 'items' => [['price' => 50]]]);

    // Mock the email sending (avoid real emails)
    $service->shouldReceive('sendInvoiceEmail')
            ->once()
            ->with(1)
            ->andReturn(true);

    // All OTHER methods (e.g., calculateTotal, formatResponse)
    // will call the REAL implementations

    $result = $service->processOrder(1);

    expect($result['status'])->toBe('processed');
});

afterEach(function () {
    Mockery::close();
});
```

---

### 7. When to Use Each Type

| Scenario | Recommendation |
|----------|----------------|
| You want to mock **a few methods** but keep the rest real | ✅ **Runtime partial** – most flexible and recommended |
| You're working with a **final class** | ⚠️ **Proxied partial** – your only option |
| You need to **verify a call happened** AND run real code | ✅ Use `passthru()` with any mock |
| You're tempted to use a **generated partial** | ❌ Don't – use a runtime partial instead |

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Runtime partial | `Mockery::mock(Class::class)->makePartial()` |
| Generated partial (not recommended) | `Mockery::mock('Class[method1,method2]')` |
| Proxied partial (for final classes) | `Mockery::mock(new Class())` |
| Call real method but verify it | `->shouldReceive('method')->passthru()` |
| Mock specific method, keep rest real | `->shouldReceive('method')->andReturn($value)` |

---

### Key Takeaways

1. **Runtime partials are the recommended approach** – they're flexible and don't require you to declare mocked methods upfront.
2. **Use `makePartial()`** to create a runtime partial – the mock will defer to real methods unless you define an expectation.
3. **Proxied partials are for final classes only** – they come with a tradeoff (they don't pass typehints).
4. **`passthru()` lets you verify AND execute** – use it when you want real behavior but still need to assert the method was called.
5. **Avoid generated partials** – they're a legacy feature and not recommended.