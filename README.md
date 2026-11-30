# Get My Scrap — standalone deployable copy

A standalone, client-side copy of the Get My Scrap full app, prepared so it can be
hosted live and then wrapped in an APK. The original Muse artifact
(`scrapuncle-clone`, fullstack) is **unchanged** — this is a separate copy in
`workspace/get-my-scrap-deploy/`.

## What is in here (verified)

- `index.html` (43 KB) — the whole app, no build step, no external dependencies.
  Screens: Welcome, Login (demo OTP **1234**), Create Your Profile, Home,
  Scrap Rates + live estimator, 3-step Booking, My Pickups, Track Pickup,
  About, Blog, Contact, Terms, Privacy Policy (8 sections), Admin Panel.
- `assets/` (944 KB) — real photos reused from the exported website file:
  `logo.jpg` (green-cap / moustache logo), `truck.webp` (pickup truck),
  `newspaper.jpg`, `clothes.jpg`, `ac.jpg`, `bike.jpg`.
- `server.js` + `package.json` — Node-only static server (no dependencies)
  for Railway. `railway.json` (Nixpacks, `node server.js`).
- `vercel.json` — static deploy for Vercel.

Verified locally: `node --check` on the inline script passes; `node server.js`
serves `index.html` (200), `assets/logo.jpg` (200) and `assets/truck.webp`
(200); every `onclick` handler refers to a defined function; all 14 screens,
`1234`, `9389842723`, `39,170 kg`, Newspaper and Window AC are present in the file.

## Behaviour (same decisions as the original, as far as a client-side copy can)

- White background, green accent, black buttons, Popular Rates 2 large cards
  per row (132 px photo area, white background, 2 px border), prices fully visible.
- No floating WhatsApp button, no Download Now, no `4.6 | 1.3M Users` badge,
  no FREE GIFT section. Footer menu below FAQ, vertical menus, 24/7 Support
  (WhatsApp) after Terms. Recycled counter **39,170 kg**.
- WhatsApp bookings to **9389842723** (`wa.me/919389842723`): confirming a
  booking saves it, then opens WhatsApp with the full message (Pickup ID,
  items × rate, estimated total/weight, name, mobile, full address + pincode,
  date, slot, payment method).
- Bookings are stored in `localStorage` and filtered by the logged-in mobile
  number — a customer sees only their own bookings in My Pickups / Track Pickup.
- Admin Panel is shown only when logged in with **9389842723**; direct opening
  with any other number is refused. Sections: Dashboard, Bookings (status
  Scheduled → Executive Assigned → On the Way → Completed, assign executive
  name + mobile, cancel, send on WhatsApp), Rates (edit, applies immediately),
  Customers, Blog (add/delete, appears on the Blog screen), Google Tag
  (GTM-XXXXXXX / G-XXXXXXX / full Google tag script; invalid input rejected).
  Note: there is **no separate admin password** in this copy — access is gated
  by the admin mobile number only. The original app's admin password is not
  recorded anywhere in the workspace, so it could not be copied.
- Demo OTP is **1234**, shown on screen; no real SMS is sent.

## Differences from the original (honest limits)

1. **Storage is per-device `localStorage`, not a server database.** Bookings,
   rate edits and blog posts made on one phone do not appear on another phone,
   and the Admin Panel on one device sees only bookings made on that device.
   A shared backend would be needed for true multi-device bookings.
2. **Rates list is 10 items, not 37.** Only rates verified from workspace
   sources are included: Newspaper ₹11/kg, Office Paper ₹11/kg, Books ₹11/kg,
   Cardboard ₹5/kg, Clothes ₹4/kg, Plastic ₹8/kg, Iron ₹25/kg, Steel ₹42/kg,
   Window AC ₹7,100/pc, Bike ₹2,500/pc. The original 37-item list was not
   available in the workspace (artifact source was not read). The Admin Panel
   can edit these rates; adding the remaining 27 items needs their verified
   prices.
3. **No server OTP / sessions.** Login is demo OTP 1234 only.
4. The guarantee banner is a styled text banner (100% Weighing Accuracy),
   not the user-supplied banner image, which was not in the workspace files
   checked (only the exported website file was reused).

## Deploy — exact next steps (not done yet; no accounts created)

Prerequisite accounts already exist (from the parent agent's session):
GitHub user `ruksharmkg` (email `ruksharmkg@gmail.com`), Vercel team
`getmyscrap` (Hobby), Railway signed in as `ruksharmkg@gmail.com`
(Trial, 30 days / $5 credits at last check).

### Option A — Vercel (fastest, static)
1. Create a GitHub repo named `get-my-scrap` under `ruksharmkg` and push
   this whole folder (`index.html`, `assets/`, `vercel.json`).
2. In Vercel (team `getmyscrap`): New Project → Import the repo → Deploy.
   Expected live URL: `https://get-my-scrap.vercel.app` (or a
   `getmyscrap`-prefixed variant Vercel assigns).
3. Open the URL on a phone and test: login with any 10-digit number + OTP
   1234, book a pickup, check My Pickups.

### Option B — Railway (Node server)
1. Push the same folder to the same GitHub repo (include `server.js`,
   `package.json`, `railway.json`).
2. In Railway: New Project → GitHub Repository → select `ruksharmkg/get-my-scrap`
   → Deploy. Railway assigns a public domain (e.g. `*.up.railway.app`).
3. Test the same flows as above. Note the Trial expires in 30 days or when
   the $5 credits run out; Hobby upgrade is needed after that.

## APK from the live URL (feasible — yes, with the limits above)

Once either deploy gives a live HTTPS URL, rebuild the existing APK project
(`workspace/apk-build/get-my-scrap-android/`):
1. Set `APP_URL` in
   `app/src/main/java/com/getmyscrap/app/MainActivity.java` to that live URL
   (currently `https://getmyscrap.vercel.app` — the *website* version, which
   the user rejected; replace it with the new deploy URL).
2. Run `./build-apk-manual.sh`, verify with `apksigner verify`,
   `zipalign -c 4` and `aapt2 dump badging` (package `com.getmyscrap.app`,
   version 1.0), and confirm the new URL is in `classes.dex`.
3. The APK is debug-signed; a real release keystore is still needed before
   any Play Store submission, and it has not been install-tested on a device.

## Original app

Unchanged. Artifact slug `scrapuncle-clone` was not edited, and no artifact
source was read for this copy.
