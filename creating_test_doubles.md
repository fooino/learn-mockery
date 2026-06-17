### 1. Creating Test Doubles

#### Basic creation

```php
// Loosest form - unnamed mock (not recommended)
$mock = \Mockery::mock();

// Named mock - recommended
$mock = \Mockery::mock('foo');
```

#### Mocking a real class (RECOMMENDED)

Always use an existing class name so your mock passes type hints:

```php
$mock = \Mockery::mock(UserRepository::class);
```

This mock will:
- Inherit the type of `UserRepository`
- Pass `instanceof` checks
- Satisfy type hints

#### Mocking interfaces

```php
$mock = \Mockery::mock(PaymentInterface::class);
```

#### Mocking a class that implements interfaces

```php
$mock = \Mockery::mock('MyClass, MyInterface, OtherInterface');
```

---

### 2. Stubs – Fake Data Only

A **stub** returns fake data without caring if the method was actually called.

**Example from the docs**:

```php
it('returns a stubbed user', function () {
    $repo = Mockery::mock(UserRepository::class);
    
    // This is a stub - just returns a value, no verification
    $repo->shouldReceive('findByEmail')->andReturn(new User(['name' => 'Yan']));
    
    $service = new UserService($repo);
    expect($service->getUserByEmail('yan@teste.com')->name)->toBe('Yan');
});
```

**Key point:** The test doesn't care if `findByEmail()` was actually called. It only cares about the return value.

---

### 3. Mocks – Fake Data + Verification

A **mock** does everything a stub does, PLUS it verifies that the method was called correctly.

**Example**:

```php
it('calls send method with expected args', function () {
    $mailer = Mockery::mock(Mailer::class);
    
    // This is a mock - returns nothing, but VERIFIES the call
    $mailer->shouldReceive('send')
           ->once()                          // Must be called exactly once
           ->with('email@teste.com', Mockery::type(User::class));  // With these args
    
    $service = new RegistrationService($mailer);
    $service->register(new User(['email' => 'email@teste.com']));
    
    // If send() wasn't called exactly once with those args, the test fails
});
```

---

### 4. Method Expectations

#### Basic expectation – method must be called

```php
$client = Mockery::mock(PaymentClient::class);
$client->shouldReceive('post');  // Expect post() to be called
```

#### Expect multiple methods

```php
$client->shouldReceive('post');
$client->shouldReceive('delete');  // Both must be called
```

#### Expect with specific arguments

```php
$client->shouldReceive('post')->with($firstArgument, $secondArgument);
```

#### Expect with any argument

```php
$client->shouldReceive('post')->with($firstArgument, Mockery::any());
```

#### Expect with a closure for complex matching

```php
$client->shouldReceive('post')->withArgs(function ($arg) {
    return $arg === 1;
});
```

---

### 5. Return Values

#### Single return value

```php
$client->shouldReceive('post')->andReturn('post response');
```

#### Multiple return values (sequence)

```php
$client->shouldReceive('post')->andReturn('first', 'second', 'third');
// First call returns 'first', second returns 'second', etc.
```

#### Return based on arguments

```php
$client->shouldReceive('post')
       ->with(1)
       ->andReturn('response for 1');
$client->shouldReceive('post')
       ->with(2)
       ->andReturn('response for 2');
```

#### Throw an exception

```php
$mock->shouldReceive('method')->andThrow(new Exception('Something went wrong'));
```

---

### 6. Spies – Observe After the Fact

Spies let the real code run but let you check what was called afterward.

**Example**:

```php
it('spies on real logger call', function () {
    $logger = Mockery::mock(LoggerInterface::class)->makePartial();  // Real code runs
    
    $logger->shouldReceive('info')->once()->with('User registered');
    
    $service = new RegisterService($logger);
    $service->handleRegister();
    
    // The test verifies that info() was called, but the real logger code executed
});
```

---

### 7. Complete Pest Test Example

Here's a full test showing the workflow:

```php
use App\Services\PaymentService;
use App\Repositories\OrderRepository;
use Mockery;

it('processes payment successfully', function () {
    // 1. Create mock dependencies
    $paymentClient = Mockery::mock(PaymentClient::class);
    $orderRepo = Mockery::mock(OrderRepository::class);
    
    // 2. Set expectations
    $paymentClient->shouldReceive('charge')
                  ->once()
                  ->with(100, 'card_123')
                  ->andReturn(['status' => 'success']);
    
    $orderRepo->shouldReceive('updateStatus')
              ->once()
              ->with(1, 'paid');
    
    // 3. Create service with mocked dependencies
    $service = new PaymentService($paymentClient, $orderRepo);
    
    // 4. Execute
    $result = $service->process(1, 100, 'card_123');
    
    // 5. Assert
    expect($result['status'])->toBe('success');
});

// Clean up after each test
afterEach(function () {
    Mockery::close();  // Important!
});
```

---

### 8. Important Reminders

1. **Always close Mockery** after each test to prevent leaks:
   ```php
   afterEach(function () {
       Mockery::close();
   });
   ```

2. **Name your mocks** – always use the real class name for better type safety.

3. **Cannot mock final classes/methods fully** – Mockery supports partial mocks for these cases.

4. **Expectations are strict** – if you expect specific arguments and they don't match, Mockery throws an exception.

---

### Quick Reference

| What you want | Code |
|---------------|------|
| Create a stub/mock | `Mockery::mock(Class::class)` |
| Expect a method call | `->shouldReceive('method')` |
| Expect with arguments | `->with($arg1, $arg2)` |
| Return a value | `->andReturn($value)` |
| Must be called once | `->once()` |
| Must be called N times | `->times(3)` |
| Throw an exception | `->andThrow(new Exception)` |
| Create a spy | `->makePartial()` |