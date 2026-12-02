---
description: Create, replace and secure the rotki premium API key and secret on the Devices & API tab of rotki.com, and add them to the rotki app to activate premium.
---

# API Credentials

rotki premium uses API credentials to connect your subscription to the rotki application. This guide explains how to create, manage, and secure your API credentials.

## What are rotki Premium API Credentials?

The API Key and Secret are authentication credentials that:

- Link your rotki app to your premium subscription
- Enable premium features in the application
- Allow cloud backup and sync across devices
- Identify your account for device limit management

## Creating API Credentials

After purchasing a subscription, you need to manually generate your API credentials. They are on the [Devices & API](https://rotki.com/home/devices) tab of your rotki.com account, under **Connect the rotki app**, which walks you through three steps for each device:

1. **Copy your API credentials**. The first time, the section says **You haven't generated an API key**. Click **Generate** to create:
   - **API key**: your public identifier
   - **API secret**: your private authentication token
2. **Add them in the rotki app** (see [Using API Credentials in the App](#using-api-credentials-in-the-app))
3. **Your device connects**. It shows up in the device list below once it syncs with your account

You can view and copy both credentials from the Devices & API tab at any time. The Overview tab also links there with **Get your API credentials**.

![Connect the rotki app section on Devices & API with the three steps, the hidden API key and secret, and Create new credentials](/images/premium/api-keys/connect_the_rotki_app.webp)

::: info Manual Generation Required
API Credentials are not automatically created after payment. You must click **Generate** to create them for the first time. Without a premium plan, Devices & API shows a link to the plans instead.
:::

## Using API Credentials in the App

After creating your API credentials, add them to rotki:

1. Open the rotki application
2. Navigate to **API Keys** → **rotki Premium** in the sidebar
3. Enter your **API Key** and **API Secret**
4. Click **Setup**

![Set up rotki premium API key/secret pair in an existing account](/images/premium/api-keys/premium_set.webp)

## Managing API Credentials

### Viewing Your Credentials

From the [Devices & API](https://rotki.com/home/devices) tab:

- Your API key and secret are hidden by default. Click the eye button in a field to show it
- You can copy each one with the copy button next to it, without showing it

### Regenerating Credentials

If you need to replace your credentials:

1. Go to the [Devices & API](https://rotki.com/home/devices) tab
2. Click **Create new credentials**. The new API key and secret replace the old ones at once, without a confirmation step
3. Your devices stop syncing until you add the new credentials to each of them. Update the credentials in the app on every device you use

::: tip When to Regenerate

- If you suspect your credentials have been compromised
- If you want to revoke access from all devices
  :::

## Security Best Practices

### Protecting Your Credentials

::: danger Keep Your Secret Safe

- **Never** share your API Secret with anyone
- **Never** post it in public forums or Discord
- **Never** commit it to version control (Git, etc.)
- **Never** send it via unencrypted channels
  :::

### Storage Recommendations

Store your API credentials securely:

- Use a password manager (1Password, Bitwarden, KeePass, etc.)
- Keep backups in a secure location
- Don't save them in plain text files
- Don't email them to yourself

### If Credentials are Compromised

If you believe your API credentials have been exposed:

1. **Immediately** click **Create new credentials** on the [Devices & API](https://rotki.com/home/devices) tab
2. Update all your legitimate devices with the new credentials
3. Remove any device you don't recognize from the device list on the same tab
4. Monitor your account for unusual activity

## API Keys and Device Limits

Each premium tier has a device limit. Each rotki app account where you add your
API credentials is registered as a new device and counts toward your device limit.

For more information about managing your devices, device limits, and what to do
when you exceed your device limit, see the [Device Management](/premium/devices) documentation.

## Troubleshooting

### Invalid API Key/Secret Error

If you see authentication errors:

1. Verify you copied the credentials correctly (no extra spaces)
2. Ensure your subscription is active (check the [Overview](https://rotki.com/home/subscription) tab)
3. Verify the credentials in the app match the ones on the [Devices & API](https://rotki.com/home/devices) tab. If someone clicked **Create new credentials**, the old ones no longer work
4. Try creating new credentials

### Can't See My API Key/Secret

If you can't see your credentials on the Devices & API tab:

1. Verify you're logged in to the correct rotki.com account
2. Ensure you've already generated API credentials (if not, click **Generate**)
3. Check your subscription is active: without premium, the tab does not show credentials
4. Refresh the page
5. Contact [info@rotki.com](mailto:info@rotki.com) if the issue persists

### Premium Features Not Working

If premium features aren't activating:

1. Verify API credentials are entered correctly in the app
2. Check your subscription is active and not expired
3. Ensure you haven't exceeded your device limit
4. Try removing and re-adding the credentials
5. Check the app logs for specific errors

When premium is successfully activated in the app you should see a `rotki Premium is active` banner in the rotki Premium view.

![Active rotki premium](/images/premium/api-keys/active_premium.webp)

### Multiple Devices Not Syncing

If sync isn't working across devices:

1. Verify all devices use the same API credentials
2. Ensure "Allow data sync with rotki Server" is enabled (see [Sync Guide](/usage-guides/#sync-data-with-rotki-server))
3. Check you haven't exceeded device limits
4. Manually trigger sync from the toolbar
