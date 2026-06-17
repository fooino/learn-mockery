## Mockery Protected Methods – A Practical Guide for Pest

By default, Mockery **does not allow** you to mock protected methods. This is intentional – mocking protected methods is generally considered a **code smell** and is not recommended. However, there are rare cases where you have no other choice.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Why Mocking Protected Methods Is Discouraged

Protected methods are **implementation details** of a class. When you mock them, your test becomes tightly coupled to the internal structure of the class. This makes your tests:

- **Brittle** – they break when you refactor internals
- **Harder to maintain** – you need to update tests whenever protected methods change
- **Less reliable** – they test *how* something works, not *what* it does

**The better approach:** Test the public methods that *use* the protected methods. If the protected method is complex enough to need mocking, consider extracting it to a separate class.

---

### 2. Enabling Protected Method Mocking

If you absolutely must mock a protected method, use `shouldAllowMockingProtectedMethods()`:

```php
$mock = Mockery::mock(MyClass::class)
    ->shouldAllowMockingProtectedMethods();
```

This tells Mockery to **specifically allow** mocking of protected methods **for that one class only**.

---

### 3. Basic Example

Here's a complete example:

```php
use App\Services\PaymentService;
use Mockery;

it('mocks a protected method', function () {
    // Create a mock that allows protected method mocking
    $service = Mockery::mock(PaymentService::class)
        ->shouldAllowMockingProtectedMethods();

    // Now you can mock the protected method
    $service->shouldReceive('validatePayment')
            ->once()
            ->with(100)
            ->andReturn(true);

    // Call a public method that uses the protected one
    $result = $service->processPayment(100);

    expect($result)->toBe('success');
});

afterEach(function () {
    Mockery::close();
});
```

**Key point:** Without `shouldAllowMockingProtectedMethods()`, Mockery would throw an exception when you try to set an expectation on a protected method.

---

### 4. Real‑World Example – Order Processing

Imagine an `OrderService` with a protected `calculateDiscount()` method that's complex and depends on external data:

```php
class OrderService
{
    public function processOrder($orderId)
    {
        $order = $this->findOrder($orderId);
        $discount = $this->calculateDiscount($order);
        return $this->applyDiscount($order, $discount);
    }

    protected function calculateDiscount($order)
    {
        // Complex logic – hits database, calls APIs, etc.
        // You want to mock this in tests
    }
}
```

**Test with protected method mocking:**

```php
use App\Services\OrderService;
use Mockery;

it('applies correct discount when processing order', function () {
    // Create partial mock with protected method support
    $service = Mockery::mock(OrderService::class)
        ->shouldAllowMockingProtectedMethods()
        ->makePartial();  // Keep other methods real

    // Mock the protected calculateDiscount method
    $service->shouldReceive('calculateDiscount')
            ->once()
            ->with(Mockery::type('array'))
            ->andReturn(20);  // 20% discount

    // Mock the database call
    $service->shouldReceive('findOrder')
            ->once()
            ->with(1)
            ->andReturn(['id' => 1, 'total' => 100]);

    // processOrder() will call the REAL applyDiscount() method
    // using the mocked discount value of 20
    $result = $service->processOrder(1);

    expect($result['discount_applied'])->toBe(20);
});
```

---

### 5. Combining with Partial Mocks

Protected method mocking works well with **runtime partial mocks** – you can mock only the protected methods while keeping public methods real:

```php
$service = Mockery::mock(OrderService::class)
    ->shouldAllowMockingProtectedMethods()
    ->makePartial();

// Only the protected method is mocked
$service->shouldReceive('calculateDiscount')
        ->andReturn(15);

// All public methods execute real code
$service->processOrder(1);  // Real processOrder() runs
```

---

### 6. Using `passthru()` with Protected Methods

You can also use `passthru()` to **verify** a protected method was called while still executing its real code:

```php
$service = Mockery::mock(OrderService::class)
    ->shouldAllowMockingProtectedMethods()
    ->makePartial();

// Verify calculateDiscount() was called, but run the REAL code
$service->shouldReceive('calculateDiscount')
        ->once()
        ->passthru();

$service->processOrder(1);
```

---

### 7. Important Limitations

| | Works? |
|---|--------|
| Mock protected methods on a **final class** | ❌ No – final classes can't be mocked |
| Mock protected **static** methods | ❌ No – static methods can't be mocked |
| Mock protected methods without `shouldAllowMockingProtectedMethods()` | ❌ No – Mockery throws an exception |
| Use argument matchers (`with()`, `any()`, etc.) on protected methods | ✅ Yes – works the same as public methods |

---

### 8. Better Alternatives to Mocking Protected Methods

Before reaching for `shouldAllowMockingProtectedMethods()`, consider these alternatives:

#### Alternative 1 – Test through public methods

Instead of mocking `calculateDiscount()` directly, test it indirectly through `processOrder()`:

```php
it('applies discount through public method', function () {
    // Use a real instance, not a mock
    $service = new OrderService();
    
    // Set up the state so calculateDiscount() returns what you want
    // This might mean seeding the database or using test fixtures
    
    $result = $service->processOrder(1);
    expect($result['discount_applied'])->toBe(20);
});
```

#### Alternative 2 – Extract to a separate class

```php
// Instead of:
class OrderService {
    protected function calculateDiscount($order) { ... }
}

// Do this:
class OrderService {
    private DiscountCalculator $calculator;
    
    public function __construct(DiscountCalculator $calculator) {
        $this->calculator = $calculator;
    }
    
    public function processOrder($orderId) {
        $discount = $this->calculator->calculate($order);
        // ...
    }
}

// Now you can mock DiscountCalculator normally (it's a public dependency)
```

#### Alternative 3 – Use a test double for the whole class

If the protected logic is complex, maybe the class is doing too much. Consider splitting responsibilities.

---

### 9. Complete Pest Example – When You Really Need It

```php
use App\Services\ReportGenerator;
use Mockery;

it('generates report with mocked protected data fetcher', function () {
    // Sometimes you have a legacy class you can't refactor
    $generator = Mockery::mock(ReportGenerator::class)
        ->shouldAllowMockingProtectedMethods()
        ->makePartial();

    // Mock the protected method that hits an external API
    $generator->shouldReceive('fetchExternalData')
              ->once()
              ->with('sales_report')
              ->andReturn([
                  ['month' => 'Jan', 'sales' => 1000],
                  ['month' => 'Feb', 'sales' => 1500],
              ]);

    // Mock another protected method
    $generator->shouldReceive('formatReport')
              ->once()
              ->with(Mockery::type('array'))
              ->andReturn('<html>Report</html>');

    // The public method generate() runs with mocked dependencies
    $result = $generator->generate('sales_report');

    expect($result)->toBe('<html>Report</html>');
});

afterEach(function () {
    Mockery::close();
});
```

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Enable protected method mocking | `->shouldAllowMockingProtectedMethods()` |
| Mock a protected method | `$mock->shouldReceive('protectedMethod')->andReturn($value)` |
| Mock protected method on a partial mock | `Mockery::mock(Class::class)->shouldAllowMockingProtectedMethods()->makePartial()` |
| Verify protected method was called | `$mock->shouldReceive('protectedMethod')->once()` |
| Verify and execute real protected method | `$mock->shouldReceive('protectedMethod')->passthru()` |

---

### Key Takeaways

1. **Avoid mocking protected methods** when possible – it's a sign of tight coupling.
2. **If you must**, use `shouldAllowMockingProtectedMethods()` to enable it.
3. **Combine with `makePartial()`** to keep other methods real while mocking specific protected ones.
4. **Argument matchers work the same** – use `with()`, `any()`, `type()`, etc.
5. **Consider refactoring** – extract protected logic to a separate class that can be mocked normally.
6. **This is a last resort** – use it sparingly and document why you needed it.