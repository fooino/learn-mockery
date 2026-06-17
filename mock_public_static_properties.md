## Mockery Public Static Properties & Methods – A Practical Guide for Pest

Mocking static methods and properties is **fundamentally different** from mocking instance methods. This guide explains why and shows you the only way to do it in Mockery.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Why Static Methods Are Hard to Mock

Static methods are **not called on real objects** – they're called on the class itself. Normal mock objects can't mock them because:

- A mock extends the real class and overrides instance methods
- Static methods are bound to the class, not to an instance
- You can't "inject" a mock for a static call – the code calls `ClassName::method()` directly

**Example of the problem:**

```php
class UserService
{
    public function getConfig()
    {
        // This calls the REAL static method – you can't inject a mock here
        return Config::get('app.timezone');
    }
}
```

You can't replace `Config::get()` with a mock because it's hard-coded.

---

### 2. The Solution – Alias Mocks

Mockery supports **alias mocks** – mocks that represent a class name and intercept **all** static calls to that class.

#### Creating an alias mock

Prefix the class name with `alias:`:

```php
$mock = Mockery::mock('alias:Config');
```

**Important:** The class must **NOT** be currently loaded (via autoloading or `require`) when you create the alias mock. Mockery creates a class alias that blocks the normal loading and redirects all calls to your mock.

#### Setting expectations on static methods

Once you have an alias mock, you set expectations exactly the same way:

```php
$mock = Mockery::mock('alias:Config');

$mock->shouldReceive('get')
     ->once()
     ->with('app.timezone')
     ->andReturn('Europe/London');
```

Now **any** call to `Config::get('app.timezone')` anywhere in your code will return `'Europe/London'`.

---

### 3. Complete Pest Example

```php
use App\Services\UserService;
use App\Config;
use Mockery;

it('returns the configured timezone', function () {
    // 1. Create an alias mock for the Config class
    //    Config must NOT be loaded yet
    $configMock = Mockery::mock('alias:Config');
    
    // 2. Set expectation on the static method
    $configMock->shouldReceive('get')
               ->once()
               ->with('app.timezone')
               ->andReturn('Europe/London');
    
    // 3. Run your code – it will call Config::get() statically
    $service = new UserService();
    $timezone = $service->getConfig();
    
    // 4. Assert
    expect($timezone)->toBe('Europe/London');
});

afterEach(function () {
    Mockery::close();
});
```

---

### 4. Important Rules & Limitations

| Rule | Why |
|------|-----|
| **Class must NOT be loaded** | The `alias:` prefix tells Mockery to create a class alias *before* the real class is loaded. If the class is already loaded, you'll get a fatal error. |
| **Alias mocks are global** | Once created, **every** static call to that class in your entire test will go to the mock. |
| **Cannot have two alias mocks for the same class** | You can't redefine the same class alias. Run each test with alias mocks in a separate PHP process. |
| **Not recommended for general use** | Mockery's docs explicitly say: *"Even though aliasing classes is supported, we do not recommend it."* |

---

### 5. The `overload:` Prefix – For Instantiated Classes

If you need to mock a class that is **instantiated** (not just called statically), use `overload:` instead:

```php
// Creates an "instance mock" – intercepts when new instances are created
$mock = Mockery::mock('overload:PaymentGateway');
```

This is useful when:
- The class has both static methods **and** is instantiated elsewhere
- You need to mock the class itself, not just its static methods

The `overload:` mock acts as an expectation store for any new instances created during the test.

---

### 6. Real-World Example – Testing a Facade

Many Laravel facades are static wrappers. Here's how to test code that uses a facade:

```php
use App\Services\OrderService;
use Illuminate\Support\Facades\Cache;
use Mockery;

it('caches the order total', function () {
    // Cache facade must NOT be loaded yet
    $cacheMock = Mockery::mock('alias:Illuminate\Support\Facades\Cache');
    
    $cacheMock->shouldReceive('remember')
              ->once()
              ->with('order_total_123', 3600, Mockery::type('callable'))
              ->andReturn(99.99);
    
    $service = new OrderService();
    $total = $service->getTotal(123);
    
    expect($total)->toBe(99.99);
});
```

---

### 7. Why You Should Avoid This

| Problem | Explanation |
|---------|-------------|
| **Tight coupling** | Static methods are hard dependencies. Using alias mocks masks this design problem instead of fixing it. |
| **Test isolation** | Alias mocks are global – they affect everything in the test, which can cause unexpected interactions. |
| **Process isolation** | You often need to run tests in separate PHP processes to avoid class redeclaration errors. |
| **Refactoring friction** | Changing from static to instance methods means rewriting all your tests. |

**Better alternative:** Refactor to use dependency injection instead of static calls.

```php
// Instead of this (hard to test):
class UserService {
    public function getConfig() {
        return Config::get('app.timezone');  // Static call
    }
}

// Do this (easy to test):
class UserService {
    private Config $config;
    
    public function __construct(Config $config) {
        $this->config = $config;
    }
    
    public function getConfig() {
        return $this->config->get('app.timezone');  // Instance call – inject a mock!
    }
}
```

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Mock a static method | `Mockery::mock('alias:ClassName')` |
| Mock a class that gets instantiated | `Mockery::mock('overload:ClassName')` |
| Expect a static method call | `$mock->shouldReceive('staticMethod')->once()` |
| Return a value from a static method | `$mock->shouldReceive('staticMethod')->andReturn($value)` |
| Run tests with alias mocks | Run each test in a separate PHP process |

---

### Key Takeaways

1. **Normal mocks can't mock static methods** – static methods are called on the class, not an instance.
2. **Use `alias:` prefix** to create an alias mock that intercepts all static calls to a class.
3. **The class must NOT be loaded** when you create the alias mock – otherwise you'll get a fatal error.
4. **Alias mocks are global** – they affect every static call in your entire test.
5. **Not recommended** – alias mocks are a workaround for a design problem. Prefer dependency injection.
6. **Use `overload:`** if you need to mock a class that is also instantiated (e.g., `new ClassName()`).
7. **Process isolation** – if you have multiple tests with alias mocks for the same class, run them in separate PHP processes.