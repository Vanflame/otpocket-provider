# Permissions

OTPocket Provider asks for a small set of permissions. All of them are used
only for the provider function: reading incoming SMS on the paired SIM and
keeping the connection alive.

| Permission | Why it is needed |
| --- | --- |
| Receive and read SMS | Forwards incoming messages to your OTPocket dashboard. |
| Phone / SIM state | Reports SIM inventory (carrier, slot, status) to the dashboard. |
| Notifications | Shows a persistent notification so Android keeps the service running. |
| Foreground service | Keeps the connection alive in the background. |
| Network access | Connects to the OTPocket server. |
| Install apps | Installs new versions of this app when you tap **Install update**. Needed to go live. |

## Battery optimization

For reliable delivery, exclude the app from battery optimization:

**Settings > Apps > OTPocket Provider > Battery > Unrestricted**

Exact wording varies by manufacturer.
