# Saint Toba — Abandoned Checkout Email: Activation Checklist

**Version:** V1  
**Target live date:** Fri 22 May 2026 (before AW26 PO)  
**Estimated time:** ~20 min  
**Prerequisite:** Shopify Admin access (Owner or Staff with Notifications permission)

---

## Step 1 — Verify Klaviyo Abandoned Cart is OFF (OT-8 retirement)

> **Do this first.** A live Klaviyo flow + a live Shopify notification = double-send.

1. Log in to **Klaviyo** → **Flows** (left sidebar).
2. Search or filter for any flow named "Abandoned Cart", "Abandoned Checkout", or "Browse Abandonment".
3. Confirm each relevant flow shows status **Draft** or **Manual** (not **Live**).
4. If any flow is **Live**: click the flow → top-right status toggle → set to **Draft** → Save.
5. **Pass criteria:** Zero abandoned-cart flows in Live status in Klaviyo.

---

## Step 2 — Open the Abandoned Checkout Notification in Shopify

1. In Shopify Admin, go to:  
   **Settings** → **Notifications** → scroll to section **"Customer notifications"** → **"Checkout"** → **"Abandoned checkout"**
2. Click **"Abandoned checkout"** to open the template editor.

---

## Step 3 — Paste the Email Subject

1. In the **Subject** field, clear the existing text.
2. Paste the recommended subject line:
   ```
   a gentle reminder
   ```
   *(Alternatives: "still here, if you want it" / "your cart, whenever you're ready" — see email template comments for A/B guidance.)*

---

## Step 4 — Paste the Email Body (Liquid template)

1. In the template editor, select the **HTML** tab (not Visual).
2. Select all existing content (`Ctrl+A` / `Cmd+A`) and delete it.
3. Open `shopify/email-abandoned-checkout.liquid` from this repo.
4. Copy the full file contents and paste into the HTML editor.
5. Click **"Preview"** to confirm the template renders (dummy data will show).

---

## Step 5 — Set the Sender Details

1. Scroll to **"From name"** → enter: `saint toba`  
2. Scroll to **"From address"** → confirm it shows your verified sending domain (e.g. `hello@sainttoba.com`).
3. **Reply-to address** → set to: `hello@sainttoba.com` (so "hit reply" in the footer works).
4. If sender domain is not verified, go to **Settings → Email** and complete domain verification before proceeding.

---

## Step 6 — Configure Send Timing (1-hour delay)

1. Still in **Settings → Notifications → Abandoned checkout**.
2. Locate the **"Send after"** field.
3. Set value to: **1 hour**.
4. *(Shopify's native flow handles the delay — no custom automation needed.)*

---

## Step 7 — Restrict Send Window 09:00–21:00 AEST

> **Default flag:** Shopify's native abandoned checkout notification does **not** support send-window restrictions natively. Two options:

**Option A (simple — recommended for V1):**  
Accept 24-hour sends for launch. Review open-rate data post-launch; add Klaviyo replacement flow (when OT-8 is fully retired and a new ESP is chosen) for window control.

**Option B (workaround — requires Shopify Flow app):**  
- Install **Shopify Flow** (free, from Shopify App Store).
- Create a Flow: Trigger = `Checkout Abandoned` → Condition = current time between 09:00–21:00 AEST (UTC+10/+11) → Action = send custom email.
- This replaces the native notification. Disable native notification in Step 9 if using this option.

*V1 default: proceed with Option A. Flag for post-launch iteration.*

---

## Step 8 — Set 7-Day Suppression Window

> **Default flag:** Shopify's native notification sends once per abandoned checkout, not once per 7 days per customer. For true 7-day suppression across multiple sessions, Shopify Flow or a marketing app is required.

**For V1:** The native notification naturally avoids exact-duplicate sends (same checkout). Cross-session deduplication in 7d window is a post-V1 enhancement.

---

## Step 9 — Save and Activate

1. Click **"Save"** in the template editor.
2. Confirm the notification status shows **"Enabled"** (toggle is blue/on).
3. If the notification was previously disabled, click the toggle to enable.

---

## Step 10 — Run a Test Cart (see test-plan.md for full procedure)

1. Open an incognito/private browser window.
2. Go to **sainttoba.com** → add any in-stock item to cart → proceed to checkout.
3. Enter a real email address you control (not a customer email) → fill shipping details → **do not place the order** → close the tab.
4. Wait **65 minutes**.
5. Check the inbox for the test email address.
6. **Pass criteria:**
   - Email arrives within 1h05m of abandonment.
   - Subject line reads "a gentle reminder".
   - Cart item(s) display correctly with image, title, variant, quantity, price.
   - "return to cart" CTA link resolves to the live checkout.
   - Reply-to resolves to `hello@sainttoba.com`.
   - Renders correctly on mobile (test via Gmail app or Litmus).
7. If test fails: see `test-plan.md` for debug steps.

---

## Defaults & Flags Summary

| Item | V1 Default | Post-launch Action |
|------|-----------|-------------------|
| Send window (09–21 AEST) | 24h sends accepted | Add Flow-based restriction |
| 7-day cross-session suppression | Single-checkout dedup only | Add Shopify Flow or ESP rule |
| A/B subject line test | Single subject (B recommended) | Use Shopify Email A/B or ESP |
| Klaviyo abandoned cart | Confirm Draft/Off (Step 1) | Fully retire OT-8 flows post-AW26 |
