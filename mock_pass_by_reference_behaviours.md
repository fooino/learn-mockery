## Mockery Pass‑by‑Reference Behaviours – A Practical Guide for Pest

When a PHP method accepts a parameter **by reference** (using `&`), any changes made to that parameter inside the method are reflected in the original variable passed in.

Mockery handles pass‑by‑reference correctly for most user‑defined classes because it can inspect the method signature using Reflection. However, there are special cases where you need to be explicit – especially with **internal PHP classes** and **protected methods**.

---

### 0. Setup Reminder

Always clean up after each test:

```php
afterEach(function () {
    Mockery::close();
});
```

---

### 1. The Problem – A Simple Example

Consider this class:

```php
class Counter
{
    public function increment(&$number)
    {
        $number++;
    }
}
```

When you call `$counter->increment($value)`, the original `$value` variable is modified:

```php
$value = 1;
$counter = new Counter();
$counter->increment($value);
echo $value; // 2
```

**The challenge in testing:** When you mock `increment()`, how do you simulate the fact that it modifies the referenced variable?

---

### 2. The Solution – Using `Mockery::on()` with a Closure

Use **`Mockery::on()`** with a closure that receives the parameter **by reference** and modifies it.

```php
use App\Services\Counter;
use Mockery;

it('modifies the referenced variable', function () {
    $mock = Mockery::mock(Counter::class);
    
    // Use Mockery::on() to capture the reference and modify it
    $mock->shouldReceive('increment')
         ->once()
         ->with(Mockery::on(function (&$number) {
             $number++;  // Modify the referenced variable
             return true; // Return true to indicate the argument matched
         }));
    
    $value = 1;
    $mock->increment($value);
    
    expect($value)->toBe(2);
});
```

**Key points:**
- The closure **must** accept the parameter by reference (`&$number`)
- The closure **must** return `true` for the argument to be considered a match
- Inside the closure, you can manipulate the referenced variable however you need

---

### 3. Real-World Example – Modifying an Array

Here's a more practical example – mocking a method that adds an `_id` field to a passed array:

```php
use App\Repositories\DocumentRepository;
use Mockery;

it('adds an _id field to the document', function () {
    $repo = Mockery::mock(DocumentRepository::class);
    
    $repo->shouldReceive('insert')
         ->once()
         ->with(Mockery::on(function (&$data) {
             if (!is_array($data)) {
                 return false;
             }
             $data['_id'] = 123;  // Add the _id field
             return true;
         }));
    
    $document = ['name' => 'My Document'];
    $repo->insert($document);
    
    expect($document)->toHaveKey('_id', 123);
});
```

---

### 4. Internal PHP Classes – The Special Case

Mockery **cannot** analyse method parameters for **internal PHP classes** (like `MongoCollection`, `DateTime`, etc.) using Reflection. For these, you must explicitly tell Mockery which parameters are passed by reference.

#### Step 1: Configure the parameter map

Use `Mockery::getConfiguration()->setInternalClassMethodParamMap()` to declare the method signature:

```php
Mockery::getConfiguration()->setInternalClassMethodParamMap(
    'MongoCollection', // Class name
    'insert',          // Method name
    ['&$data', '$options = []]' // Parameter list with & for references
);
```

#### Step 2: Create the mock and set expectations

```php
$mock = Mockery::mock('MongoCollection');

$mock->shouldReceive('insert')
     ->once()
     ->with(
         Mockery::on(function (&$data) {
             $data['_id'] = 123;
             return true;
         }),
         Mockery::any() // The second parameter ($options)
     );
```

#### Complete Pest example

```php
use Mockery;

it('mocks MongoCollection insert with pass-by-reference', function () {
    // 1. Configure the internal class parameter map
    Mockery::getConfiguration()->setInternalClassMethodParamMap(
        'MongoCollection',
        'insert',
        ['&$data', '$options = []']
    );
    
    // 2. Create the mock
    $mongo = Mockery::mock('MongoCollection');
    
    // 3. Set expectation with reference manipulation
    $mongo->shouldReceive('insert')
          ->once()
          ->with(
              Mockery::on(function (&$data) {
                  if (!is_array($data)) {
                      return false;
                  }
                  $data['_id'] = 123;
                  return true;
              }),
              Mockery::any()
          );
    
    // 4. Execute
    $data = ['a' => 1, 'b' => 2];
    $mongo->insert($data);
    
    // 5. Assert
    expect($data['_id'])->toBe(123);
});

afterEach(function () {
    Mockery::close();
    Mockery::resetContainer(); // Clean up configuration
});
```

> ⚠️ **Important:** Call `Mockery::resetContainer()` after tests that use `setInternalClassMethodParamMap()` to avoid interfering with other tests.

---

### 5. Protected Methods – Another Edge Case

When dealing with **protected methods** that accept parameters by reference, the approach is similar but requires `shouldAllowMockingProtectedMethods()`.

```php
class Model
{
    public function test(&$data)
    {
        return $this->doTest($data);
    }
    
    protected function doTest(&$data)
    {
        $data['something'] = 'wrong';
        return $this;
    }
}
```

**Testing the protected method:**

```php
use App\Models\Model;
use Mockery;

it('modifies data via protected method', function () {
    // Create a mock that allows protected method mocking
    $mock = Mockery::mock(Model::class)
        ->shouldAllowMockingProtectedMethods()
        ->makePartial(); // Keep other methods real
    
    // Mock the protected doTest() method
    $mock->shouldReceive('doTest')
         ->once()
         ->with(Mockery::on(function (&$data) {
             $data['something'] = 'wrong';
             return true;
         }));
    
    $data = ['foo' => 'bar'];
    $mock->test($data);
    
    expect($data['something'])->toBe('wrong');
});
```

---

### 6. Important Notes

| Scenario | What to do |
|----------|------------|
| **User-defined class** | Use `Mockery::on()` – Mockery detects references automatically |
| **Internal PHP class** | Use `setInternalClassMethodParamMap()` + `Mockery::on()` |
| **Protected method** | Add `shouldAllowMockingProtectedMethods()` |
| **Multiple references** | Use multiple `Mockery::on()` closures, one per reference parameter |
| **Cleanup** | Call `Mockery::resetContainer()` after internal class tests |

---

### Quick Reference Card

| What you want | Code |
|---------------|------|
| Mock a method with a reference parameter | `->with(Mockery::on(function (&$param) { $param = 'new'; return true; }))` |
| Configure internal class references | `Mockery::getConfiguration()->setInternalClassMethodParamMap('Class', 'method', ['&$param'])` |
| Mock protected reference methods | `Mockery::mock(Class::class)->shouldAllowMockingProtectedMethods()` |
| Reset after internal class tests | `Mockery::resetContainer()` |

---

### Key Takeaways

1. **`Mockery::on()` is your tool** for manipulating pass‑by‑reference parameters – the closure receives the reference and can modify it.
2. **The closure must return `true`** for the argument to be considered a match.
3. **Internal PHP classes** (like `MongoCollection`, `DateTime`, etc.) require explicit configuration using `setInternalClassMethodParamMap()`.
4. **Protected methods** need `shouldAllowMockingProtectedMethods()` – the same rule applies when they use references.
5. **Always clean up** with `Mockery::resetContainer()` after configuring internal class maps to avoid polluting other tests.