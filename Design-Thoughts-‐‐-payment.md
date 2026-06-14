Yes, during development it is completely free.

For PayPal you'll use the **Sandbox** environment:

```text
Sandbox Buyer Account
        ↓
Sandbox Merchant Account
        ↓
Fake Money
```

No real credit card.

No charges.

No bank account.

No PayPal fees.

You create test accounts in the PayPal Developer Dashboard and simulate purchases.

---

## Credit Card Testing

PayPal Sandbox also supports testing credit card flows.

You can use:

```text
Visa
Mastercard
Amex
```

test cards provided by PayPal.

Again:

```text
Fake card
Fake money
Fake transaction
```

No cost.

---

## When You Go Live

Then fees apply.

Typical PayPal Canada fee is roughly:

```text
~2.9% + fixed fee
```

(varies by volume and account type).

Example:

```text
$25 shirt
↓
PayPal fee ≈ $0.75
↓
You receive ≈ $24.25
```

---

## For Your Portfolio

You don't need to go live.

Most employers will be impressed if you can demonstrate:

```text
Rust Backend
Postgres
React
Cart
Checkout
PayPal Sandbox
Webhooks
Order Status Updates
```

using a sandbox account.

You can literally show:

```text
Create Order
→ PayPal Sandbox
→ Payment Success
→ Order Marked Paid
```

without spending a penny.

---

## Another Option: Stripe

If your goal is learning payments and impressing employers, I'd actually consider:

Stripe

because:

```text
Stripe
✓ Better developer experience
✓ Better docs
✓ Credit cards first
✓ Very common in startups
```

while:

```text
PayPal
✓ Recognizable to users
✓ Also common
✓ Slightly older APIs
```

Many stores actually do:

```text
PayPal
+
Stripe
```

and let customers choose.

For **Charmaine Cat Studio**, I'd start with **PayPal Sandbox** since that was your original idea, get it working end-to-end, and later add Stripe as a second payment provider. That would look excellent on a resume because you've integrated multiple payment systems.

