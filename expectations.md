## Mockery Expectations – A Practical Guide for Pest

Now let's dive into **expectations** – the core of how you define what your mock objects should do and how they should be called.

---

### 0. Critical Setup Reminder

Before anything else, **always call `Mockery::close()`** after each test. This verifies all your expectations and cleans up.

```php
afterEach(function () {
    Mockery::close();  // Non-negotiable!
});
```

Without this, Mockery won't verify that your expected methods were actually called.

---

### 1. Declaring Method Call Expectations

Use `shouldReceive()` to tell Mockery which methods your mock should expect calls for.

#### Basic – expect a single method

```php
$mock = Mockery::mock(UserService::class);
$mock->shouldReceive('save');
```

#### Expect multiple methods

```php
$mock->shouldReceive('save', 'delete', 'update');
// All three methods are expected to be called
```

#### Shorthand with return values in one go

```php
$mock = Mockery::mock(UserService::class, [
    'save'   => true,
    'delete' => true,
    'update' => false,
]);
// Each method will return the specified value
```

#### Expect a method to NOT be called

```php
$mock->shouldNotReceive('delete');
// Equivalent to: $mock->shouldReceive('delete')->never();
```

---

### 2. Declaring Method Argument Expectations

Use `with()` to constrain expectations to specific arguments.

#### Exact arguments

```php
$mock->shouldReceive('find')
     ->with('user@example.com', 1);
// Only calls with these exact arguments will match
```

If you call `find('wrong@email.com', 1)`, Mockery throws a `NoMatchingExpectationException`.

#### Flexible argument matching with built-in matchers

```php
use Mockery;

$mock->shouldReceive('send')
     ->with(Mockery::any(), Mockery::type('int'));
// First arg: anything, second arg: must be an integer
```

#### Using a closure for complex argument validation

```php
$mock->shouldReceive('foo')
     ->withArgs(function ($arg) {
         return $arg % 2 == 0;  // Only even numbers match
     });

$mock->foo(4);  // ✅ matches
$mock->foo(3);  // ❌ throws NoMatchingExpectationException
```

The closure receives all arguments and must return `true` for the expectation to match.

#### Match any arguments (default behavior)

```php
$mock->shouldReceive('log')
     ->withAnyArgs();  // This is the default – you usually don't need this
```

#### Match zero arguments

```php
$mock->shouldReceive('clear')
     ->withNoArgs();  // Only matches calls with NO arguments
```

#### Match some arguments (order doesn't matter)

```php
$mock->shouldReceive('foo')
     ->withSomeOfArgs(1, 2);

$mock->foo(1, 2, 3);  // ✅ matches
$mock->foo(3, 2, 1);  // ✅ matches (order doesn't matter)
$mock->foo(3);        // ❌ throws exception
```

---

### 3. Declaring Return Value Expectations

#### Single return value

```php
$mock->shouldReceive('find')
     ->andReturn(['id' => 1, 'name' => 'Yan']);
```

#### Multiple return values (sequence)

```php
$mock->shouldReceive('getNext')
     ->andReturn('first', 'second', 'third');

$mock->getNext();  // returns 'first'
$mock->getNext();  // returns 'second'
$mock->getNext();  // returns 'third'
$mock->getNext();  // returns 'third' (keeps returning last value)
```

Alternative syntax using an array:

```php
$mock->shouldReceive('getNext')
     ->andReturnValues(['first', 'second', 'third']);
```

#### Return null explicitly

```php
$mock->shouldReceive('clear')
     ->andReturnNull();
```

#### Dynamic return values based on arguments

```php
$mock->shouldReceive('calculate')
     ->andReturnUsing(function ($a, $b) {
         return $a + $b;
     });

$mock->calculate(2, 3);  // returns 5
```

#### Return one of the arguments back

```php
$mock->shouldReceive('echoBack')
     ->andReturnArg(1);  // Returns the SECOND argument (index #1)

$mock->echoBack('ignore', 'return this');  // returns 'return this'
```

#### Return the mock itself (for fluent interfaces)

```php
$mock->shouldReceive('setName')
     ->andReturnSelf();

$result = $mock->setName('Yan');  // $result is the mock object itself
```

---

### 4. Throwing Exceptions

```php
$mock->shouldReceive('process')
     ->andThrow(new \Exception('Payment failed'));
```

You can also pass exception class, message, and code:

```php
$mock->shouldReceive('process')
     ->andThrow('RuntimeException', 'Something went wrong', 500);
```

---

### 5. Setting Public Properties

When a method is called, you can also set a public property on the mock:

```php
$mock->shouldReceive('load')
     ->andSet('status', 'loaded');  // Sets $mock->status = 'loaded'

// Or using set() alias
$mock->shouldReceive('load')
     ->set('status', 'loaded');
```

---

### 6. Calling the Real Method (passthru)

If you want to call the **actual** method of the real class (not a mocked return), use `passthru()`:

```php
$mock->shouldReceive('realMethod')
     ->passthru();  // Calls the real method, but still validates call count
```

This is useful when you want to verify a method was called but still execute its real logic.

---

### 7. Declaring Call Count Expectations

This is what makes a mock different from a stub – **verifying how many times** a method was called.

#### Zero or more times (default)

```php
$mock->shouldReceive('log')
     ->zeroOrMoreTimes();  // This is the default – you usually don't need it
```

#### Exact number of times

```php
$mock->shouldReceive('save')
     ->times(3);  // Must be called exactly 3 times
```

#### Common shorthands

```php
$mock->shouldReceive('save')->once();   // Exactly 1 time
$mock->shouldReceive('save')->twice();  // Exactly 2 times
$mock->shouldReceive('save')->never();  // 0 times
```

#### At least N times

```php
$mock->shouldReceive('log')
     ->atLeast()
     ->times(3);  // Must be called 3 or more times
```

#### At most N times

```php
$mock->shouldReceive('log')
     ->atMost()
     ->times(3);  // Must be called 3 or fewer times (0 is fine)
```

#### Between min and max

```php
$mock->shouldReceive('log')
     ->between(2, 5);  // Must be called 2 to 5 times
```

If a call count expectation is not met, Mockery throws a `\Mockery\Expectation\InvalidCountException`.

---

### 8. Multiple Calls with Different Expectations

When the same method should behave differently on different calls:

```php
$mock = Mockery::mock(UserService::class);

// 1st call: with 'arg1', return $value1
$mock->shouldReceive('process')
     ->once()
     ->with('arg1')
     ->andReturn($value1);

// 2nd call: with 'arg2', return $value2
$mock->shouldReceive('process')
     ->once()
     ->with('arg2')
     ->andReturn($value2);

// Final call to a different method
$mock->shouldReceive('finish')
     ->once()
     ->with('other')
     ->andReturn($value_other);
```

---

### 9. Ordering Expectations

#### Ordered calls within the same mock

```php
$mock->shouldReceive('first')->ordered();
$mock->shouldReceive('second')->ordered();
// first() MUST be called before second()
```

#### Ordered calls across multiple mocks

```php
$mock1->shouldReceive('a')->globally()->ordered();
$mock2->shouldReceive('b')->globally()->ordered();
// a() on mock1 MUST be called before b() on mock2
```

#### Order groups

```php
$mock->shouldReceive('method1')->ordered('group1');
$mock->shouldReceive('method2')->ordered('group1');
$mock->shouldReceive('method3')->ordered();
// method1 and method2 can be in any order within group1
// but group1 must happen before method3
```

---

### 10. Default Expectations (byDefault)

Set a default expectation that can be overridden in specific tests:

```php
// In your setup
$mock->shouldReceive('find')
     ->withAnyArgs()
     ->andReturn(null)
     ->byDefault();  // Default: returns null for any find() call

// In a specific test, override it
$mock->shouldReceive('find')
     ->with('specific@email.com')
     ->andReturn($user);  // Replaces the default for matching calls
```

---

### 11. Complete Practical Example

Here's a full Pest test combining multiple expectation concepts:

```php
use App\Services\PaymentService;
use App\Repositories\OrderRepository;
use App\Mail\InvoiceMailer;
use Mockery;

it('processes payment with proper call counts and arguments', function () {
    // 1. Create mocks
    $orderRepo = Mockery::mock(OrderRepository::class);
    $mailer = Mockery::mock(InvoiceMailer::class);
    
    // 2. Set expectations
    $orderRepo->shouldReceive('find')
              ->once()
              ->with(1)
              ->andReturn(['id' => 1, 'total' => 100]);
    
    $orderRepo->shouldReceive('updateStatus')
              ->once()
              ->with(1, 'paid')
              ->andReturn(true);
    
    $mailer->shouldReceive('sendInvoice')
           ->once()
           ->with(1, Mockery::any())  // Any second argument
           ->andReturn(true);
    
    // 3. Execute
    $service = new PaymentService($orderRepo, $mailer);
    $result = $service->processOrder(1);
    
    // 4. Assert
    expect($result)->toBeTrue();
});

afterEach(function () {
    Mockery::close();
});
```

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Expect a method call | `->shouldReceive('method')` |
| Expect with specific args | `->with($arg1, $arg2)` |
| Match any arg | `->with(Mockery::any())` |
| Match with closure | `->withArgs(fn($arg) => ...)` |
| Return a value | `->andReturn($value)` |
| Return multiple values | `->andReturn('first', 'second')` |
| Dynamic return | `->andReturnUsing(fn(...) => ...)` |
| Throw exception | `->andThrow(new Exception)` |
| Exactly once | `->once()` |
| Exactly N times | `->times(3)` |
| Never | `->never()` |
| At least N times | `->atLeast()->times(3)` |
| At most N times | `->atMost()->times(3)` |
| Between min/max | `->between(2, 5)` |
| Enforce order | `->ordered()` |
| Default expectation | `->byDefault()` |

---

### Key Takeaways

1. **Stub vs Mock**: Stubs return values; mocks return values **AND** verify calls happened.
2. **Always call `Mockery::close()`** after each test – otherwise your call count verifications won't run.
3. **Be specific** with your expectations – the more precise you are, the more confidence your tests give you.
4. **`with()` is powerful** – use closures or matchers for complex argument validation.
5. **Call count expectations** are what make mocks valuable – use `once()`, `times()`, `never()` to verify interactions.