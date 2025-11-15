# Troubleshooting

## Device shows offline in the dashboard

- Check the phone has an internet connection.
- Make sure battery optimization is disabled for the app (see
  [permissions](permissions.md)).
- Force stop the app and reopen it to reconnect.

## Pairing code rejected

- Codes expire. Generate a fresh one in the dashboard.
- One code pairs one device. If it was already used, generate a new code.

## Messages not arriving

- Confirm the SIM can receive SMS normally (send a test text to it).
- Check the app still has SMS permission: **Settings > Apps > OTPocket
  Provider > Permissions**.
- Some manufacturers kill background apps aggressively (Xiaomi, Oppo, Vivo,
  Huawei). Look for "autostart" or "background activity" settings for the
  app and enable them.

## Still stuck

Open an [issue](../../issues) with your Android version, phone model and
what you see in the app.
