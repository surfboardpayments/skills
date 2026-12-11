---
title: "Test Cards"
source: https://www.surfboardpayments.com/developers/guides/test-cards
category: online
tags: [Online, Testing, Demo, Cards, Payment Page, Self-Hosted Checkout]
generated: true
---

# Test Cards

> Card numbers to use in the demo environment while you build an online checkout: cards that approve, and cards that return a specific decline so you can test how your integration handles it.

## Overview

These cards work in the demo environment, on the [Payment Page](/developers/guides/payment-page/) and in the card fields of [Self-Hosted Checkout](/developers/guides/self-hosted-checkout/). Enter them in the checkout as a customer would, with the expiry date and CVV listed next to each card.

Use them to test both sides of a payment: that an approved payment completes your order, and that each kind of decline reaches your checkout and backend the way you expect.

> **Demo environment only:** test cards don't work in production. Real cards used in demo are voided automatically after 30 minutes and never settle. See [Environments](/developers/guides/api-conventions/#environments).

## Approved Cards

Use these for the happy path: a payment that completes.

| Card | PAN | Expiry | CVV |
|------|-----|--------|-----|
| Visa credit | 4175773148887014 | 07/2029 | 276 |
| Visa debit | 4175774970244928 | 02/2029 | 011 |
| Visa contactless | 4032039289054175 | 11/2029 | 737 |
| Visa decimal amount | 4032035854414802 | 05/2029 | 737 |

## Decline Cards

Each of these returns the decline named next to it, so you can check that your integration handles it.

| Decline | PAN | Expiry | CVV |
|---------|-----|--------|-----|
| Invalid amount or currency conversion field overflow | 4032031558622659 | 02/2026 | 305 |
| Invalid account number (no such number) | 4032031307092584 | 11/2024 | 226 |
| Stolen card, pick up (fraud account) | 4665544188826213 | 06/2027 | 008 |
| Lost card, pick up (fraud account) | 4665543037020358 | 08/2025 | 174 |
| Not sufficient funds | 4665543037020358 | 08/2025 | 174 |
| Expired card or expiration date is missing | 4665540747310574 | | |
| Incorrect PIN or PIN missing | 4665549391120536 | 12/2026 | 041 |
| Transaction not permitted to cardholder | 4665546084016153 | 07/2025 | 682 |
| Exceeds approval amount limit | 4665542394801657 | 05/2026 | 577 |
| Exceeds withdrawal amount limit | 4032038783505658 | 02/2025 | 805 |
| Restricted card (card invalid in this region or country) | 4032035768826463 | 10/2028 | 525 |
| Cryptographic error found in PIN | 4665543598693643 | 03/2028 | 863 |
| No universal account | 4665542033946640 | 01/2027 | 803 |
| Expiration date mismatch | 4665540859406780 | 12/2025 | 783 |
| Restricted card | 4665540167093650 | 05/2024 | 988 |
| Currency discrepancy | 4665543949359837 | 03/2025 | 948 |
| Expired card (credit) | 4665543811042412 | 10/2028 | 233 |
| Expired card (debit) | 4665541003301430 | 04/2025 | 859 |
| Blocked card | 4665545618928743 | 03/2025 | 697 |
| Exceeds PIN retry limit | 4665546857248538 | 11/2024 | 402 |
| Debit card not accepting contactless | 4665546055004014 | 06/2026 | 087 |
| Damaged chip card | 4665546862819737 | 08/2024 | 045 |
| Invalid currency | 4665544544585016 | 12/2028 | 019 |
| Credit not processed | 4665544197857415 | 08/2026 | 714 |
| Duplicate charge | 4665543461939479 | 08/2026 | 269 |

## What to Check

For every test payment, confirm the outcome from your backend rather than from the browser redirect alone:

1. Check the order and payment status the way [Payment Lifecycle](/developers/guides/payment-lifecycle/#checking-order-status) describes, or from the [webhook](/developers/guides/webhooks-notifications/) you subscribe to.
2. For an approved card, check that the order is marked paid and the goods are released only after that.
3. For a decline card, check that the customer sees a clear message and can try another card, and that the order is not marked paid. Errors raised in the card fields are listed under [Payment Error Codes](/developers/guides/self-hosted-checkout/#payment-error-codes).
4. If you store cards for later, run the first payment with an approved card and then charge the stored token. See [Tokens](/developers/guides/tokens/) and [Recurring Payments](/developers/guides/recurring-payments/).

## Other Payment Methods

These cards cover card payments. Other methods are tested differently:

- **Apple Pay** works in demo once the store is approved and the domain association file is in place. Test in Safari.
- **Klarna** is activated for the test merchant the same way as in production.
- **Swish** has no test mode. Swish payments on a test merchant are live and move real money.

See [Testing in the Demo Environment](/developers/guides/payment-methods/#testing-in-the-demo-environment) for each method.

## In-Store Testing

These cards are for online integrations. For in-store payments, the Terminal Tester app on Android simulates payments with built-in success and failure cards. See [Getting Started](/developers/guides/getting-started/#step-3-know-the-environments).

## Reference

- [Payment Page](/developers/guides/payment-page/)
- [Self-Hosted Checkout](/developers/guides/self-hosted-checkout/)
- [Payment Lifecycle](/developers/guides/payment-lifecycle/)
- [Create Order Error Codes](/developers/guides/create-order-error-codes/)
- [Integration portal](https://integrate.surfboardpayments.com/)
