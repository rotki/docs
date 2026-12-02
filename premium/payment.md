---
description: "Buy a rotki premium subscription step by step: pick a plan, enter your invoice details, add a discount or referral code, pay by card, PayPal or crypto."
---

# Payment Process

This guide walks you through the process of purchasing a rotki premium subscription.

## Step 1: Select Your Plan

1. Visit the [pricing page](https://rotki.com/pricing)
2. Choose the **Monthly** or **Yearly** tab
3. Review the available tiers and their features
4. Click **Get &lt;plan&gt;** on the tier you want, for example **Get Basic**

Prices include VAT for your country. See [Prices and VAT](/premium/plans-and-pricing#prices-and-vat).

If you are not logged in, you are asked to log in or create an account first.

### Creating an Account

Signing up takes two steps:

1. **Account**: your username, e-mail address and password
2. **Invoice details**: your name and billing address. Every subscription payment comes with an invoice, and these details are only printed on it. If you buy for a company, turn on **I'm buying for a company** and enter the company name and, optionally, its **VAT ID**

You can change the invoice details later under **Invoice details** on the [Billing](https://rotki.com/home/billing) tab. See [Invoice Details and VAT](/premium/subscription#invoice-details-and-vat).

::: tip Have a Referral Code?
If you have a referral code, you can enter it during checkout to get a discount on your first payment. See [Using a Referral Code](/premium/referrals#using-a-referral-code) for details.
:::

## Step 2: Apply Discount/Referral Code (Optional)

The payment page shows your plan in the **Order summary**. If you have a referral code or discount code:

1. Click **Add a discount or referral code**
2. Enter your code in the **Discount or referral code** field and click **Apply**
3. The summary shows the code as applied, the discount and how much you save
4. Check the **Due today** amount before you pay

A referral code from a share link is applied for you, so you do not need to type it. Codes apply to the first payment only.

See [Referral Program](/premium/referrals) for more information about referral codes.

## Step 3: Choose Payment Method

The payment page asks **How would you like to pay?** and offers three tiles:

| Tile       | Renewal                 |
| ---------- | ----------------------- |
| **Card**   | Renews automatically    |
| **PayPal** | Renews through PayPal   |
| **Crypto** | One payment, no renewal |

Before you pay, accept the refund and cancellation policy. The order summary always shows the VAT included, any discount or credit, what is **Due today**, and, for card and PayPal, the amount and date of the next renewal.

![Payment page with the Card, PayPal and Crypto tiles, the card form and the order summary with VAT included](/images/premium/payment/payment_method_tiles.webp)

### Credit/Debit Card (Auto-Renewable)

Pay with your credit or debit card for automatic renewals.

**Benefits:**

- Automatic monthly or yearly renewals
- No need to manually repurchase
- Manage cards from the **Payment method** section on Billing (see [Payment Methods](/premium/payment-methods))

**How it works:**

1. Select **Card**
2. Pick a saved card, or enter a new one (**Card number**, **Expiry date**, **CVV**)
3. Click **Subscribe and pay** with the amount shown
4. If your bank asks, confirm the payment (see below)
5. Your card is saved and set for auto-renewal. Your subscription renews automatically until canceled

::: info Confirm with your bank
Some banks ask you to confirm a card payment (3D Secure). The page then shows **Confirm with your bank** with the amount you are paying. Complete the step from your bank, which usually takes less than a minute, and keep the page open for a few seconds afterwards while the payment finishes. Renewals are usually charged without this step.
:::

::: tip Saved Cards
Cards used for subscription payments are automatically saved to your account. You can view and manage them in the **Payment method** section of the [Billing](https://rotki.com/home/billing) tab.
:::

**Payment Processor:** Braintree (a PayPal company)

### PayPal (Auto-Renewable)

Pay through your PayPal account for automatic renewals.

**Benefits:**

- Automatic monthly or yearly renewals
- Use your existing PayPal balance or linked payment methods
- Secure PayPal authentication

**How it works:**

1. Select **PayPal**
2. Click the PayPal button. It opens a PayPal window. Keep the rotki tab open
3. Log in to PayPal and approve the amount
4. The rotki page updates by itself when you are done
5. PayPal then charges the plan price each month or year until you cancel

::: info PayPal Subscriptions
The billing agreement also shows in your PayPal account. We recommend canceling from your [rotki account](https://rotki.com/home/subscription) so both sides stay in sync.
:::

### Cryptocurrency (Non-Renewable)

Pay with cryptocurrency for one subscription period.

**Benefits:**

- Privacy-focused payment option
- No recurring charges
- Several networks and tokens

**How it works:**

1. Select **Crypto**
2. Under **1. Choose network and token**, pick the network and the token you want to pay with
3. Click **Show payment details**. Have a funded wallet ready: the price is held for 3 hours from this point
4. Under **2. Send the payment**, pay in one of two ways:
   - Click **Connect wallet**, then **Pay with wallet**, and approve the payment in your wallet. This fills in the amount and network for you. If your wallet is on another network, click **Switch network** first
   - Or send it yourself from any wallet: send the **exact amount** shown, on the network shown, to the address shown. Use **Show QR code** to scan it with a phone wallet
5. The page shows **Waiting for your payment** until the transaction is seen. You can close it once you have sent the payment: we e-mail you when it is confirmed, usually within 7 minutes

To pay with a different network or token before sending, click **Change** next to the network and token.

::: warning Important: Non-Renewable
Crypto subscriptions do **not** renew. We e-mail you before the period ends so you can pay for the next one with **Renew** on your account.

**Exact Amount Required:** Send exactly the amount shown, on the network shown. A different amount, network or token can't be matched to your order.
:::

**Supported cryptocurrencies:** the network and token lists on the payment page show what is currently accepted.

![Crypto payment step: USDC on Ethereum, the exact amount, Connect wallet, the receiving address and an example QR code](/images/premium/payment/crypto_payment.webp)

::: info Example values
The QR code in this screenshot is a non-scannable example. Always use the amount, address and QR code shown on your own payment page.
:::

## Step 4: Payment Confirmation

After completing payment:

1. The confirmation page shows what you paid today and, for card and PayPal, your next payment
2. You'll receive a confirmation email
3. An invoice is generated and listed under **Billing history** on the [Billing](https://rotki.com/home/billing) tab
4. Your premium subscription is now active

## Step 5: Activate your subscription in the App

After successful payment, you need to manually generate your API credentials and
add them to the rotki application.

1. Create your API key on the [Devices & API](https://rotki.com/home/devices) tab
2. Navigate to **API Keys** → **rotki Premium** in the app and enter your **API Key** and **API Secret**

See [API Keys & Secrets](/premium/api-keys) for detailed instructions.

## Invoices and Receipts

All payment invoices are automatically generated and stored in your account.

**To access invoices:**

1. Go to the [Billing](https://rotki.com/home/billing) tab
2. Find the payment under **Billing history**
3. Click **Download**

The name, company, VAT ID and address on the invoice come from **Invoice details** on the same tab. Changes there apply to invoices issued after you save.

## Payment Issues

### Payment Failed

If your payment fails:

1. Verify your payment details are correct
2. Check that you have sufficient funds
3. Contact your bank or payment provider
4. Try an alternative payment method

If the error message includes a reference, quote it when you contact support.

### Crypto Payment Not Detected

If your crypto payment isn't detected:

1. Verify you sent the **exact amount** shown, on the network shown
2. Check the transaction on the blockchain explorer
3. Wait for sufficient confirmations
4. Contact [info@rotki.com](mailto:info@rotki.com) with your transaction hash if issues persist

### Renewal Failed

If an automatic renewal fails:

1. Check the **Payment method** section on the [Billing](https://rotki.com/home/billing) tab
2. Verify your card hasn't expired
3. Ensure sufficient funds are available
4. Add a new card and set it for auto-renewal if needed

::: tip
You'll receive email notifications before renewals and if renewal attempts fail, giving you time to update payment information.
:::
