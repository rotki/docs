---
description: Add and remove saved cards for rotki premium in the Payment method section on Billing, choose the card set for auto-renewal, and re-authorize it.
---

# Payment Methods

Manage your saved credit/debit cards and choose which one pays for your rotki premium renewals.

## Accessing Payment Methods

Saved cards are in the **Payment method** section at the top of the [Billing](https://rotki.com/home/billing) tab of your rotki.com account.

::: info Moved to Billing
Payment methods used to have their own page. Old links to `rotki.com/home/payment-methods` now open the Billing tab.
:::

The section appears once you have paid by card or saved a card. If you have only paid with PayPal or crypto and have never saved a card, Billing does not show it; your first card is saved when you pay by card at checkout.

![Payment method section on Billing with a saved Visa card marked Auto-renewal card, Re-authorize, delete and Add card](/images/premium/payment-methods/payment_method_section.webp)

## Overview

The **Payment method** section allows you to:

- View all saved credit/debit cards
- Add new cards without making a purchase
- Choose the card that pays for your renewals (**Set for auto-renewal**)
- Re-authorize the auto-renewal card
- Remove cards you no longer use

::: info Automatic Card Saving
When you purchase a subscription with a credit/debit card, it's automatically saved to your account and set for auto-renewal, so renewals can process smoothly.
:::

## Adding a Payment Method

### Add Card Without Purchase

Once the section is shown, you can save another card for future use without making a purchase. Your e-mail address must be confirmed.

1. Go to the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Click **Add card**
3. Enter your card details:
   - Card number
   - Expiration date
   - CVV/CVC code
4. Click **Add card** to save it. Your bank may ask you to confirm the card

The card is now available for subscription purchases and renewals.

### Cards Added During Purchase

When you buy a subscription with a credit/debit card:

1. Enter card details at checkout
2. Complete the payment
3. The card is **automatically saved** to your account
4. It appears in the **Payment method** section on Billing
5. It's set for auto-renewal

## Viewing Saved Cards

Each saved card shows:

- **Card type** (Visa, Mastercard, Amex, etc.)
- **Last 4 digits** of the card number (**Card ending in 1234**)
- **Expiration date**
- **Auto-renewal card**, on the card that pays your renewals

An expired card is marked as expired. Delete it and add a new one.

::: info Security
For security, only the last 4 digits of your card number are displayed. Full card numbers are never stored or shown.
:::

## Setting a Default Card

Active premium subscribers who pay by card can choose which saved card pays for renewals.

### How to Set the Auto-Renewal Card

1. Go to the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Find the card you want to use for renewals
3. Click **Set for auto-renewal**
4. The **Card Verification** dialog shows the amount and date of the next charge. Confirm, and complete the 3D Secure check if your bank asks for it
5. The card is now marked **Auto-renewal card** and replaces the previous one for all future renewals

::: tip Card subscribers only
**Set for auto-renewal** appears only while you have an active subscription paid by card. It is not available for crypto subscriptions.
:::

### Re-authorizing the Auto-Renewal Card

If your bank asks you to confirm the card again, or a renewal failed on an otherwise valid card, click **Re-authorize** on the auto-renewal card and confirm it in the **Card Verification** dialog. This renews the authorization for future charges without changing the card.

### What Happens at Renewal

When your subscription renews:

- The auto-renewal card is charged automatically
- You receive a confirmation email
- An invoice is generated and listed under **Billing history** on the [Billing](https://rotki.com/home/billing) tab
- If payment fails, you're notified and can update your payment method

## Removing a Payment Method

To delete a saved card:

1. Go to the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Find the card you want to remove
3. Click the delete icon on the card
4. Confirm in the **Remove Saved Card** dialog

::: warning The auto-renewal card cannot be deleted
The card that pays your subscription cannot be deleted. To remove it, first add another card and click **Set for auto-renewal** on it, then delete the old one.
:::

## Updating Card Information

You cannot directly edit a saved card. To update card details:

1. Add the new card with **Add card**
2. Click **Set for auto-renewal** on the new card
3. Remove the old card

This ensures secure handling of payment information.

## Payment Methods and Renewals

### Card Renewals

Subscriptions paid with credit/debit cards renew automatically using the auto-renewal card.

**Before each renewal:**

- Verify your auto-renewal card is current and valid
- Ensure sufficient funds are available
- Check the expiration date hasn't passed

### PayPal Renewals

If you paid with PayPal:

- Renewals are processed through PayPal directly
- You manage the payment source in your PayPal account settings
- Saved cards on Billing don't apply to PayPal subscriptions

### Crypto Subscriptions

Crypto subscriptions are **not auto-renewable**:

- Card operations are not available for crypto subscriptions
- You must pay again when the subscription period ends
- See [Payment Process](/premium/payment#cryptocurrency-non-renewable) for details

## Troubleshooting

### My card won't save

If you have trouble saving a card:

1. Verify all card details are entered correctly
2. Check the card is valid and not expired
3. Complete the confirmation if your bank asks for one
4. Try a different browser or clear cache
5. Contact [info@rotki.com](mailto:info@rotki.com) if issues persist

After several failed attempts the site asks you to wait a while before trying again.

### Renewal failed with my saved card

If an automatic renewal fails:

1. Check the card hasn't expired
2. Verify sufficient funds are available
3. Contact your bank to ensure the charge wasn't blocked
4. Click **Re-authorize** on the card, or add a new card and set it for auto-renewal
5. Manually renew from the [pricing page](https://rotki.com/pricing) if necessary

::: tip Renewal Notifications
You'll receive email notifications if a renewal fails, giving you time to update your payment method before your subscription expires.
:::

### Can't set the auto-renewal card

If **Set for auto-renewal** is missing or fails:

1. Verify you have an **active** premium subscription paid by card
2. Ensure the card is already saved to your account
3. Complete the confirmation with your bank if it asks for one
4. Try refreshing the page
5. Contact [info@rotki.com](mailto:info@rotki.com) for assistance

### I don't see my cards

If saved cards aren't showing:

1. Verify you're logged in to the correct account
2. Check if you completed a card payment (crypto payments don't save cards)
3. Clear browser cache and reload
4. If the section shows **We couldn't load your saved cards**, click **Try again**

## Security and Privacy

### How Card Data is Stored

- Card details are processed and stored by Braintree (a PayPal company)
- rotki.com never directly stores full card numbers
- Only the last 4 digits and expiration date are displayed
- All payment processing follows PCI DSS compliance standards
