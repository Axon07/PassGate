# Changelog

## Unreleased

**Fixed**
- A device removed from an account (or whose pass ended) could keep using connections it already had open, which on a phone can look like it still has internet. OpenWrt's `setup.sh` now installs `conntrack` so those connections are cut at once, and *Settings → Test* warns if it's missing. Removing a device also ends any leftover checkout minutes.
- *Log out* on the guest account page didn't work on a device that was online: the sign-in page signed it straight back in. The device now stays online but logged out until the guest logs in again.
- *Settings → Test* failed on Stripe with "'get' is a dict method" (newer Stripe library). The tests now use the library's real objects so this kind of mistake is caught.
- Phones (Android especially) could close the "Sign in to network" window as soon as checkout started, so the Stripe page never appeared. New, recommended **checkout list** on the router (`checkout_clients`): paying devices get HTTPS only, so the phone stays in sign-in mode until payment is done. OpenWrt: run `setup.sh` again; OPNsense: one alias and one rule (guide, section 5). Then set *Settings → Checkout list on the router*.
- A device the router lists under more than one IP (for example a laptop whose old DHCP lease is still in the router's table) could be let out on the wrong IP, so it never reached Stripe. All of a device's IPs are now let through.
- If the router doesn't actually let a paying device out, the guest now gets a clear message instead of a Stripe page that can't load, the attempt doesn't count against their daily limit, and the dashboard warns you.

**New**
- **Reset checkout attempts.** *Guests → Checkout attempts* lists devices that started paying in the last 24 hours, marks blocked ones, and resets them with one click (or by MAC). The guest's "too many attempts" message shows their device's MAC to tell you.
- **Delete an account** from the guest page, for mistyped or test accounts (type the email to confirm). Accounts that have paid through Stripe are kept for your records; block those instead.
- *Settings → Test* now checks that PassGate can add and remove router entries, not just read them.
- **Your logo.** Upload a logo in *Settings → Logo* (PNG, JPEG, WebP or GIF, up to 2 MB). It replaces the network name at the top of the guest sign-in pages (centred), the admin pages (top left) and printed vouchers. Without a logo, the name is shown as before.
- **Vouchers.** Make batches of printable codes for access you hand out yourself (comps, campsite bookings, pre-paid cards). Each batch sets how long a code lasts from first use, how many devices it covers, an optional use-by date, speed tier and a note for the printed card. Guests enter codes in the same sign-in box as join codes (now *Have a voucher or a join code?*), with no account or card. The new *Vouchers* admin page has a printable sheet, CSV export, per-code status, and cancel or delete.

## v0.3.0

**New**
- **OpenWrt support.** PassGate can now control an OpenWrt router (22.03 or newer) as well as OPNsense. One script on the router (`openwrt/setup.sh`) adds the allow-list, firewall rules and a login that can only change that list. Choose *Router: OpenWrt* in Settings. Guide: `docs/openwrt-setup.md`.
- **Free basic tier.** Offer a slow, always-available connection with one tap and no account (optionally limited to some minutes per device per day), with the paid plans as the upgrade. Free devices also go in a `free_clients` router list that the router slows down: OpenWrt's setup script creates the limit (default 2 Mbit/s down, 1 up); for OPNsense the guide shows two shaper rules. The *Promotions* admin page is now *Free Wi-Fi* and holds both.
- Settings only show the connection fields for the router you picked.

**Upgrading:** pull the new image and recreate the container; the database updates itself. Nothing changes for existing OPNsense setups. To use the free tier on OPNsense, add the `free_clients` alias and two shaper rules first (network guide, section 8).

## v0.2.0

**New**
- **Built-in HTTPS.** Free Let's Encrypt certificates via DNS challenge (Cloudflare in one field, or any of 150+ providers), renewed automatically with no restart. Works behind CGNAT since nothing needs to be reachable from the internet. Or upload your own certificate files. Plain-HTTP visits are redirected to HTTPS and login cookies are marked Secure. New admin page: *HTTPS*.
- **Free-access promotions.** Schedule a free period (e.g. a long weekend): the sign-in page shows your message and a one-tap *Connect free* button (no account or card), with the paid plans underneath. Afterwards, those devices see your thank-you note. New admin page: *Promotions*.

**Upgrading:** pull the new image and recreate the container; the database updates itself. If you want HTTPS, also allow guests to reach port 443 on the portal (network guide, section 5) and see section 10.

## v0.1.0 — first public release

PassGate is a self-hosted captive portal that sells Wi-Fi access through Stripe.

**Selling access**
- Plans you define: hours, days, "until end of season", or recurring subscriptions that stop billing at season end
- One-time passes stack: extra time starts when the current pass ends
- Extra device slots at checkout or later, prorated for the time left, with optional per-slot discounts
- Works without Stripe webhooks (polls Stripe), so it runs behind CGNAT with no open ports

**Guests and devices**
- Email accounts with a per-plan device limit; guests add and swap their own devices
- Join codes so family members' devices can use a pass without the account password
- Add TVs and consoles by MAC address
- Access follows devices across IP changes

**For the owner**
- First-run setup wizard and browser-based admin: plans, guests, comp passes, password resets, blocking, activity log
- Per-guest device limits, swap cooldown, always-online MAC list
- Optional speed tiers per plan through OPNsense's traffic shaper

**Platform**
- OPNsense driver (firewall aliases via the API); dry-run mode for trying it out
- Single Python process + SQLite; multi-arch Docker image (amd64, arm64) on GHCR; Unraid template
