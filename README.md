# PayPal Smart Buttons for Vvveb

A [Vvveb CMS](https://www.vvveb.com) payment plugin that adds PayPal's Smart Buttons (PayPal, Pay Later and
debit/credit card) to the checkout, using the PayPal JavaScript SDK and the Orders REST API v2.

Card details are entered in PayPal's own hosted fields, never on your site, which keeps the checkout within
PCI DSS SAQ A. The PayPal order is created on the server from the cart total (the browser never sends an
amount), and the payment is verified and captured on the server before the Vvveb order is placed.

## Features

- PayPal, Pay Later and card buttons on the checkout page, only shown when the plugin is configured.
- Several PayPal profiles, each limited to a Geo Region (region group), with an "All Regions" fallback.
  The buttons switch profile when the shopper changes their address.
- Sandbox and Live credentials per profile, stored encrypted with the site's app key.
- Currency per profile (GBP, USD or EUR), payment status on success, sort order, checkout name and message.
- Full and partial refunds from the admin order page.
- Hidden for subscription carts (PayPal Smart Buttons can't bill repeat payments).
- Debug mode per profile: extra detail in the browser console and checkout error messages
  (full errors always go to the PHP error log).

## Settings

**Plugins › PayPal Smart Buttons › Settings**, with one sandbox profile (example values). Each profile has its
own tab; the checkout security policy setting at the bottom applies to all profiles.

![PayPal Smart Buttons settings: profile tab with environment, client ID and secret, currency, region and debug mode, and the checkout security policy setting](docs/screenshots/settings.png)

## Requirements

- Vvveb 1.0.9.0 or later, PHP 8 with cURL.
- Front end: tested with the Landing theme (Oct 2026). Optional: Ezyweb's CSP Manager plugin.
- A PayPal Business account and a REST app (Client ID and Secret) from the
  [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/applications).

## Installation

1. Download `paypal-smart-buttons.zip` from the [latest release](../../releases/latest).
2. In the Vvveb admin go to **Plugins › Add new**, upload the zip and activate **PayPal Smart Buttons Checkout**.
3. Open the plugin's **Settings**, enter your Sandbox (or Live) Client ID and Secret, choose the environment
   and click **Save settings**.

Manual install: copy the files to `plugins/paypal-smart-buttons/` and the `public/` folder to
`public/plugins/paypal-smart-buttons/`, then activate the plugin. The folder must be named
`paypal-smart-buttons` (the plugin's slug).

## Content Security Policy

The checkout page can carry a Content Security Policy that only allows your site's scripts and PayPal's,
which protects the payment page from injected scripts. The plugin's own policy allows PayPal's hosts and
its one inline config script (by a per-request nonce), and its checkout script has a Subresource
Integrity hash.

**Settings › All profiles › Checkout security policy:**

| Setting | What happens |
|---|---|
| **Automatic** (default) | Sent only when Ezyweb's [CSP Manager](https://ezyweb.uk) plugin (`csp-manager`) is active. CSP Manager merges it into its own policy and applies its report-only or enforce mode. Without CSP Manager, no policy is sent and the theme's checkout works as usual. |
| **Always send** | Sent on every checkout, with or without CSP Manager. |
| **Never send** | Not sent. If CSP Manager is enforcing, its checkout policy then lacks PayPal's hosts and blocks the buttons (the settings page warns about this). |

A strict policy also blocks the theme's inline checkout code: on the stock Landing theme the Region list (and
with it the shipping recalculation when the country changes), "ship to a different address", and the login,
register and password toggles. A small compatibility script, `checkout-compat.js`, does the same work from an
allowed file. It is added only when that code is really blocked:

- **CSP Manager active:** CSP Manager adds it (it reads the final enforced policy, so only in enforce mode), and
  this plugin doesn't.
- **No CSP Manager, policy set to Always send:** this plugin adds it.

The script only acts on inline handlers that are still in the page, so themes that already moved them out are
unaffected, and it runs once per page even if two copies load. CSP Manager's "strip inline handlers" option
removes those handlers from the page, so with stock Landing leave that option off.

The plugin adds three routes: `/paypal-smart-create`, `/paypal-smart-capture` and `/paypal-smart-resolve`.

## Version history

- **0.7** (2026-12-18): current release. The customer's name is saved in the order's billing and shipping addresses (it was empty in order emails and the admin when the theme asks for the name once).
- **0.6** (2026-12-07): Fixes blank customer name, total and addresses in the order
  confirmation email when the shop's order number format has leading zeros (e.g. `004816`), and the
  "Email message required!" error from the new order notification.
- **0.5** (2026-11-23): tested with Vvveb 1.0.9.0 and the Oct 2026 Landing theme. Earlier versions were
  development releases.


## Licence

Copyright (C) 2026 Ezyweb.uk. Released under the GNU Affero General Public License v3 or later
(see LICENSE). Built for Vvveb CMS by Ziadin Givan, which is also AGPLv3. The settings page is based on
Vvveb's bundled payment plugin, Copyright (C) 2022 Ziadin Givan.
