# Troubleshooting

## Device shows offline in the dashboard

- Check the app shows **Live**. If it shows **Offline**, tap the power button.
- Check the phone has an internet connection.
- Make sure battery optimization is disabled for the app (see
  [permissions](permissions.md)).
- Force stop the app and reopen it to reconnect.

## Activation token rejected

- Check all 6 characters.
- Get a fresh token from your provider account and try again.
- To replace the token on an activated phone, open Activation and tap **Clear**.

## "Needs attention" on Home

Tap **Set up** to see which permissions are still off and allow them.

## Messages not arriving

- Confirm the SIM can receive SMS normally (send a test text to it).
- Check the app still has SMS permission: **Settings > Apps > OTPocket
  Provider > Permissions**.
- Some manufacturers kill background apps aggressively (Xiaomi, Oppo, Vivo,
  Huawei). Look for "autostart" or "background activity" settings for the
  app and enable them.

## Android blocks the install

Google Play Protect may stop an app that reads SMS when it is installed from a
browser or chat app. Check the file came from this repository's Releases page.

## Still stuck

Open an [issue](../../issues) with your Android version, phone model and
what you see in the app.
