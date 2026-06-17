## Mockery Reserved Method Names – A Practical Guide for Pest

Mockery uses several methods internally on all mock objects—methods like `shouldReceive()`, `allows()`, and `expects()`. These are essential for setting up expectations, but they create a problem: **you cannot have a method with the same name on the class you're mocking**. If you do, PHP will throw a fatal error because of the method name collision.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. The Complete List of Reserved Method Names

Mockery reserves the following method names:

| Category | Reserved Methods |
|----------|------------------|
| **Expectation setup** | `shouldReceive()`, `shouldNotReceive()`, `allows()`, `expects()` |
| **Mock configuration** | `shouldAllowMockingMethod()`, `shouldIgnoreMissing()`, `asUndefined()`, `shouldAllowMockingProtectedMethods()`, `makePartial()`, `byDefault()` |
| **Verification (spies)** | `shouldHaveReceived()`, `shouldHaveBeenCalled()`, `shouldNotHaveReceived()`, `shouldNotHaveBeenCalled()` |

**Additional internal members** – All mocks also have protected properties prefixed with `_mockery` and methods prefixed with `mockery_`. These are less likely to cause collisions but should still be avoided.

---

### 2. The Problem – What Happens When You Collide

If your class has a method named `shouldReceive()` and you try to mock it, PHP will throw a fatal error:

```php
class PaymentGateway
{
    // This method name collides with Mockery's reserved method!
    public function shouldReceive($amount)
    {
        return $this->process($amount);
    }
}

// This will cause a PHP fatal error:
$mock = Mockery::mock(PaymentGateway::class);
$mock->shouldReceive('charge')->andReturn('success'); // 💥 Fatal error!
```

**The error message** will look something like:
```
Fatal error: Cannot redeclare Mockery_0_PaymentGateway::shouldReceive()
```

---

### 3. How to Avoid Collisions

#### Option 1 – Rename your method

The simplest solution: **rename the method** on your real class to avoid the collision.

```php
class PaymentGateway
{
    // Renamed to avoid collision with Mockery::shouldReceive()
    public function processPayment($amount)
    {
        return $this->process($amount);
    }
}
```

#### Option 2 – Use a different mocking syntax

If you can't rename the method (e.g., it's from a third-party library), you might be able to work around it using a different Mockery approach. However, this is **not recommended** and often doesn't work because the collision is at the PHP class level.

#### Option 3 – Use a test double that doesn't extend the class

In extreme cases, you could create a test double manually (e.g., a custom class that implements the same interface) instead of using Mockery. But this defeats the purpose of using a mocking framework.

---

### 4. Real-World Example – The Collision

Here's a complete Pest test that demonstrates the problem:

```php
use App\Services\ReportGenerator;
use Mockery;

// THIS WILL FAIL – don't run this test!
it('fails when mocking a class with a reserved method name', function () {
    // Assume ReportGenerator has a method called 'allows()'
    // This will cause a fatal error before the test even runs
    $mock = Mockery::mock(ReportGenerator::class);
    
    $mock->shouldReceive('generate')
         ->once()
         ->andReturn('report.pdf');
    
    $result = $mock->generate();
    expect($result)->toBe('report.pdf');
});
```

**The fix** – rename the method on the real class:

```php
// Before – causes collision
class ReportGenerator
{
    public function allows($criteria) { ... }
}

// After – no collision
class ReportGenerator
{
    public function allowsCriteria($criteria) { ... }
}
```

---

### 5. Methods That Are NOT Reserved

Not every method name is reserved. Here are common method names that are **safe** to use:

```php
class UserService
{
    // ✅ These are ALL safe – Mockery doesn't reserve them
    public function find($id) { ... }
    public function save($data) { ... }
    public function delete($id) { ... }
    public function update($id, $data) { ... }
    public function get($key) { ... }
    public function set($key, $value) { ... }
    public function __call($name, $args) { ... } // Magic methods are fine
}
```

---

### 6. Complete Pest Example – Avoiding the Problem

Here's how to structure your code to avoid collisions entirely:

```php
use App\Services\PaymentProcessor;
use App\Services\Logger;
use Mockery;

// This class has NO reserved method names – it's safe to mock
class PaymentProcessor
{
    public function __construct(private Logger $logger) {}
    
    public function charge($amount)
    {
        $this->logger->log('Charging ' . $amount);
        return ['status' => 'success'];
    }
}

it('processes a payment successfully', function () {
    // Create a mock – NO reserved method name collisions
    $logger = Mockery::mock(Logger::class);
    $logger->shouldReceive('log')
           ->once()
           ->with('Charging 100');
    
    $processor = new PaymentProcessor($logger);
    $result = $processor->charge(100);
    
    expect($result['status'])->toBe('success');
});

afterEach(function () {
    Mockery::close();
});
```

---

### Quick Reference Card

| If your class has a method named... | Will it collide? |
|-------------------------------------|------------------|
| `shouldReceive()` | ❌ **YES** – reserved |
| `shouldNotReceive()` | ❌ **YES** – reserved |
| `allows()` | ❌ **YES** – reserved |
| `expects()` | ❌ **YES** – reserved |
| `shouldIgnoreMissing()` | ❌ **YES** – reserved |
| `makePartial()` | ❌ **YES** – reserved |
| `byDefault()` | ❌ **YES** – reserved |
| `shouldHaveReceived()` | ❌ **YES** – reserved |
| `shouldNotHaveReceived()` | ❌ **YES** – reserved |
| `find()`, `save()`, `get()`, `set()` | ✅ **NO** – safe |
| `process()`, `validate()`, `execute()` | ✅ **NO** – safe |
| `__call()`, `__get()`, `__set()` | ✅ **NO** – safe |
| `mockery_*` methods | ⚠️ Avoid – internal use |
| `_mockery_*` properties | ⚠️ Avoid – internal use |

---

### Key Takeaways

1. **Mockery reserves specific method names** – `shouldReceive()`, `allows()`, `expects()`, and several others.

2. **If your class has a method with the same name**, PHP will throw a fatal error when you try to mock it – you **cannot** mock that class.

3. **The fix is simple** – rename the conflicting method on your real class.

4. **Internal members** (`_mockery_*` properties and `mockery_*` methods) are also reserved – avoid using these names.

5. **Most method names are safe** – common names like `find()`, `save()`, `get()`, `set()`, `process()`, etc., do not collide.

6. **Plan ahead** – when designing new classes, avoid using Mockery's reserved method names to keep your code testable.