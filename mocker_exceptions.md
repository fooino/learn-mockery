## Mockery Exceptions – A Practical Guide for Pest

Mockery throws three main types of exceptions when it cannot verify a mock object:

1. **`InvalidCountException`** – method called too many or too few times
2. **`InvalidOrderException`** – method called out of the expected order
3. **`NoMatchingExpectationException`** – method call doesn't match any known expectation

You can catch any of these in a `try…catch` block to query them for specific information. Each exception provides getters for useful data like the mock name, method name, actual arguments, and more.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. `InvalidCountException` – Wrong Number of Calls

This exception is thrown when a method is called too many or too few times.

#### Available Methods

| Method | Returns |
|--------|---------|
| `getMock()` | The actual mock object |
| `getMockName()` | The name of the mock object |
| `getMethodName()` | The name of the method that failed |
| `getExpectedCount()` | The expected number of calls |
| `getExpectedCountComparative()` | A string like `<=` used to compare |
| `getActualCount()` | The actual number of calls made |

#### Example – Catching the exception

```php
use App\Services\NotificationService;
use Mockery;
use Mockery\Exception\InvalidCountException;

it('fails when a method is called too many times', function () {
    $mock = Mockery::mock(NotificationService::class);
    $mock->shouldReceive('send')
         ->once()  // Expect exactly 1 call
         ->andReturn(true);

    // This will cause an InvalidCountException
    // because send() is called twice instead of once
    try {
        $mock->send('user@example.com');
        $mock->send('user@example.com');
        Mockery::close(); // Triggers the verification
    } catch (InvalidCountException $e) {
        expect($e->getMockName())->toBe(NotificationService::class);
        expect($e->getMethodName())->toBe('send');
        expect($e->getExpectedCount())->toBe(1);
        expect($e->getActualCount())->toBe(2);
        expect($e->getExpectedCountComparative())->toBe('=='); // Exactly 1
    }
});
```

#### Example – Testing that the exception is thrown

```php
it('throws InvalidCountException when called too many times', function () {
    $mock = Mockery::mock(NotificationService::class);
    $mock->shouldReceive('send')->once();

    $mock->send('user@example.com');
    $mock->send('user@example.com'); // Second call

    // Mockery::close() triggers the exception
    expect(fn() => Mockery::close())
        ->toThrow(InvalidCountException::class);
});
```

---

### 2. `InvalidOrderException` – Wrong Call Order

This exception is thrown when a method is called outside the expected order, as defined using `ordered()` or `globally()`.

#### Available Methods

| Method | Returns |
|--------|---------|
| `getMock()` | The actual mock object |
| `getMockName()` | The name of the mock object |
| `getMethodName()` | The name of the method that failed |
| `getExpectedOrder()` | The expected index (order) for this call |
| `getActualOrder()` | The actual index at which the call occurred |

#### Example – Ordering expectations

```php
use App\Services\OrderProcessor;
use Mockery;
use Mockery\Exception\InvalidOrderException;

it('throws InvalidOrderException when methods are called out of order', function () {
    $mock = Mockery::mock(OrderProcessor::class);

    // Define ordered expectations
    $mock->shouldReceive('validate')
         ->ordered();  // Must be called first

    $mock->shouldReceive('process')
         ->ordered();  // Must be called second

    $mock->shouldReceive('complete')
         ->ordered();  // Must be called third

    // Call methods OUT OF ORDER – this will trigger InvalidOrderException
    try {
        $mock->process();   // Called before validate() – wrong order!
        $mock->validate();
        $mock->complete();
        Mockery::close();
    } catch (InvalidOrderException $e) {
        expect($e->getMethodName())->toBe('process');
        expect($e->getExpectedOrder())->toBe(1); // Expected as #2 in sequence
        expect($e->getActualOrder())->toBe(0);   // Actually called as #1
    }
});
```

#### Example – Testing the exception is thrown

```php
it('throws InvalidOrderException when order is violated', function () {
    $mock = Mockery::mock(OrderProcessor::class);

    $mock->shouldReceive('validate')->ordered();
    $mock->shouldReceive('process')->ordered();

    // Call process() before validate() – violates order
    $mock->process();
    $mock->validate();

    expect(fn() => Mockery::close())
        ->toThrow(InvalidOrderException::class);
});
```

---

### 3. `NoMatchingExpectationException` – Unexpected Method Call

This exception is thrown when a method call does not match any known expectation. Expectations are uniquely identified by the **method name** and the **list of expected arguments**.

#### Available Methods

| Method | Returns |
|--------|---------|
| `getMock()` | The actual mock object |
| `getMockName()` | The name of the mock object |
| `getMethodName()` | The name of the method that failed |
| `getActualArguments()` | The actual arguments used |

#### Example – Catching the exception

```php
use App\Services\UserService;
use Mockery;
use Mockery\Exception\NoMatchingExpectationException;

it('throws NoMatchingExpectationException when arguments don\'t match', function () {
    $mock = Mockery::mock(UserService::class);
    $mock->shouldReceive('find')
         ->with(1)  // Expects argument 1
         ->andReturn(['id' => 1, 'name' => 'Yan']);

    try {
        $mock->find(2); // Called with 2 – no matching expectation
        Mockery::close();
    } catch (NoMatchingExpectationException $e) {
        expect($e->getMockName())->toBe(UserService::class);
        expect($e->getMethodName())->toBe('find');
        expect($e->getActualArguments())->toBe([2]); // The actual argument passed
    }
});
```

#### Example – Testing the exception is thrown

```php
it('throws NoMatchingExpectationException for unexpected arguments', function () {
    $mock = Mockery::mock(UserService::class);
    $mock->shouldReceive('find')->with(1);

    $mock->find(2); // No expectation for argument 2

    expect(fn() => Mockery::close())
        ->toThrow(NoMatchingExpectationException::class);
});
```

#### Example – Disabling the exception with `shouldIgnoreMissing()`

If you want unexpected method calls to return `null` instead of throwing an exception, use `shouldIgnoreMissing()`:

```php
it('returns null for unexpected calls when ignoring missing', function () {
    $mock = Mockery::mock(UserService::class)
        ->shouldIgnoreMissing(); // Don't throw exceptions for unexpected calls

    $mock->shouldReceive('find')
         ->with(1)
         ->andReturn(['id' => 1]);

    $result = $mock->find(2); // No expectation, but returns null instead of throwing

    expect($result)->toBeNull();
});
```

---

### 4. Complete Pest Test – Catching All Exceptions

Here's a test that demonstrates catching any Mockery exception:

```php
use App\Services\PaymentService;
use Mockery;
use Mockery\Exception;

it('catches any Mockery exception', function () {
    $mock = Mockery::mock(PaymentService::class);
    $mock->shouldReceive('charge')
         ->once()
         ->with(100)
         ->andReturn('success');

    // This will trigger an exception – charge() called with wrong argument
    try {
        $mock->charge(50); // Expected 100, got 50
        Mockery::close();
    } catch (Exception $e) {
        // $e could be NoMatchingExpectationException
        expect($e)->toBeInstanceOf(\Exception::class);
    }
});

it('handles multiple exception types', function () {
    $mock = Mockery::mock(PaymentService::class);
    $mock->shouldReceive('charge')->once();

    try {
        $mock->charge();
        $mock->charge(); // Second call – will be InvalidCountException
        Mockery::close();
    } catch (\Mockery\Exception\InvalidCountException $e) {
        // Handle count violation specifically
        expect($e->getExpectedCount())->toBe(1);
        expect($e->getActualCount())->toBe(2);
    } catch (\Exception $e) {
        // Fallback for any other exception
        throw $e;
    }
});

afterEach(function () {
    Mockery::close();
});
```

---

### 5. When Exceptions Are Thrown

Mockery exceptions are **not** thrown immediately when the violation occurs. They are thrown when `Mockery::close()` is called (usually in your `afterEach` block). This means:

- If you're using Pest, the exception will appear as a test failure
- The failure message will contain detailed information about what went wrong
- You can catch them in a `try…catch` block if you need to inspect them programmatically

---

### Quick Reference Card

| Exception | When thrown | Key methods |
|-----------|-------------|-------------|
| `InvalidCountException` | Method called too many/few times | `getExpectedCount()`, `getActualCount()`, `getMethodName()` |
| `InvalidOrderException` | Methods called out of order | `getExpectedOrder()`, `getActualOrder()`, `getMethodName()` |
| `NoMatchingExpectationException` | Call doesn't match any expectation | `getMethodName()`, `getActualArguments()` |

---

### Key Takeaways

1. **Mockery throws three exception types** – `InvalidCountException`, `InvalidOrderException`, and `NoMatchingExpectationException`.

2. **Exceptions are triggered by `Mockery::close()`** – not immediately when the violation occurs. This is why your `afterEach` block is critical.

3. **Each exception provides useful getters** – you can inspect the mock name, method name, expected vs actual counts, arguments, and more.

4. **Catch exceptions in a `try…catch` block** if you need to query them for specific information or log them.

5. **Use `shouldIgnoreMissing()`** to disable `NoMatchingExpectationException` and have unexpected calls return `null` instead.

6. **The exception message contains all the details** – but the getters provide structured data for programmatic handling.