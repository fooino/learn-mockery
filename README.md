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

### 3. Guides order
        1. [Creating Test Doubles](creating_test_doubles.md) From https://docs.mockery.io/en/latest/reference/creating_test_doubles.html