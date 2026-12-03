---
description: Manage the devices connected to your rotki premium subscription, rename or remove them, and understand the per-tier device limits and registration rules.
---

# Device Management

Manage devices using your rotki premium subscription and understand device limits for your plan tier.

## What are Device Limits?

Each rotki premium tier includes a limit on how many devices can use the same rotki API credentials simultaneously. This prevents unauthorized sharing while allowing you to use rotki on multiple devices you own.

Device limits vary by tier - check the [pricing page](https://rotki.com/pricing) for your tier's specific limit.

## Viewing Your Devices

You can manage devices from two locations:

**On the Website:**

The **Devices** list is on the [Devices & API](https://rotki.com/home/devices) tab of your rotki.com account, below your API credentials. It lists the rotki apps that use your premium subscription, with:

- **Label**: the name of each device
- **Platform**: the operating system it runs on
- **Last seen**: when the device last connected

The **Devices** card on the [Overview](https://rotki.com/home/subscription) tab shows how many devices are connected, and **What your plan includes** on the same tab shows your tier's device limit.

![Devices list on the Devices & API tab with two devices, their platform, when they were last seen and the rename and delete buttons](/images/premium/devices/website_devices_list.webp)

**In the App:**

From **API Keys** → **rotki Premium**:

- View all devices using your API credentials
- See active device count vs. your limit
- Identify which device you're currently using
- Access device management options

![Premium devices management in the app](/images/premium/devices/app.webp)

## Editing Device Names

Device names help you identify which device is which (e.g., "Work Laptop", "Home Desktop", "MacBook Pro").

**On the Website:**

1. Go to the **Devices** list on the [Devices & API](https://rotki.com/home/devices) tab
2. Click the rename (pencil) button on the device
3. Enter a new **Device name** in the **Rename device** dialog and save

**In the App:**

1. Navigate to **API Keys** → **rotki Premium** in the sidebar of the App
2. Find the device to rename
3. Click the edit option
4. Enter a new name
5. Save changes

![Edit device name](/images/premium/devices/edit_device_name.webp)

![Edit device name dialog](/images/premium/devices/edit_device_name_dialog.webp)

::: tip Naming Strategy
Use descriptive names to easily identify devices:

- "MacBook Pro 2023"
- "Home Desktop PC"
- "Work Laptop"
- "Linux Server"

This makes it easier to identify and remove unused devices later.
:::

## Removing Devices

### Why Remove Devices

Remove devices when:

- You've reached your device limit and need to add a new device
- You no longer use a particular device
- You've replaced or sold a device
- A device is showing but shouldn't be

### How to Remove Devices

**On the Website:**

1. Go to the **Devices** list on the [Devices & API](https://rotki.com/home/devices) tab
2. Find the device to remove
3. Click the delete (trash) button on the device
4. Confirm in the **Delete device** dialog

**In the App:**

1. Go to **Settings** → **Account** → **Premium Devices**
2. Find the device to remove
3. Click the remove/delete option
4. Confirm the action

::: warning Immediate Effect
Removing a device takes effect immediately. If rotki is running on that device, it will lose premium access and may show authentication errors.
:::

## Device Limit Exceeded

### What Happens When You Exceed the Limit

If you try to use rotki on a new device after reaching your limit:

- Authentication will fail
- You'll see an error message in the app
- Premium features won't activate
- The app may prompt you to manage devices

### What to Do When You Exceed the Limit

To continue using rotki on a new device:

**Option 1: Remove Unused Devices**

1. Identify devices you no longer use
2. Remove them from the website or another active device
3. Try authenticating again on the new device

**Option 2: Upgrade Your Plan**

If you genuinely need more devices:

1. Review higher tiers on the [pricing page](https://rotki.com/pricing)
2. Click **Upgrade plan** on the [Overview](https://rotki.com/home/subscription) tab
3. See [Upgrading Your Subscription](/premium/plans-and-pricing#upgrading-your-subscription) for details

## Understanding Device Registration

### When is a Device Registered?

A device is registered when you add rotki premium API credentials to the app and successfully authenticate with rotki servers.

### How Devices are Identified

Devices are identified by:

- Hardware identifiers
- Operating system information
- Installation instance

::: info Same Computer, Different Users
Installing rotki multiple times on the same computer (e.g., different user accounts) may register as multiple devices, each counting toward your limit.
:::

::: info Docker and Kubernetes
In a container, the device is tied to the container ID (Docker) or the pod hostname (Kubernetes). Recreating the container or rescheduling the pod can register a new device each time. On Docker and Podman you can mount the host's `/etc/machine-id` to avoid this. See [Premium and device limits](/requirement-and-installation/docker#premium-and-device-limits) for how to keep it stable.
:::

### Device Registration Limits

- Only successfully authenticated devices count toward your limit
- Failed authentication attempts don't register devices
- Removed devices immediately free up a slot

## Managing Multiple Devices

### Best Practices

If you use rotki across multiple devices:

1. **Use descriptive names** - Make it easy to identify each device
2. **Regularly audit** - Remove devices you no longer use
3. **Plan ahead** - Consider your device needs when choosing a tier
4. **Keep track** - Know which devices are actively using your subscription

### Syncing Data Across Devices

Device management is separate from data syncing. To sync your rotki data across devices:

1. Enable "Allow data sync with rotki Server" in each rotki instance
2. Use the same API credentials on all devices
3. See [Sync Data Guide](/usage-guides/#sync-data-with-rotki-server) for details

::: warning Don't Run Simultaneously
Avoid running rotki on multiple devices at the same time to prevent data sync conflicts.
:::

## Checking Your Device Limit

To see your tier's device limit:

- Visit the [Overview](https://rotki.com/home/subscription) tab to see your current tier and, under **What your plan includes**, its limits.
- Check the [Devices & API](https://rotki.com/home/devices) tab to view a list of all your current devices.
- Navigate to **API Keys** → **rotki Premium** in the app to see your limit and a list of your current devices.

## Troubleshooting

### Device not showing in the list

If a device should appear but doesn't:

1. Verify the device successfully authenticated (check in the app)
2. Refresh the devices page
3. Wait a few moments - registration may be processing
4. Check you're logged in to the correct rotki.com account

### Can't remove a device

If you can't delete a device:

1. Ensure you have an active premium subscription
2. Try refreshing the page
3. Try removing from the app instead of the website (or vice versa)
4. Contact [info@rotki.com](mailto:info@rotki.com) for assistance

### Device keeps re-appearing after removal

If a removed device reappears:

1. Ensure rotki isn't still running on that device
2. If you still have access to the device, remove the API credentials from the app
3. The device will re-register if it's still trying to authenticate

### Wrong device count

If the device count seems incorrect:

1. Remove and re-add API credentials in the app to force re-registration
2. Wait a few minutes for the count to update
3. Contact support if the issue persists

### Multiple entries for the same device

If one physical device shows multiple entries:

- This can happen if rotki was reinstalled or data was reset
- Remove the duplicate/old entries
- Keep only the active registration

## Security Considerations

### Unauthorized Devices

If you see devices you don't recognize:

1. **Immediately** remove them from the devices list
2. Replace your API credentials by clicking **Create new credentials** on the [Devices & API](https://rotki.com/home/devices) tab
3. Update your legitimate devices with the new credentials
4. Contact [info@rotki.com](mailto:info@rotki.com) to report the issue

See [API Keys & Secrets](/premium/api-keys#if-credentials-are-compromised) for security best practices.

### Regular Audits

::: tip Security Best Practice
Periodically review your devices list (monthly or quarterly) to:

- Ensure all listed devices are yours
- Remove old devices you no longer use
- Verify no unauthorized access has occurred
  :::
