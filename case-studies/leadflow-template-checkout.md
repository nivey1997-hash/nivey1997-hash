# LeadFlow Templates: from demo catalog to self-serve checkout

[Open the live store](https://leadflow-ai.org/templates/) · [View a product](https://leadflow-ai.org/templates/studio/cala-house/)

## The problem

The site already showcased designs, but a customer needed a way to pay for a specific design and receive the matching editable files without waiting for a manual email. The storefront also needed to keep its existing membership separate from individual purchases.

## What I shipped

A public catalog with 24 individually purchasable designs and a separate membership covering 26 other designs. A buyer selects a design, pays on Stripe Checkout, then receives the matching ZIP from the confirmation page and by email. No separate store account is required.

| Decision | Reason |
| --- | --- |
| Stripe-hosted checkout, with the product and price fixed at the server | Keep card entry out of the storefront and prevent the browser from setting a price. |
| Verify a signed Stripe payment event before granting access | A redirect to the confirmation page is not proof of payment. |
| Keep downloads private and use expiring access links | Buyers can retrieve the file without making the ZIP public. |
| Suppress duplicate fulfillment when Stripe retries an event | A retry should not send a second delivery email. |
| Tell buyers when a preview asset is not in the ZIP | The demo and the delivered files are not always identical. |

```text
Buyer selects design → Stripe-hosted checkout
                              ↓ signed paid event
                     Netlify fulfillment function
                              ↓
              Private download + email backup
```

## How I verified it

- Checked that every live purchase button mapped to its intended Stripe product and price. No live card was charged in verification.
- Completed a Stripe test payment for Axis Titles, then matched the browser and email downloads to the expected ZIP using a file checksum.
- Checked that a repeated event did not send duplicate fulfillment and that invalid or expired access was denied.
- Verified that the launch did not replace the existing monthly membership.

**Scope:** This is a deployed system, not a sales claim. The end-to-end test used Stripe test mode. Production code, buyer data, and credentials are not public.

[Back to profile](https://github.com/nivey1997-hash)
