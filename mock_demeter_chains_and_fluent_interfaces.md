## Mockery Demeter Chains & Fluent Interfaces – A Practical Guide for Pest

**Demeter chains** (or fluent interfaces) refer to long method chains like:

```php
$object->foo()->bar()->zebra()->alpha()->selfDestruct();
```

Mocking these chains can be painful because each method returns a different object, and you'd normally need to create separate mocks for every link in the chain.

Mockery solves this with **Demeter chain mocking** – you "shortcut" through the entire chain and define a return value for the **final call** only.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Basic Syntax

Use a **single string** with `->` between method names, passed directly to `shouldReceive()`:

```php
$mock = Mockery::mock('CaptainsConsole');

$mock->shouldReceive('foo->bar->zebra->alpha->selfDestruct')
     ->andReturn('Ten!');
```

**What happens:** Mockery automatically sets up the entire chain of expected calls. The final method (`selfDestruct()`) returns `'Ten!'` – regardless of what intermediary objects might exist in the real implementation.

---

### 2. Important Rules

| Rule | Explanation |
|------|-------------|
| **Only the final method's return value matters** | Intermediary methods just pass the chain along |
| **Arguments are ignored for all but the final call** | You can't specify `with()` for intermediate methods |
| **The chain is a single string** | Use `'method1->method2->method3'` format |
| **Works with any expectation syntax** | `andReturn()`, `andThrow()`, `times()`, etc. |

---

### 3. Complete Pest Examples

#### Example 1 – Basic Demeter chain

```php
use App\Services\GameConsole;
use Mockery;

it('returns the self-destruct message', function () {
    // Create a mock
    $console = Mockery::mock('CaptainsConsole');
    
    // Mock the entire chain
    $console->shouldReceive('foo->bar->zebra->alpha->selfDestruct')
            ->once()
            ->andReturn('Ten!');
    
    // In your real code, this would be:
    // $result = $console->foo()->bar()->zebra()->alpha()->selfDestruct();
    // But with the mock, it just returns 'Ten!'
    $result = $console->foo()->bar()->zebra()->alpha()->selfDestruct();
    
    expect($result)->toBe('Ten!');
});
```

#### Example 2 – With call count verification

```php
it('calls the chain exactly twice', function () {
    $console = Mockery::mock('CaptainsConsole');
    
    $console->shouldReceive('foo->bar->selfDestruct')
            ->twice()
            ->andReturn('Boom!');
    
    $console->foo()->bar()->selfDestruct();
    $console->foo()->bar()->selfDestruct();
    
    // If called only once, Mockery::close() would fail
});
```

#### Example 3 – Throwing an exception

```php
it('throws an exception when chain fails', function () {
    $console = Mockery::mock('CaptainsConsole');
    
    $console->shouldReceive('foo->bar->selfDestruct')
            ->andThrow(new \RuntimeException('Chain reaction failed!'));
    
    expect(fn() => $console->foo()->bar()->selfDestruct())
        ->toThrow(\RuntimeException::class, 'Chain reaction failed!');
});
```

---

### 4. Arguments in Demeter Chains

**Arguments to all members of the chain (except the final call) are ignored**.

This means:

```php
// ✅ This works – final method has arguments
$mock->shouldReceive('user->getOrders->first')
     ->with(5)  // 'first' is the final method – arguments are respected
     ->andReturn($order);

// ❌ This does NOT work – intermediary method has arguments
$mock->shouldReceive('user->getOrders(5)->first')
     ->andReturn($order);  // Arguments to 'getOrders' are ignored anyway
```

**If you need to verify arguments on intermediary methods**, you must mock each step individually (see "Alternative Approach" below).

---

### 5. Real-World Example – Laravel Eloquent Queries

A common use case is mocking Laravel's fluent query builder:

```php
use App\Models\User;
use Mockery;

it('finds the first user matching a condition', function () {
    $userMock = Mockery::mock('User');
    
    // Mock the entire query chain
    $userMock->shouldReceive('where->first')
             ->andReturn(['id' => 1, 'name' => 'Yan']);
    
    // In your code: User::where('email', 'yan@test.com')->first()
    // But with the mock, it just returns the array
    $result = $userMock->where()->first();
    
    expect($result['name'])->toBe('Yan');
});
```

---

### 6. Alternative Approach – Mocking Each Step

If you need more control (e.g., verifying arguments on intermediary methods), mock each object in the chain:

```php
it('mocks each step individually', function () {
    $alphaMock = Mockery::mock();
    $alphaMock->shouldReceive('selfDestruct')
              ->once()
              ->andReturn('Ten!');
    
    $zebraMock = Mockery::mock();
    $zebraMock->shouldReceive('alpha')
              ->once()
              ->andReturn($alphaMock);
    
    $barMock = Mockery::mock();
    $barMock->shouldReceive('zebra')
            ->once()
            ->andReturn($zebraMock);
    
    $fooMock = Mockery::mock();
    $fooMock->shouldReceive('bar')
            ->once()
            ->andReturn($barMock);
    
    $console = Mockery::mock('CaptainsConsole');
    $console->shouldReceive('foo')
             ->once()
             ->andReturn($fooMock);
    
    $result = $console->foo()->bar()->zebra()->alpha()->selfDestruct();
    expect($result)->toBe('Ten!');
});
```

**When to use this:** When you need to verify arguments or behavior at each step.

---

### 7. Using `allows()` and `expects()` Syntax

The alternative syntax works with Demeter chains too:

```php
$mock = Mockery::mock('CaptainsConsole');

// Using expects() – verifies the call happened
$mock->expects()
     ->foo->bar->zebra->alpha->selfDestruct()  // Note: no quotes, no '->' between!
     ->andReturn('Ten!');

// Using allows() – just stubs, no verification
$mock->allows()
     ->foo->bar->zebra->alpha->selfDestruct()
     ->andReturn('Ten!');
```

> ⚠️ **Note the syntax difference:** With `allows()`/`expects()`, you chain the method calls directly (no string, no `->` between method names). With `shouldReceive()`, you use a single string.

---

### 8. Complete Pest Test – Full Example

```php
use App\Services\PaymentGateway;
use App\Services\Transaction;
use Mockery;

it('processes a payment through a fluent chain', function () {
    // Create a mock for the gateway
    $gateway = Mockery::mock('PaymentGateway');
    
    // Mock the entire chain: 
    // $gateway->transaction()->amount(100)->charge()->getStatus()
    $gateway->shouldReceive('transaction->amount->charge->getStatus')
            ->once()
            ->andReturn('success');
    
    // Your code might look like:
    // $status = $gateway->transaction()
    //                   ->amount(100)
    //                   ->charge()
    //                   ->getStatus();
    $status = $gateway->transaction()->amount()->charge()->getStatus();
    
    expect($status)->toBe('success');
});

it('mocks a chain with a return value on the final call', function () {
    $userService = Mockery::mock('UserService');
    
    // Chain: findUser->getOrders->first
    $userService->shouldReceive('findUser->getOrders->first')
                ->with(1)  // 'first' is the final method – arguments work
                ->andReturn(['id' => 101, 'total' => 250]);
    
    $order = $userService->findUser()->getOrders()->first(1);
    
    expect($order['total'])->toBe(250);
});

afterEach(function () {
    Mockery::close();
});
```

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Mock a Demeter chain (traditional) | `$mock->shouldReceive('method1->method2->final')->andReturn($value)` |
| Mock a Demeter chain (new syntax) | `$mock->expects()->method1->method2->final()->andReturn($value)` |
| Verify call count | `->once()`, `->twice()`, `->times(3)` |
| Throw an exception | `->andThrow(new Exception)` |
| Arguments on final method | `->with($arg1, $arg2)` |
| Arguments on intermediary methods | ❌ Not supported – mock each step individually |

---

### Key Takeaways

1. **Demeter chain mocking shortcuts the entire chain** – you only define the final return value.
2. **Use a single string** with `shouldReceive('method1->method2->final')`.
3. **Arguments are ignored** for all methods except the final one.
4. **`allows()`/`expects()` syntax works too** – just chain the method calls directly without `->` between them.
5. **For complex argument validation** on intermediary methods, mock each step individually.
6. **Use sparingly** – long chains can indicate tight coupling. Consider refactoring if you find yourself mocking many chains.