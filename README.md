EcoShelf ("the app", "we", "our") is a local-first pantry tracker that helps you reduce food waste. This policy describes what data the app handles, what leaves your device, and what does not.

## 1. Data we store on your device
The following data is created and stored **only on your device**, in the app's private database:

- Food item names you enter or scan
- Barcodes you scan
- Categories, expiry dates, purchase dates, prices, quantities
- Whether items were marked as consumed or wasted
- Your in-app preferences (theme, notification time, currency symbol)

We do **not** transmit this data to our servers (we don't operate any servers for this app), and we do **not** sell or share it with anyone.

## 2. Camera
The app uses your camera **only** while the Scan screen is open. Camera frames are processed locally on your device using Google ML Kit's bundled barcode-scanning model. Frames are **never** stored as photos, transmitted off the device, or shared with third parties.

## 3. Open Food Facts (product lookup)
When you scan a barcode, the app sends **only the decoded barcode number** to the public Open Food Facts API at `https://world.openfoodfacts.org` to fetch the product name, category, quantity, and a thumbnail image URL. No personal data, no camera images, and no information about your pantry is sent in this request.

Open Food Facts is an open, community-operated food database operated by the non-profit Open Food Facts association. Their privacy policy is available at `https://world.openfoodfacts.org/privacy`.

When a product thumbnail is available, the image itself is loaded over HTTPS from `images.openfoodfacts.org` as you browse scanned products.

## 4. Notifications
With your consent, the app posts local notifications about items expiring soon. These notifications are generated and displayed entirely on your device.

## 5. Advertising
The app displays banner advertisements provided by **Google AdMob**, operated by Google LLC.

To serve ads, AdMob may collect:
- Your device's Advertising ID (resettable in Android Settings → Privacy → Ads)
- Approximate, IP-based location
- Device and ad-interaction information

Google's handling of this data is described in the **Google Privacy Policy** (https://policies.google.com/privacy) and the **AdMob & AdSense Privacy Policy**.

For users in the EU, UK, and Switzerland, the app shows a Google-provided consent dialog (UMP) on first launch where you can:
- Accept personalized ads, OR
- Decline (you will see only contextual, non-personalized ads), OR
- Manage individual partner consents.

You can change your choice at any time from **Settings → Privacy choices**.

For users in the US, you can opt out of the sale/sharing of personal information via the same Settings option (CCPA).

## 6. Children
EcoShelf is not directed to children under 13 (or the equivalent minimum age in your jurisdiction). We do not knowingly collect data from children.

## 7. Your controls
- **Delete all data:** Settings → "Delete all data" wipes the local database.
- **Uninstall:** removing the app from your device deletes all local data.
- **Reset Advertising ID:** Android Settings → Privacy → Ads.
- **Withdraw ad consent:** Settings → Privacy choices.

## 8. Data export
You can export your pantry data to a CSV file at any time from Settings. The file is written to your device's `Downloads/EcoShelf/` folder via the Android MediaStore. The file is created on your device and is **not** transmitted anywhere — sharing it is entirely up to you.

## 9. Security
Data is stored in the app's private storage area, isolated from other apps by the Android operating system. All network requests (Open Food Facts, AdMob) are made over HTTPS.

## 10. Changes to this policy
If we materially change this policy we will update the "Last updated" date and notify you in-app at the next launch.

## 11. Contact
For privacy questions or data requests:
- Email: mano-ocs@live.fr


