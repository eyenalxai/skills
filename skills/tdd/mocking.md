# When to mock

Mock at **system boundaries** only:

- External APIs (payment, email)
- Databases, only when a test database is not available
- Time and randomness
- The file system, only when the behavior under test depends on real files

Use real instances for your own classes and modules, internal collaborators, and anything you control because a mock at an internal boundary tests the mock, not the code.

## Designing for mockability

At system boundaries, design interfaces that are easy to mock.

**1. Use dependency injection**

Pass external dependencies in so tests can substitute them:

```typescript
// Easy to mock
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to mock
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. Prefer SDK-style interfaces over generic fetchers**

Create one function per external operation so each one stays independently mockable:

```typescript
// GOOD: Each function is independently mockable
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: Mocking requires conditional logic inside the mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

The SDK approach means:

- Each mock returns one specific shape
- Test setup stays free of conditional logic
- The test shows which endpoints it exercises
- Type safety per endpoint
