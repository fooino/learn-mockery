## Mocking in Pest with Mockery – A Practical Guide

This guide breaks down the Mockery documentation into simple, practical terms and see how to use it with Pest.

---

### 1. What's a Test Double?

A **test double** is a fake object that stands in for a real dependency in your tests. Mockery creates three types:

| Type | What it does | When to use |
|------|--------------|-------------|
| **Stub** | Returns preset results, doesn't verify calls | When you just need fake data |
| **Mock** | Returns preset results AND verifies calls happened | When you want to test behavior and interactions |
| **Spy** | Runs real code but lets you observe calls afterward | When you want to monitor without changing behavior |

> **Key insight:** Stubs and mocks are created the same way (`Mockery::mock()`). The difference is what you do with them.

---

### 2. Installation

First, install Mockery in your Pest project:

```bash
composer require mockery/mockery --dev
```

### 3. Guides order to read
- [Creating Test Doubles](creating_test_doubles.md) reference: https://docs.mockery.io/en/latest/reference/creating_test_doubles.html
- [Expectations](expectations.md) reference: https://docs.mockery.io/en/latest/reference/expectations.html
- [Argument Validation](argument_validation.md) reference: https://docs.mockery.io/en/latest/reference/argument_validation.html
- [Alternative Should Receive Syntax](alternative_should_receive_syntax.md) reference: https://docs.mockery.io/en/latest/reference/alternative_should_receive_syntax.html
- [Spies](spies.md) reference: https://docs.mockery.io/en/latest/reference/spies.html
- [Partial Mocks](partial_mocks.md) reference: https://docs.mockery.io/en/latest/reference/partial_mocks.html
- [Mock Protected Methods](mock_protected_methods.md) reference: https://docs.mockery.io/en/latest/reference/protected_methods.html
- [Mock public Properties](mock_public_properties.md) reference: https://docs.mockery.io/en/latest/reference/public_properties.html
- [Mock public Static Properties](mock_public_static_properties.md) reference: https://docs.mockery.io/en/latest/reference/public_static_properties.html
- [Mock Pass‑by‑Reference Behaviours](mock_pass_by_reference_behaviours.md) reference: https://docs.mockery.io/en/latest/reference/pass_by_reference_behaviours.html
- [Mock Demeter Chains & Fluent Interfaces](mock_demeter_chains_and_fluent_interfaces.md) reference: https://docs.mockery.io/en/latest/reference/demeter_chains.html
- [Mockery Exceptions](mocker_exceptions.md) reference: https://docs.mockery.io/en/latest/mockery/exceptions.html
- [Reserved Method Names](reserved_method_names.md) reference: https://docs.mockery.io/en/latest/mockery/reserved_method_names.html