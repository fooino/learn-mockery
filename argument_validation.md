## Mockery Argument Validation – A Practical Guide for Pest

This guide covers how to validate arguments passed to your mocked methods. Argument validation is what makes your mocks **specific** – it ensures the method was called with the right data.

---

### 0. Quick Setup Reminder

```php
afterEach(function () {
    Mockery::close();  // Always verify expectations
});
```

---

### 1. The Basics: `with()`

The `with()` method defines what arguments you expect the mocked method to receive.

#### Exact value matching (default)

```php
$mock = Mockery::mock(UserService::class);
$mock->shouldReceive('find')
     ->with(1);  // Expects the integer 1
```

Mockery matches arguments in this order:
1. **Strict comparison (`===`)** – for objects and most primitives
2. **Loose comparison (`==`)** – fallback for primitives if strict fails

**Important with objects:** Only the **exact same object instance** will match:

```php
$user = new User(['id' => 1]);

$mock->shouldReceive('save')
     ->with($user);  // Only THIS specific $user object matches

// Different instance with same data won't match
$anotherUser = new User(['id' => 1]);  // ❌ Different object – won't match!
$mock->save($anotherUser);  // Throws NoMatchingExpectationException
```

> **💡 Pro tip:** For objects, Mockery uses strict `===` comparison, meaning it checks if it's the **same instance**, not just same data.

---

### 2. Matching Anything: `any()`

When you don't care what the argument is, just that something was passed:

```php
use Mockery;

$mock->shouldReceive('log')
     ->with(Mockery::any());  // Any single argument is fine
```

**Hamcrest equivalent:** `anything()`

```php
// Using Hamcrest (if installed)
$mock->shouldReceive('log')->with(anything());
```

---

### 3. Validating Types: `type()`

The `type()` matcher checks the **type** of an argument using PHP's `is_*` functions or `instanceof`.

#### Built-in PHP types

```php
$mock->shouldReceive('process')
     ->with(Mockery::type('int'));    // is_int()
     // or 'float', 'string', 'bool', 'array', 'object', 'resource', 'callable', etc.

$mock->process(42);   // ✅ matches
$mock->process('42'); // ❌ NoMatchingExpectationException
```

#### Class or interface types

```php
$mock->shouldReceive('save')
     ->with(Mockery::type(User::class));  // instanceof User

$mock->save(new User());  // ✅ matches
$mock->save(new Admin()); // ❌ if Admin doesn't extend User
```

**Hamcrest equivalents:** `resourceValue()`, `typeOf('resource')`, `anInstanceOf(User::class)`

---

### 4. Complex Validation: `on()` with a Closure

For **custom validation logic**, use `on()` with a closure. The closure receives the actual argument and must return `true` to match.

```php
$mock->shouldReceive('find')
     ->with(Mockery::on(function ($argument) {
         return $argument % 2 == 0;  // Only even numbers match
     }));

$mock->find(4);  // ✅ matches
$mock->find(3);  // ❌ throws NoMatchingExpectationException
```

**Real-world example – validating an email format:**

```php
$mock->shouldReceive('sendEmail')
     ->with(Mockery::on(function ($email) {
         return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
     }));

$mock->sendEmail('user@example.com');  // ✅ matches
$mock->sendEmail('not-an-email');      // ❌ fails
```

> **Note:** There is no Hamcrest equivalent for `on()`.

---

### 5. Validating Multiple Arguments: `withArgs()`

Use `withArgs()` when you need to validate **all arguments together** in a single closure.

```php
$mock->shouldReceive('calculate')
     ->withArgs(function ($a, $b, $sum = null) {
         $result = ($a % 2 != 0) && ($b % 2 == 0);  // a is odd, b is even
         if (!is_null($sum)) {
             return $result && ($a + $b == $sum);
         }
         return $result;
     });

$mock->calculate(1, 2);    // ✅ matches (optional sum not needed)
$mock->calculate(1, 2, 3); // ✅ matches (sum is correct)
$mock->calculate(1, 2, 4); // ❌ fails (sum doesn't match)
```

**Key difference from `on()`:**
- `on()` → validates **one** argument
- `withArgs()` → validates **all** arguments together

---

### 6. Regular Expression Matching: `pattern()`

Match an argument against a regex pattern:

```php
$mock->shouldReceive('log')
     ->with(Mockery::pattern('/^ERROR:.*/'));

$mock->log('ERROR: Disk full');  // ✅ matches
$mock->log('INFO: All good');    // ❌ fails
```

**Hamcrest equivalent:** `matchesPattern('/^ERROR:.*/')`

---

### 7. Duck Typing: `ducktype()`

Match any object that has **specific methods**, regardless of its class:

```php
$mock->shouldReceive('handle')
     ->with(Mockery::ducktype('fly', 'quack'));

// Any object with both fly() and quack() methods will match
$mock->handle(new Duck());     // ✅ if Duck has fly() and quack()
$mock->handle(new Airplane()); // ✅ if Airplane has fly() and quack()
$mock->handle(new Dog());      // ❌ no fly() method
```

> **Note:** No Hamcrest equivalent.

---

### 8. Capturing Arguments for Later Assertions: `capture()`

Use `capture()` to grab the actual argument and assert on it separately:

```php
$capturedArg = null;

$mock->shouldReceive('process')
     ->with(Mockery::capture($capturedArg));

$mock->process(['id' => 1, 'name' => 'Yan']);

// Now assert on the captured value
expect($capturedArg)->toBeArray();
expect($capturedArg['id'])->toBe(1);
expect($capturedArg['name'])->toBe('Yan');
```

> **⚠️ Important:** `capture()` **always evaluates to `true`**. It doesn't validate anything by itself – it just gives you the argument to validate with your own assertions.

---

### 9. Negation and Combination Matchers

#### `not()` – match anything EXCEPT a specific value

```php
$mock->shouldReceive('delete')
     ->with(Mockery::not(1));  // Any argument except 1

$mock->delete(2);  // ✅ matches
$mock->delete(1);  // ❌ fails
```

**Hamcrest equivalent:** `not(1)`

#### `anyOf()` – match if argument equals ANY of the given values

```php
$mock->shouldReceive('find')
     ->with(Mockery::anyOf(1, 2, 3));

$mock->find(2);  // ✅ matches
$mock->find(5);  // ❌ fails
```

**Hamcrest equivalent:** `anyOf(1, 2, 3)`

#### `notAnyOf()` – match if argument equals NONE of the given values

```php
$mock->shouldReceive('find')
     ->with(Mockery::notAnyOf(1, 2, 3));

$mock->find(5);  // ✅ matches
$mock->find(2);  // ❌ fails
```

> **Note:** No Hamcrest equivalent.

---

### 10. Array Matchers

#### `subset()` – array must contain ALL given key-value pairs

```php
$mock->shouldReceive('update')
     ->with(Mockery::subset(['id' => 1, 'status' => 'active']));

$mock->update(['id' => 1, 'status' => 'active', 'name' => 'Yan']);  // ✅ matches
$mock->update(['id' => 1, 'status' => 'inactive']);                 // ❌ fails
```

> **Note:** Both keys AND values must match.

#### `contains()` – array must contain given VALUES (keys ignored)

```php
$mock->shouldReceive('save')
     ->with(Mockery::contains('apple', 'banana'));

$mock->save(['banana', 'apple', 'cherry']);  // ✅ matches (order doesn't matter)
$mock->save(['apple', 'cherry']);            // ❌ fails (banana missing)
```

#### `hasKey()` – array must contain a specific KEY

```php
$mock->shouldReceive('process')
     ->with(Mockery::hasKey('user_id'));

$mock->process(['user_id' => 5, 'name' => 'Yan']);  // ✅ matches
$mock->process(['name' => 'Yan']);                  // ❌ fails
```

#### `hasValue()` – array must contain a specific VALUE

```php
$mock->shouldReceive('process')
     ->with(Mockery::hasValue('admin'));

$mock->process(['role' => 'admin', 'id' => 1]);  // ✅ matches
$mock->process(['role' => 'user', 'id' => 2]);   // ❌ fails
```

---

### 11. Complete Pest Example

Here's a full test combining multiple argument matchers:

```php
use App\Services\OrderService;
use App\Repositories\OrderRepository;
use App\Mail\NotificationMailer;
use Mockery;

it('validates all arguments before processing order', function () {
    // 1. Create mocks
    $orderRepo = Mockery::mock(OrderRepository::class);
    $mailer = Mockery::mock(NotificationMailer::class);
    
    // 2. Set expectations with argument validation
    $orderRepo->shouldReceive('find')
              ->with(Mockery::type('int'))  // Must be an integer
              ->andReturn(['id' => 1, 'total' => 100]);
    
    $orderRepo->shouldReceive('update')
              ->with(Mockery::subset([      // Array must contain these
                  'status' => 'paid',
                  'id' => 1,
              ]))
              ->andReturn(true);
    
    $mailer->shouldReceive('send')
            ->with(
                Mockery::pattern('/^Order #\d+ paid$/'),  // Regex match
                Mockery::any()                            // Second arg anything
            )
            ->once();
    
    // 3. Execute
    $service = new OrderService($orderRepo, $mailer);
    $service->processOrder(1);
    
    // If any argument doesn't match expectations, Mockery throws an exception
});

afterEach(function () {
    Mockery::close();
});
```

---

### 12. Hamcrest Integration (Optional)

Mockery supports Hamcrest matchers for even more expressive validation. Hamcrest provides a natural English DSL:

```php
// Mockery matcher
$mock->shouldReceive('foo')->with(Mockery::type('int'));

// Hamcrest equivalent
$mock->shouldReceive('foo')->with(anInteger());
```

To use Hamcrest, install it:
```bash
composer require hamcrest/hamcrest-php --dev
```

Then you can use matchers like:
- `identicalTo($value)` – strict equality
- `equalTo($value)` – loose equality (useful for objects)
- `anInteger()`, `aString()`, `aFloat()`, `aBoolean()`
- `hasEntry('key', 'value')` – array has specific key-value pair
- `hasKey('key')` – array has key

---

### Quick Reference Card

| What you want | Mockery code | Hamcrest equivalent |
|---------------|--------------|---------------------|
| Exact value | `with(1)` | `identicalTo(1)` |
| Any value | `with(Mockery::any())` | `anything()` |
| Type check | `with(Mockery::type('int'))` | `anInteger()` |
| Class type | `with(Mockery::type(User::class))` | `anInstanceOf(User::class)` |
| Custom validation | `with(Mockery::on(fn($arg) => ...))` | ❌ No equivalent |
| Validate all args | `withArgs(fn(...) => ...)` | ❌ No equivalent |
| Regex match | `with(Mockery::pattern('/^foo/'))` | `matchesPattern('/^foo/')` |
| Duck typing | `with(Mockery::ducktype('fly'))` | ❌ No equivalent |
| Capture argument | `with(Mockery::capture($var))` | ❌ No equivalent |
| NOT value | `with(Mockery::not(1))` | `not(1)` |
| ANY OF values | `with(Mockery::anyOf(1,2))` | `anyOf(1,2)` |
| NONE OF values | `with(Mockery::notAnyOf(1,2))` | ❌ No equivalent |
| Array subset | `with(Mockery::subset([...]))` | `hasEntry()` |
| Array contains values | `with(Mockery::contains(...))` | `hasItem()` |
| Array has key | `with(Mockery::hasKey('id'))` | `hasKey('id')` |
| Array has value | `with(Mockery::hasValue('admin'))` | `hasValue('admin')` |

---

### Key Takeaways

1. **Be specific** – the more precise your argument validation, the more confidence your test gives you.
2. **Use `on()` for custom logic** – it's the most flexible matcher.
3. **Use `capture()` when you need to assert** on the argument after the fact.
4. **`withArgs()` validates all arguments together** – perfect for complex relationships between arguments.
5. **Array matchers are powerful** – `subset()`, `contains()`, `hasKey()`, and `hasValue()` cover most array validation needs.
6. **Consider Hamcrest** for more expressive, readable tests if you need advanced matchers.