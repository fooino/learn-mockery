## Alternative Syntax – `allows()` and `expects()` – A Practical Guide for Pest

Mockery 1.0.0 introduced a more natural PHP‑style syntax for defining method expectations. Instead of using `shouldReceive()` with strings, you can now use `allows()` (for stubs) and `expects()` (for mocks). This makes your tests more readable and IDE‑friendly.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. `allows()` – Creating Stubs

Use `allows()` when you want to **stub** a method – i.e., define a return value **without caring whether the method is actually called** or how many times.

#### 1.1. Stub multiple methods at once

You can pass an associative array of method → return value pairs.

**New syntax (`allows()` with array):**
```php
$mock = Mockery::mock(UserService::class);

$mock->allows([
    'find' => $user,
    'save' => true,
]);
```

**Equivalent traditional syntax (`shouldReceive()` with array):**
```php
$mock->shouldReceive([
    'find' => $user,
    'save' => true,
]);
```

> ⚠️ When using the array form, Mockery **ignores arguments** – any call to `find()` will return `$user`, regardless of what you pass.

#### 1.2. Stub with specific arguments

If you want to differentiate by arguments, chain the method call directly.

**New syntax (fluent):**
```php
$mock->allows()
     ->find(1)                // only calls with argument 1
     ->andReturn($user);
```

**Equivalent traditional syntax:**
```php
$mock->shouldReceive('find')
     ->with(1)
     ->andReturn($user);
```

#### 1.3. Real‑world Pest example

```php
it('returns the user name from the service', function () {
    $user = new User(['name' => 'Yan']);
    $service = Mockery::mock(UserService::class);

    // We don't care if find() is called – we just say what to return
    $service->allows()
            ->find(1)
            ->andReturn($user);

    $result = $service->find(1);

    expect($result->name)->toBe('Yan');
});
```

---

### 2. `expects()` – Creating Mocks

Use `expects()` when you need a **mock** – you want to **verify that a method was called** with certain arguments, and optionally a specific number of times.

**Important:** `expects()` **implies a call count of exactly once** by default. This is equivalent to adding `->once()` in the old syntax.

#### 2.1. Basic usage (called exactly once)

**New syntax:**
```php
$mock = Mockery::mock(NotificationService::class);

$mock->expects()
     ->send('user@example.com', 'Welcome!')
     ->andReturn(true);
```

**Equivalent traditional syntax:**
```php
$mock->shouldReceive('send')
     ->once()
     ->with('user@example.com', 'Welcome!')
     ->andReturn(true);
```

#### 2.2. Changing the call count

You can explicitly specify the number of expected calls using `times()`, `twice()`, `never()`, etc.

**New syntax:**
```php
$mock->expects()
     ->send('user@example.com', 'Welcome!')
     ->twice()                // must be called exactly 2 times
     ->andReturn(true);
```

**Equivalent traditional syntax:**
```php
$mock->shouldReceive('send')
     ->twice()
     ->with('user@example.com', 'Welcome!')
     ->andReturn(true);
```

#### 2.3. Real‑world Pest example

```php
it('sends a welcome email upon registration', function () {
    $mailer = Mockery::mock(MailerInterface::class);

    // We expect send() to be called once with these exact arguments
    $mailer->expects()
           ->send('new@user.com', Mockery::type('string'))
           ->andReturn(true);

    $registrar = new UserRegistrar($mailer);
    $registrar->register('new@user.com');

    // If send() wasn't called, or called with wrong args,
    // Mockery::close() will throw an exception.
});
```

---

### 3. Why Use the New Syntax?

| Benefit | Explanation |
|---------|-------------|
| **Readability** | `$mock->allows()->find(1)->andReturn($user)` reads like plain English. |
| **IDE support** | Method names are actual method calls, not strings – your IDE can autocomplete and catch typos. |
| **Clear intent** | `allows()` = stub (return value only); `expects()` = mock (return + verification). |
| **Less boilerplate** | No need to write `'method'` as a string; no `->with()` for every argument. |

---

### 4. Complete Comparison Table

| Goal | New Syntax (`allows()` / `expects()`) | Traditional (`shouldReceive()`) |
|------|----------------------------------------|----------------------------------|
| **Stub** – return a value, no verification | `$mock->allows(['method' => $value]);` | `$mock->shouldReceive(['method' => $value]);` |
| **Stub** – with specific arguments | `$mock->allows()->method($arg)->andReturn($value);` | `$mock->shouldReceive('method')->with($arg)->andReturn($value);` |
| **Mock** – verify call (once by default) | `$mock->expects()->method($arg)->andReturn($value);` | `$mock->shouldReceive('method')->once()->with($arg)->andReturn($value);` |
| **Mock** – verify call count (e.g., twice) | `$mock->expects()->method($arg)->twice()->andReturn($value);` | `$mock->shouldReceive('method')->twice()->with($arg)->andReturn($value);` |
| **Mock** – verify no call | `$mock->expects()->method($arg)->never();` | `$mock->shouldReceive('method')->never()->with($arg);` |

---

### 5. Key Takeaways

1. **Use `allows()` for stubs** – when you only need fake return data.
2. **Use `expects()` for mocks** – when you also need to verify that the method was called.
3. **`expects()` automatically adds `->once()`**, so if you need a different count, explicitly call `->twice()`, `->times(3)`, `->never()`, etc.
4. **You can mix both syntaxes** in the same test, or even in the same project. The new syntax is purely syntactic sugar.
5. **Always close Mockery** with `Mockery::close()` after each test to trigger verification.

---

### 6. Full Pest Example Using Both

```php
use App\Services\PaymentProcessor;
use App\Repositories\OrderRepository;
use App\Mail\InvoiceMailer;
use Mockery;

it('processes payment and sends invoice', function () {
    $orderRepo = Mockery::mock(OrderRepository::class);
    $mailer = Mockery::mock(InvoiceMailer::class);

    // Stub – we just need a fake order, no verification needed
    $orderRepo->allows()
              ->find(1)
              ->andReturn(['id' => 1, 'total' => 100]);

    // Mock – we verify that the invoice is sent exactly once
    $mailer->expects()
           ->send(1, Mockery::any())
           ->andReturn(true);

    $processor = new PaymentProcessor($orderRepo, $mailer);
    $processor->pay(1);

    // If mailer->send() wasn't called, Mockery::close() will fail the test
});

afterEach(function () {
    Mockery::close();
});
```

---