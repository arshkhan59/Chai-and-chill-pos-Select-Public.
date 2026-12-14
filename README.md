# Chai & Chill POS — Android starter v1.0

A native Android Kotlin + Jetpack Compose starter for a small restaurant/café POS.

## Included in this first build
- Premium dark theme with warm gold accent
- Local Room database (offline-first)
- Starter menu seeded on first launch
- Category filtering and tap-to-add cart
- Quantity controls and checkout
- Cash and UPI payment recording
- Sales history and today's sales total
- Add menu products from the app
- Basic stock count decrement after checkout

## Build
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect an Android device with USB debugging enabled, or start an emulator.
5. Select Run > Run 'app'.

To create an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitations — not production-ready yet
This is a functional starter, not a complete Loyverse replacement.
- No printer integration yet.
- No real UPI payment gateway; UPI is recorded as a payment method only.
- No cloud account, multi-device sync, or remote backup yet.
- No recipe/ingredient-level stock deduction; current stock is a simple item counter.
- No tax configuration, GST invoice compliance, refunds, void approvals, or shift closing yet.
- Stock is currently reduced after checkout but not blocked when insufficient.
- No authentication or role permissions yet.
- Test with sample transactions before using for real sales.

## Next development milestones
1. Add GST settings, tax-inclusive/exclusive pricing and compliant receipt fields.
2. Add recipe/BOM ingredient inventory, purchases, suppliers and wastage.
3. Add table service, takeaway/delivery, modifiers and kitchen tickets.
4. Add ESC/POS Bluetooth printing and kitchen printer/display support.
5. Add PIN login, cashier shifts, cash reconciliation and manager approvals.
6. Add secure cloud sync, backup, exports and multi-branch support.
