# Velcrypt 1.0: App Store submission

This is the checklist and the copy-paste answers for App Store Connect. Metadata per locale is in the other files in this folder. Run `node ios/scripts/count-metadata.mjs` after editing any of them.

## Version 1.2 (RevenueCat)

1.2 adds RevenueCat. Before submitting it, also check these:

- [ ] RevenueCat is set up as described in `ios/docs/REVENUECAT.md`, and the real `appl_` key is in `project.yml`.
- [ ] A sandbox purchase and Restore Purchases work in TestFlight, and the purchase shows up in RevenueCat → Customers.
- [ ] **App Privacy** is changed to "Purchases → Purchase History" and "Usage Data → Advertising Data" (see below). This is the one App Store Connect setting that changes.
- [ ] RevenueCat → the app → **Apple Ads** integration is set up, so the AdServices token the app sends is turned into campaign data.
- [ ] Every published RevenueCat paywall shows prices, renewal terms, Restore Purchases, Terms and Privacy.
- [ ] Before merging the website branch, change the privacy policy's effective date (now 23 November 2026) to the day 1.2 is released, in all 11 languages (`website/src/content/pages/*/` privacy page, plus `dateModified`).
- [ ] On release day, merge the `website/revenuecat-privacy` branch to `main`, so the website's privacy policy matches the app.

## Checklist

- [ ] **Paid Apps Agreement** is *Active* (Business → Agreements). Bank and tax were submitted on 2026-10-22.
- [ ] **In-app purchases** each have a price, an English (U.S.) localization and a **review screenshot of the paywall**. Status should be *Ready to Submit*.
  - `com.velcrypt.app.premium.yearly` costs $19.99/year and has a free 3-day introductory offer.
  - `com.velcrypt.app.premium.weekly` costs $1.99/week.
  - `com.velcrypt.app.premium.lifetime` costs $39.99 and is non-consumable.
- [ ] **Subscription group** "Velcrypt Premium" has an English (U.S.) display name. The order is level 1 yearly, level 2 weekly.
- [ ] **App version 1.0.0** has been created (Distribution → iOS App → "+" or the version shown). It must match `MARKETING_VERSION` in `project.yml`.
- [ ] **Build** is selected: a TestFlight build with version 1.0.0.
- [ ] **Metadata** has been pasted for every locale: name, subtitle, keywords, promotional text, description and What's New.
- [ ] **Screenshots** are uploaded for "iPhone with Dynamic Island (medium display)", 6.1"/6.3": 1206 × 2622 or 1179 × 2556, RGB PNG without alpha. Up to 10, the first 3 matter most. In-app purchase review screenshots use the same size.
- [ ] **URLs** are filled in (see below).
- [ ] **App Privacy** is answered (see below).
- [ ] **Age rating** questionnaire is answered (see below).
- [ ] **Price** is *Free* (the app itself; Premium is sold in-app).
- [ ] **In-App Purchases and Subscriptions** are added to the version (the section on the version page). The first subscription group must ship with an app version.
- [ ] **App Review Information** has the notes below, a contact name, phone and email. *Sign-in required* is off.
- [ ] **Release:** choose manual release for the first version, so we decide the moment it goes live.

## URLs

| Field | Value |
|---|---|
| Support URL | `https://velcrypt.app/support/` |
| Marketing URL | `https://velcrypt.app/` |
| Privacy Policy URL | `https://velcrypt.app/privacy/` |
| Terms of Use (EULA) | Use Apple's standard EULA in App Store Connect. The description also links `https://velcrypt.app/terms/`. |
| Copyright | `2026 Swedish Treats AB` |

## App Privacy ("nutrition label")

From version 1.2, Velcrypt includes the RevenueCat SDK for purchases, paywalls and A/B tests. RevenueCat counts as a third-party partner, so the label is no longer "Data Not Collected". Update it **before** submitting 1.2 (the label applies to the app, not to one version, so change it on the day 1.2 is submitted).

App Store Connect → App Privacy → Edit:

1. **Do you or your third-party partners collect data from this app?** Choose **Yes, we collect data from this app**.
2. Tick **Purchases → Purchase History** and **Usage Data → Advertising Data**. Leave everything else unticked: Velcrypt sets no custom user ID, turns off RevenueCat's automatic device identifier collection, never reads the IDFA and shows no ads.
3. **Purchase History → how is it used?** Tick **Analytics** and **App Functionality**.
4. **Advertising Data → how is it used?** Tick **Analytics** only. This is Apple Ads attribution: the app sends Apple's AdServices token to RevenueCat, which asks Apple which Apple Ads campaign (if any) led to the install. RevenueCat's docs don't say which label type this needs; declaring it is the cautious, truthful choice.
5. **Is it linked to the user's identity?** Choose **No** for both. Velcrypt uses RevenueCat's anonymous app user IDs and has no account.
6. **Is it used for tracking?** Choose **No** for both. The standard AdServices token needs no ATT permission and contains no IDFA.
7. Publish. The App Store then shows **Data Not Linked to You: Purchases, Usage Data**.

What stays true:
- Velcrypt has no account, no server of its own, no analytics SDK and no ads SDK. Vault content never leaves the device, and the vault works fully offline.
- The only network traffic is for purchases: Apple's App Store and RevenueCat (purchase history, an anonymous app user ID, and technical request data such as app version, locale and IP address).
- Backups are files the user saves wherever they choose. Velcrypt never receives them.
- Crash reports and TestFlight feedback are Apple's opt-in services and are not collected by the developer.

RevenueCat's guidance: <https://www.revenuecat.com/docs/platform-resources/apple-platform-resources/apple-app-privacy>.

Privacy Policy URL: `https://velcrypt.app/privacy/`. The policy that mentions RevenueCat is on the branch `website/revenuecat-privacy`. Merge it to `main` (which deploys the site) on the day 1.2 is released.

## Age rating

Answer **None** or **No** to every content question: violence, sexual content, profanity, drugs, gambling, horror, medical, mature themes, contests, unrestricted web access, user-generated content shared with others, messaging and chat, advertising. Velcrypt stores the user's own files privately and shows no third-party content. The expected rating is **4+**.

## Export compliance

`ITSAppUsesNonExemptEncryption` is set to `false` in Info.plist, so App Store Connect does not ask. Velcrypt uses only encryption provided by iOS (CryptoKit and CommonCrypto). It uses it solely to protect the user's own data on the device, which falls under the exemption for that purpose. If App Store Connect still asks, answer that the app uses encryption, but only exempt encryption.

## App Review notes (paste into "Notes")

```
Velcrypt is a private photo vault with no account and no login.

HOW TO GET IN
On first launch, a three-step introduction explains how Velcrypt works. Then you draw an unlock pattern on a 5×5 grid of dots (at least 6 dots, drag your finger across them) and draw it again to confirm. That pattern opens your first vault. There is no PIN. Face ID is optional and off by default (see below). "How Velcrypt Works" (the "?" button in the vault, or the link on the lock screen) shows the introduction again.

IMPORTANT DESIGN NOTE
Every different pattern opens its own separate vault. Drawing a pattern the app hasn't seen before does NOT show an error; it opens an empty vault on purpose, so nobody can tell whether other vaults exist (plausible deniability). To return to your first vault, lock the app (lock icon) and draw your original pattern again.

WHAT TO TRY
• "+" adds photos and videos (Photos picker), files (Files), camera captures or a secure note. Items are stored AES-256 encrypted on the device.
• Settings (gear icon) → Backup creates an encrypted .velcrypt file protected by a password, and can restore it.
• Settings → App Icon offers alternate icons (Premium).
• Settings → Face ID (free, off by default): turn it on for the open vault and give it a name. After locking, the lock screen shows "Unlock with Face ID". After Face ID you choose from the vaults you turned it on for. Vaults without Face ID are never listed, and the pattern keeps working for every vault.

PREMIUM (IN-APP PURCHASES)
The free version allows one vault with up to 50 items. Only a vault that holds at least one item counts, so an empty vault never uses up the free vault. Velcrypt Premium (weekly or yearly subscription with a 3-day free trial on yearly, or a lifetime purchase) unlocks unlimited items, more vaults, the duress pattern and alternate app icons.
The paywall appears: once, the first time you open a vault that already holds items (not right after onboarding); from Settings → "Upgrade to Premium"; when adding a 51st item; when adding to a second vault while another vault already holds items (draw a new pattern, then tap "+"); when setting up a duress pattern; and when choosing an alternate icon. "Restore Purchases" is on the paywall.

DURESS PATTERN (PREMIUM, OPTIONAL, USER-INITIATED)
A safety feature for people who are forced to unlock their phone, for example by an abusive partner. The user sets up a separate duress pattern inside a decoy vault. Drawing it on the lock screen opens that decoy vault and permanently deletes every other vault on the device, with no visible sign. It never runs unless the user has set it up and then draws that exact pattern. Setup requires drawing it twice and confirming a warning that names the deletion. For safety, the app never shows whether a duress pattern is set.
To test (needs Premium; the sandbox purchase is free):
1. Draw pattern A and add a photo (your "real" vault). Lock the app.
2. Draw a different pattern B and add a photo (the decoy). Settings → Duress Pattern → Set Up Duress Pattern, draw pattern C twice, tap "Turn On". Lock the app.
3. Draw pattern C: the decoy vault (B) opens. Lock and draw pattern A: it now opens an empty vault, because vault A was deleted.
Turning it off: Settings → Duress Pattern → Turn Off, then draw the duress pattern.

DELETING ORIGINALS FROM PHOTOS (OPTIONAL, USER-INITIATED)
Importing makes an encrypted copy; it never removes anything by itself. After an import from the Photos picker, the app asks whether the user also wants to remove the originals. Only if the user taps "Delete Originals" does the app request Photos access and call PHAssetChangeRequest.deleteAssets for exactly the items the user just picked. iOS then shows its own system confirmation, and the items go to Recently Deleted for 30 days. The user can turn the offer off in Settings → Import.

PAYWALL
The paywall's design may be served by RevenueCat (our in-app purchase provider) and can differ between users, because we test paywall variants. Every variant offers the same three products, shows the price and renewal terms, and has "Restore Purchases", Terms and Privacy links. If RevenueCat can't be reached, the app shows its built-in paywall.

The app has no account. Vault content never leaves the device. The only network requests are for in-app purchases (App Store and RevenueCat).
```

> Apple has rejected at least one competitor under Guideline 2.5.1 for deleting originals after import ("decoy functionality to hide user's photos"). If we are rejected for this, reply that the deletion is user-initiated, confirmed twice (by the app and by iOS) and recoverable from Recently Deleted. If Apple still insists, ship without the deletion step and show a hint to delete the originals in Photos instead.

## Screenshots plan (6.9", up to 10)

1. "Hide photos behind a pattern" shows the lock screen with a pattern being drawn.
2. "Every pattern opens its own vault" shows the vault home.
3. "AES-256 encrypted on your iPhone" shows the security card or the photo grid.
4. "Notes, documents and camera" shows a note, the documents grid and the camera.
5. "Encrypted backup to a new iPhone" shows the backup screen.
6. "Disguise the app" shows the alternate icons.

Use a demo vault with stock-style images: no real personal photos, and nothing that looks like a real ID.
