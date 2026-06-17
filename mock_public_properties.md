## Mockery Public Properties – A Practical Guide for Pest

Mockery provides two main ways to handle public properties on your mock objects:

1. **Direct assignment** – simply set the property value on the mock object
2. **Expectation-based assignment** – use `set()` or `andSet()` to change a property when a specific method is called

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Direct Assignment – The Simplest Approach

You can set a public property directly on any mock object, just like you would on a real object:

```php
$mock = Mockery::mock(User::class);
$mock->name = 'Yan';
$mock->email = 'yan@example.com';

expect($mock->name)->toBe('Yan');
```

This works because Mockery creates a mock object that behaves like a real instance – you can read and write its public properties directly.

#### Real-world example

```php
use App\Models\Order;
use Mockery;

it('calculates total with tax using a mocked order', function () {
    // Create a mock Order
    $order = Mockery::mock(Order::class);
    
    // Set public properties directly
    $order->subtotal = 100;
    $order->tax_rate = 0.2;
    $order->shipping = 10;
    
    // Pass the mock to a service that reads these properties
    $calculator = new OrderCalculator();
    $total = $calculator->calculateTotal($order);
    
    expect($total)->toBe(130); // 100 + 20 + 10
});
```

---

### 2. Expectation-Based Assignment – `set()` and `andSet()`

Sometimes you want a property to be set **only when a specific method is called** on the mock. This is where `set()` and `andSet()` come in.

Both methods do the same thing – they set a public property when the expected method is called. The only difference is naming style:

| Method | Purpose |
|--------|---------|
| `set($property, $value)` | Sets a property when the method is called |
| `andSet($property, $value)` | Same as `set()` – alias for readability |

#### Basic syntax

```php
$mock = Mockery::mock(MyClass::class);

$mock->shouldReceive('someMethod')
     ->set('propertyName', 'new value');
     // or ->andSet('propertyName', 'new value');
```

#### Real-world example – Payment processor

```php
use App\Services\PaymentProcessor;
use App\Models\Transaction;
use Mockery;

it('marks transaction as completed after processing', function () {
    $transaction = Mockery::mock(Transaction::class);
    
    // When process() is called, set the 'status' property to 'completed'
    $transaction->shouldReceive('process')
                ->once()
                ->andSet('status', 'completed');
    
    $processor = new PaymentProcessor();
    $processor->execute($transaction);
    
    expect($transaction->status)->toBe('completed');
});
```

---

### 3. Combining with Method Return Values

You can chain `set()`/`andSet()` with `andReturn()` to both set a property **and** return a value:

```php
$mock = Mockery::mock(UserService::class);

$mock->shouldReceive('login')
     ->once()
     ->with('yan@example.com', 'password123')
     ->andSet('isLoggedIn', true)
     ->andReturn(['status' => 'success']);

$result = $mock->login('yan@example.com', 'password123');

expect($mock->isLoggedIn)->toBeTrue();
expect($result['status'])->toBe('success');
```

---

### 4. Complete Pest Example

Here's a full test showing both approaches:

```php
use App\Services\CartService;
use App\Models\Cart;
use Mockery;

it('calculates cart total with mocked items', function () {
    // Approach 1: Direct assignment
    $cart = Mockery::mock(Cart::class);
    $cart->items = [
        ['name' => 'Laptop', 'price' => 1000],
        ['name' => 'Mouse', 'price' => 50],
    ];
    $cart->discount = 100;
    
    // Approach 2: Expectation-based assignment
    $cart->shouldReceive('applyCoupon')
         ->once()
         ->with('SAVE20')
         ->andSet('discount', 200); // Override discount when coupon is applied
    
    $service = new CartService();
    
    // Initial total
    $total = $service->calculateTotal($cart);
    expect($total)->toBe(950); // 1000 + 50 - 100
    
    // Apply coupon – this triggers the property change
    $cart->applyCoupon('SAVE20');
    
    // Now discount is 200
    $newTotal = $service->calculateTotal($cart);
    expect($newTotal)->toBe(850); // 1000 + 50 - 200
});

afterEach(function () {
    Mockery::close();
});
```

---

### 5. Important Notes

| | Detail |
|---|--------|
| **Magic properties (`__get()`/`__set()`)** | Mockery does NOT support mocking magic methods directly. Mock virtual properties as if they were actually declared on the class. |
| **Public properties only** | These techniques only work for **public** properties. Protected/private properties cannot be set this way. |
| **`set()` vs `andSet()`** | They are functionally identical – use whichever reads better in your test. |

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Set property directly | `$mock->property = $value;` |
| Set property when method is called | `$mock->shouldReceive('method')->set('prop', $value);` |
| Set property when method is called (alias) | `$mock->shouldReceive('method')->andSet('prop', $value);` |
| Set property AND return a value | `$mock->shouldReceive('method')->andSet('prop', $value)->andReturn($result);` |

---

### Key Takeaways

1. **Direct assignment** is the simplest way – just set the property like you would on a real object.
2. **Use `set()`/`andSet()`** when the property should change only in response to a specific method call.
3. **Chain with `andReturn()`** if you also need to return a value from the method.
4. **Magic properties aren't supported** – treat virtual properties as if they were real declared properties.