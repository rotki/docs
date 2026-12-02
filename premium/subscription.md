---
description: "Manage your rotki premium subscription on rotki.com: the Overview, Billing, Devices & API and Account tabs, invoices and VAT ID, upgrades, cancel and resume."
---

# Subscription Management

Manage your rotki premium subscription, invoices, API credentials and account settings from your account on rotki.com.

## Accessing Your Subscription

Log in at [rotki.com](https://rotki.com/home/subscription) and open your account. A sidebar (a tab bar on phones) has four tabs:

| Tab               | Address                                                         | What it holds                                                                   |
| ----------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Overview**      | [/home/subscription](https://rotki.com/home/subscription)       | Your plan, what it includes, devices, credit and your last payment              |
| **Billing**       | [/home/billing](https://rotki.com/home/billing)                 | Cards, referrals and credit, billing history, subscriptions and invoice details |
| **Devices & API** | [/home/devices](https://rotki.com/home/devices)                 | The API credentials that connect the rotki app, and the devices that use them   |
| **Account**       | [/home/account-details](https://rotki.com/home/account-details) | Sign-in details, password, e-mail preferences and account deletion              |

::: info Old links
The separate payment methods, customer information and address pages are now part of Billing, and e-mail preferences are part of Account. Old links such as `rotki.com/home/payment-methods` take you to the new place.
:::

![Account sidebar with Overview, Billing, Devices & API and Account, then Download the app and Sign out](/images/premium/subscription/account_tabs.webp)

## Viewing Subscription Details

The **Overview** tab shows, under **Your plan**:

- **Plan name** and **status** (for example Active, or Active until a date after you cancel)
- **Next Billing**: the date and amount of your next payment, or the date your access ends
- **Created**: when the subscription started
- **What your plan includes**: the limits of your tier
- The actions available for your plan, such as **Upgrade plan**, and a **Manage billing** link to the Billing tab

Below the plan, three cards summarize your account:

- **Devices**: how many devices are connected, with a **Manage devices** link
- **Available Credit**: your account credit, with **Your referral code** and a link to share it or see the credit history
- **Last payment**: the amount of your most recent payment with a link to its invoice

If you have premium, Overview also links to **Get your API credentials** on the Devices & API tab.

![Overview tab with an active Basic plan, Upgrade plan and Cancel subscription, what the plan includes, and the Devices, Available Credit and Last payment cards](/images/premium/subscription/overview.webp)

## Managing API Keys

API credentials connect the rotki app to your premium subscription. They are on the [Devices & API](https://rotki.com/home/devices) tab, under **Connect the rotki app**.

See [API Keys & Secrets](/premium/api-keys) for detailed instructions on creating, replacing and securing your API credentials.

## Billing

The [Billing](https://rotki.com/home/billing) tab has five sections:

- **Payment method**: the cards that pay for your renewals. See [Payment Methods](/premium/payment-methods)
- **Refer a friend**: your referral code, share buttons, your available credit and the credit history. See [Referral Program](/premium/referrals)
- **Billing history**: every payment, with its invoice
- **Subscriptions**: every plan on your account and what you can still do with it
- **Invoice details**: the name and address printed on your invoices

## Payment History

All past payments and their invoices are listed under **Billing history** on the [Billing](https://rotki.com/home/billing) tab.

### Accessing Invoices

1. Go to the [Billing](https://rotki.com/home/billing) tab
2. Find the payment under **Billing history**. Each row shows:
   - **Date**
   - **Amount**, with the price before discount and any credit applied
   - **Paid with**: Card, PayPal, Crypto or Bank transfer
   - **Status**: Paid or Refunded
3. Click **Download** in the **Invoice** column

The invoice of your most recent payment is also linked from the **Last payment** card on Overview.

::: info Invoice Generation
An invoice is automatically generated for each payment and available immediately after successful payment.
:::

## Invoice Details and VAT

The **Invoice details** section at the bottom of the [Billing](https://rotki.com/home/billing) tab holds what is printed on your invoices:

- **Name**
- **Company**
- **VAT ID**
- **Address**

You enter these when you sign up. To change them, click **Change** next to **Name and VAT ID** or next to **Address**. Changes apply to invoices issued after you save; invoices already issued keep the old details.

- Add your address before your name and VAT ID: saving the name and VAT ID also checks the address.
- A VAT ID must be verified before it is saved. Enter it and click **Verify**.
- The billing country cannot be changed from the form. Write to [support@rotki.com](mailto:support@rotki.com) if you need to change it.

::: info Reverse charge for EU businesses
If you buy for a company in an EU country other than Germany and your VAT ID is verified, rotki charges no VAT and the invoice notes the reverse charge. Companies in Germany pay German VAT either way. If your VAT ID cannot be verified, checkout says that no reverse charge was applied and links back to Billing.
:::

![Invoice details section on Billing with the name, company, VAT ID and address, each with a Change link](/images/premium/subscription/invoice_details.webp)

## Creating Referral Codes

Any account with a confirmed email can create a referral code to share with others. People using your code get a discount on their first subscription, and you earn account credit when they subscribe.

Your code is shown on Overview and in the **Refer a friend** section on Billing. See [Referral Program](/premium/referrals) for detailed instructions on creating and sharing referral codes.

## Account Credit

Credit earned through referrals and other rewards appears as **Available Credit** on Overview and in the **Refer a friend** section on the [Billing](https://rotki.com/home/billing) tab, where the **Credit history** link opens a list of credit earned and used. Credit is applied automatically to your subscription purchases, renewals, and upgrades, so you do not need to enter anything.

::: warning How credit can be used
Account credit can only be applied to rotki subscription purchases and renewals. It cannot be redeemed for cash, refunded, or transferred to another account.
:::

## Subscriptions

The **Subscriptions** table on the [Billing](https://rotki.com/home/billing) tab lists every plan on your account with its **Plan**, **Created** date, **Next payment** date, **Price** and **Status**. The **Actions** column offers what you can still do with each one:

- **Upgrade plan**: move to a higher tier
- **Cancel subscription**: stop future renewals
- **Resume subscription**: undo a cancellation before the plan ends
- **Renew**: pay for the next period of a crypto subscription

When none of your subscriptions has an action left, the table is folded and the section says how many past subscriptions you have.

## Canceling Your Subscription

You can cancel your subscription at any time.

### How to Cancel

1. Click **Cancel subscription**, on Overview or in the **Subscriptions** table on [Billing](https://rotki.com/home/billing)
2. The **Cancel your subscription** dialog shows the date your plan stays active until and what happens after it. Choose a reason and add a comment if you like
3. Click **Cancel subscription** to confirm, or **Keep my plan** to close the dialog

You receive an e-mail confirming the cancellation.

### After Cancellation

::: warning Important

- Cancellation takes effect at the end of your current billing period
- You retain premium access until the paid period ends
- No refunds are provided for the remaining time in your current period
- After that date, premium features turn off in the rotki app on all your devices and your account goes back to the free limits
- Your data stays on your computer; nothing is deleted locally
  :::

### Reactivating After Cancellation

If you've canceled your subscription but it hasn't expired yet, you can resume it:

1. Click **Resume subscription**, on Overview or in the **Subscriptions** table on [Billing](https://rotki.com/home/billing)
2. The **Resume your subscription** dialog shows your plan, billing period and next payment
3. Click **Resume subscription**. Your plan renews as before

::: tip Resume Before Expiration
You can only resume a subscription before it expires. Once expired, you'll need to purchase a new subscription from the [pricing page](https://rotki.com/pricing).
:::

## Changing Your Plan

### Upgrading to a Higher Tier

1. Click **Upgrade plan**, on Overview or in the **Subscriptions** table on [Billing](https://rotki.com/home/billing)
2. Click **Choose Plan** on a higher tier, then **Upgrade**
3. Checkout shows the prorated amount for the rest of your current period
4. Complete the payment. The upgrade takes effect immediately

See [Upgrading Your Subscription](/premium/plans-and-pricing#upgrading-your-subscription) for detailed information.

### Downgrading or Changing Billing Cycle

To downgrade to a lower tier or change your billing cycle (monthly ↔ yearly):

1. Cancel your current subscription
2. Wait for the current billing period to end
3. Subscribe to your desired tier from the [pricing page](https://rotki.com/pricing)

::: warning No Downgrades
Downgrades are not supported. You must cancel and wait for your subscription to expire before subscribing to a lower tier.
:::

## Account Settings

The [Account](https://rotki.com/home/account-details) tab holds:

- **Sign-in details**: the username and e-mail address you sign in with. To change your e-mail address, write to the address shown there
- **Password**: enter your current password and a new one, then click **Change password**
- **E-mail preferences**: a switch for **Product updates and news**. It saves as soon as you change it. Account and payment e-mails always arrive
- **Delete account**: deletes your account and everything stored with it. This cannot be undone, and you cannot delete your account while you have an active subscription

## Renewal Information

### Automatic Renewal

Subscriptions automatically renew based on your payment method:

- **Card**: charged automatically to the card set for auto-renewal
- **PayPal**: charged automatically through PayPal
- **Crypto**: **not renewed**. We e-mail you before the period ends so you can pay for the next one with **Renew**

### Billing Cycle

New billing cycles start at **UTC midnight** after your subscription expires.

### Renewal Notifications

You'll receive email notifications:

- Before your subscription renews
- After successful renewal
- If renewal payment fails

### Managing Renewal Payment Method

For card payments, you can change which card is used for renewals:

1. Go to the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Click **Set for auto-renewal** on the card you want to use and confirm it with your bank if asked
3. Future renewals will use the selected card

See [Payment Methods](/premium/payment-methods) for details.

## Troubleshooting

### My subscription shows as expired but I paid

1. Check your payment was successful in your bank/PayPal account
2. Verify payment was sent to the correct address (for crypto)
3. Check your email for payment confirmation
4. Contact [info@rotki.com](mailto:info@rotki.com) with payment details

### My renewal failed

1. Check the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Verify your card hasn't expired
3. Ensure sufficient funds are available
4. Add a new card and set it for auto-renewal if necessary
5. Manually renew from the [pricing page](https://rotki.com/pricing) if needed

### I can't access my subscription page

1. Ensure you're logged in to rotki.com
2. Verify you're using the correct account
3. Clear browser cache and try again
4. Contact [info@rotki.com](mailto:info@rotki.com) for assistance
