# Saint Toba — Abandoned Checkout Email: Test Plan

**Version:** V1  
**Test window:** Before AW26 PO live (Fri 22 May 2026)  
**Tester:** Human (requires Shopify Admin access + real email inboxes)  
**Estimated time:** ~2.5 hours (mostly waiting for 1h delay × 3 scenarios)

---

## Environment

| Setting | Value |
|---------|-------|
| Store URL | sainttoba.com |
| Template | `shopify/email-abandoned-checkout.liquid` |
| Subject (recommended) | "a gentle reminder" |
| Send delay | 1 hour after abandonment |
| Reply-to | hello@sainttoba.com |
| Klaviyo flows | All abandoned-cart flows in Draft/Off (pre-confirmed in Step 1 of checklist) |

---

## Test Scenario 1 — Logged-In Customer

**Goal:** Verify email fires and personalises correctly for a known customer.

**Steps:**

1. Log in to sainttoba.com using a real customer account (use a test account — not a real buyer).
2. Add 1–2 items to cart.
3. Proceed to checkout — the customer's email should auto-populate.
4. Fill shipping address. **Do not click "Complete order."**
5. Close the browser tab.
6. Note the exact abandonment time.
7. Wait 65 minutes.

**Check inbox for the customer's email address:**

| Check | Pass Criteria |
|-------|--------------|
| Delivery time | Email arrives within 1h05m of step 5 |
| Subject line | "a gentle reminder" |
| Greeting | Customer first name appears, lowercased (e.g. "irvan,") |
| Cart items | All abandoned items show: image, title, variant, qty, price |
| Subtotal | Correct subtotal displayed |
| CTA link | "return to cart" resolves to live checkout, items still present |
| Sender name | "saint toba" |
| Reply-to | Replying opens compose to hello@sainttoba.com |
| Footer email | Customer email shown in footer |
| Unsubscribe | Link renders and resolves |

---

## Test Scenario 2 — Guest Checkout (No Account)

**Goal:** Verify email fires for guest (no account) and renders without personalisation fallbacks failing.

**Steps:**

1. Open a **new incognito/private** browser window.
2. Go to sainttoba.com — do not log in.
3. Add 1 item to cart → proceed to checkout.
4. Enter a **real email address you control** (use a catch-all or test alias).
5. Enter a valid first name + shipping address.
6. **Do not click "Complete order."**
7. Close the tab. Note abandonment time.
8. Wait 65 minutes.

**Check inbox:**

| Check | Pass Criteria |
|-------|--------------|
| Delivery time | Email arrives within 1h05m |
| Subject line | "a gentle reminder" |
| Greeting | Guest first name appears lowercased, OR greeting block absent gracefully (no error text, no "nil,") |
| Cart item | Correct item, variant, qty, price |
| CTA | "return to cart" resolves and restores the guest cart |
| No double-send | Only 1 email received (Klaviyo confirmed off in checklist step 1) |
| Mobile render | Forward email to yourself; open in Gmail/Apple Mail on a phone — layout not broken, CTA tappable |

---

## Test Scenario 3 — Mobile Cart Abandonment

**Goal:** Verify end-to-end on a real mobile device (or browser DevTools mobile simulation as fallback).

**Steps:**

1. On a **real iOS or Android device** (or Chrome DevTools → Toggle Device Toolbar → iPhone 14 viewport):
2. Go to sainttoba.com → add 1 item → go to checkout.
3. Enter a real email + name + shipping address.
4. **Do not complete order.** Close or navigate away.
5. Note abandonment time.
6. Wait 65 minutes.
7. Open the received email on the **same mobile device** in the native mail app.

**Check:**

| Check | Pass Criteria |
|-------|--------------|
| Delivery time | Email arrives within 1h05m |
| Mobile layout | Single column, no horizontal scroll, text readable at 14px |
| Product image | Hidden gracefully on narrow screens (no broken layout) |
| CTA button | Full-width on mobile, minimum 44px tap target |
| CTA link | Tapping opens checkout in mobile browser with cart restored |
| Sender name | Displays as "saint toba" in mobile inbox list |

---

## Failure Triage

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Email not received after 1h15m | Notification not Enabled in Shopify | Re-check Step 9 of activation checklist |
| Double email received | Klaviyo flow still Live | Re-run checklist Step 1 |
| Subject shows template code | Liquid syntax error in subject field | Re-paste plain text subject only |
| Cart items blank | Template pasted in Visual mode (not HTML) | Repaste in HTML tab |
| "return to cart" link broken | checkout.abandoned_checkout_url not resolving | Confirm Shopify notification type is "Abandoned checkout" (not a custom notification) |
| First name shows "nil" | Billing address not captured before abandonment | Conditional in template should suppress — check Liquid `if` block |
| Email in spam | Sender domain not verified | Complete domain authentication in Settings → Email |

---

## Sign-Off

All 3 scenarios must pass before OT-7 is marked complete.

| Scenario | Tester | Date | Pass / Fail | Notes |
|----------|--------|------|-------------|-------|
| 1 — Logged-in customer | | | | |
| 2 — Guest checkout | | | | |
| 3 — Mobile cart | | | | |
