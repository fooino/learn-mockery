## Mockery Spies – A Practical Guide for Pest

Spies are the third type of test double in Mockery, alongside stubs and mocks. They work differently: instead of setting expectations *before* you run your code, spies **record all interactions** and let you make assertions *after* the fact.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. Spies vs Mocks – The Key Difference

This is the most important concept to understand:

| | Mocks | Spies |
|---|-------|-------|
| **When you set expectations** | **Before** acting on your SUT (Arrange-Expect-Act-Assert) | **After** acting on your SUT (Arrange-Act-Assert) |
| **What happens on unexpected calls** | Throws exception immediately (fails fast) | Ignores them – you only assert what you care about |
| **Test style** | Less familiar (Arrange-Expect-Act-Assert) | More familiar (Arrange-Act-Assert / Given-When-Then) |
| **Precision** | More precise – you define everything upfront | Less restrictive – you only verify what matters |
| **Can you define return values?** | Yes – with `andReturn()` | No – spies only observe, they don't stub |

---

### 2. Creating a Spy

Use `Mockery::spy()` instead of `Mockery::mock()`:

```php
$spy = Mockery::spy(NotificationService::class);
```

The spy will accept **any method call** with **any arguments** and just record it for later inspection.

---

### 3. The Test Flow – From Mocks to Spies

Here's the same test written with a mock (traditional) and a spy:

#### With a Mock (Arrange-Expect-Act-Assert)

```php
it('sends notification with a mock', function () {
    // Arrange
    $mock = Mockery::mock(NotificationService::class);
    $sut = new UserService($mock);

    // Expect (set expectations BEFORE acting)
    $mock->shouldReceive('send')
         ->once()
         ->with('user@example.com', 'Welcome');

    // Act
    $sut->register('user@example.com');

    // Assert (Mockery::close() verifies expectations)
});
```

#### With a Spy (Arrange-Act-Assert) – Much Cleaner!

```php
it('sends notification with a spy', function () {
    // Arrange
    $spy = Mockery::spy(NotificationService::class);
    $sut = new UserService($spy);

    // Act
    $sut->register('user@example.com');

    // Assert (verify AFTER the fact)
    $spy->shouldHaveReceived()
        ->send('user@example.com', 'Welcome');
});
```

The spy version is more readable because you follow the natural **Arrange → Act → Assert** flow.

---

### 4. Verifying Calls – `shouldHaveReceived()`

Use `shouldHaveReceived()` to assert that a method was called on your spy.

#### Basic – method was called (any arguments)

```php
$spy->shouldHaveReceived('send');
```

#### With specific arguments

```php
$spy->shouldHaveReceived('send')
    ->with('user@example.com', 'Welcome');
```

#### With multiple arguments as an array

```php
$spy->shouldHaveReceived('send', ['user@example.com', 'Welcome']);
```

#### With argument matchers (just like mocks!)

```php
use Mockery;

$spy->shouldHaveReceived('send')
    ->with('user@example.com', Mockery::type('string'));
```

---

### 5. Verifying a Method Was NOT Called – `shouldNotHaveReceived()`

Use `shouldNotHaveReceived()` to assert that a method was **never** called.

```php
// Method was NOT called at all
$spy->shouldNotHaveReceived('delete');

// Method was NOT called with specific arguments
$spy->shouldNotHaveReceived('send')
    ->with('spam@example.com', Mockery::any());
```

---

### 6. Complete Pest Examples

#### Example 1 – Testing an order cancellation

```php
use App\Services\OrderService;
use App\Notifications\OrderNotifier;
use Mockery;

it('sends cancellation notification when order is cancelled', function () {
    // Arrange
    $notifier = Mockery::spy(OrderNotifier::class);
    $service = new OrderService($notifier);

    // Act
    $service->cancel(123);

    // Assert
    $notifier->shouldHaveReceived()
             ->sendCancellation(123, 'customer@example.com');
});

afterEach(function () {
    Mockery::close();
});
```

#### Example 2 – Testing that an email is NOT sent for free orders

```php
it('does not send invoice for free orders', function () {
    // Arrange
    $mailer = Mockery::spy(InvoiceMailer::class);
    $service = new OrderService($mailer);

    // Act
    $service->processFreeOrder(456);

    // Assert
    $mailer->shouldNotHaveReceived('sendInvoice');
});
```

#### Example 3 – Using argument matchers

```php
it('logs user actions with correct data', function () {
    // Arrange
    $logger = Mockery::spy(Logger::class);
    $service = new UserService($logger);

    // Act
    $service->updateProfile(1, ['name' => 'Yan']);

    // Assert – verify the log call with flexible matching
    $logger->shouldHaveReceived('info')
           ->with(
               Mockery::pattern('/^User \d+ updated profile$/'),
               Mockery::type('array')
           );
});
```

---

### 7. When to Use Spies vs Mocks

| Situation | Recommendation |
|-----------|----------------|
| You only care about **one specific interaction** | ✅ Use a spy – ignore everything else |
| You want to follow **Arrange-Act-Assert** style | ✅ Use a spy – it's more readable |
| You need to **stub return values** | ❌ Use a mock – spies can't return values |
| You have **many expectations** across many tests | ❌ Use a mock – this signals your SUT is doing too much |
| You want **fast failure** on unexpected calls | ❌ Use a mock – spies fail only at the end |
| You're doing **exploratory testing** | ✅ Use a spy – less upfront setup |

---

### 8. Important Limitations

1. **Spies cannot return values** – they only observe. If you need a method to return something, use a mock.

2. **Spies don't fail fast** – with mocks, an unexpected call throws an exception immediately. With spies, you only find out at the end when you run `shouldHaveReceived()`. This can make debugging harder.

3. **Spies hide design problems** – if you're setting up lots of mock expectations in many tests, that's a signal your class is doing too much. Spies ignore irrelevant calls, so they won't alert you to this.

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Create a spy | `Mockery::spy(Class::class)` |
| Verify method was called | `$spy->shouldHaveReceived('method')` |
| Verify method was NOT called | `$spy->shouldNotHaveReceived('method')` |
| Verify with arguments | `$spy->shouldHaveReceived('method')->with($arg1, $arg2)` |
| Verify with matchers | `$spy->shouldHaveReceived('method')->with(Mockery::type('int'))` |
| Verify with array of args | `$spy->shouldHaveReceived('method', [$arg1, $arg2])` |

---

### Key Takeaways

1. **Spies let you assert AFTER the fact** – follow the natural Arrange-Act-Assert pattern.
2. **Spies ignore calls you don't care about** – less over-specification, cleaner tests.
3. **Use `shouldHaveReceived()` to verify** and `shouldNotHaveReceived()` to deny.
4. **Argument matching works the same** as with mocks – use `with()` and matchers.
5. **Spies can't stub return values** – if you need fake return data, use a mock.
6. **Choose spies when you only care about a few interactions** and mocks when you need precise control over everything.