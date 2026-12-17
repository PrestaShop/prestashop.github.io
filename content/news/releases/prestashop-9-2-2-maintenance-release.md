---
layout: post
title:  PrestaShop 9.2.2 is available
subtitle: "One critical security fix, faster pages, a more resilient core and nearly two hundred community-driven improvements for the 9.2 branch."
date: 2026-12-17
authors: [ PrestaShop ]
icon: icon-leaf
image: /assets/images/2026/12/9.2.2_1534x434.png
opengraph_image: /assets/images/2026/12/9.2.2_1200x728.png
twitter_image: /assets/images/2026/12/9.2.2_1024x512.png
tags:
- version
- patch
- releases
- security
- "9.2"
- "9.2.x"
---

PrestaShop 9.2.2 is now available. This is the first regular maintenance release for the 9.2 branch, and it includes **one critical security fix**, [announced earlier this week]({{< relref "/news/releases/prestashop-9-2-2-upcoming-security-release" >}}). It also brings nearly two hundred merged pull requests: bug fixes, performance improvements and updated dependencies, several of which fix published security advisories. Updating as soon as possible is strongly recommended.

![PrestaShop 9.2.2 is available!](/assets/images/2026/12/9.2.2_1534x434.png)

---

{{< cta "#download-prestashop-922" >}}Download & upgrade instructions{{< /cta >}}

{{< toc >}}

## Security fixes

* **Symfony profiler reachable without authentication in debug mode, exposing the shop files and secrets** (Severity: Critical 9.8/10, CWE-306, CWE-489)
  * Identifier: [GHSA-cw6r-fp2q-93mx](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-cw6r-fp2q-93mx)
  * **Affects only shops with debug mode enabled**, on every PrestaShop 9 version before 9.2.2.
  * When debug mode is enabled, the Symfony profiler and web debug toolbar of the back office (`<admin-folder>/_profiler`, `<admin-folder>/_wdt`) and of the Admin API (`/admin-api/_profiler`, `/admin-api/_wdt`) could be reached without any authentication. An anonymous visitor could read the files of the shop through the profiler, including `app/config/parameters.php` (database credentials and the secrets used to sign cookies and Admin API tokens), and the stored request profiles, such as the credentials sent by Admin API clients. With these secrets, an attacker can get Admin API access and, by uploading a module, run code on the server.
  * In 9.2.2, the profiler and the debug toolbar of the back office require a logged-in employee again, and those of the Admin API are blocked, unless you disable **Force security in debug mode** under **Advanced Parameters > Admin API**.

Debug mode is a development tool. It exposes internal errors, configuration details and debugging tools that are not designed to be reachable from the internet, and that attackers can use to access sensitive data or take control of your shop. Never enable it on a production shop, not even for a few minutes: automated scanners can detect it almost immediately. To investigate an issue, use a copy of your shop in a staging or local environment, or check your server error logs. If you have no other option, restrict debug mode with the debug cookie setting so that it is only active for you.

{{% notice type="warning" title="Was debug mode enabled on your public shop?" %}}
If your shop has ever run in debug mode while reachable from the internet, consider it exposed, even if your logs show nothing suspicious. After updating:

1. rotate the secrets of `app/config/parameters.php` first (database password, `cookie_key`, `new_cookie_key`, `secret`, `api_private_key` and `api_public_key`), as explained below: this also invalidates the Admin API tokens already issued;
2. regenerate the secret of each Admin API client, delete the clients you do not know and check the scopes of the others;
3. generate a new key for each webservice access and delete the ones you do not know;
4. review the installed modules and the employee accounts;
5. change the API keys of the third-party services configured in your modules (payment, shipping, etc.), which are stored in the database.
{{% /notice %}}

### How to rotate the secrets of `parameters.php`

These secrets are generated when PrestaShop is installed, and the back office has no option to change them: you need to edit `app/config/parameters.php` by hand, with SSH access to the server. Make a backup of the file first.

1. Change the password of the database user on your database server or in your hosting panel, then write the new password in `database_password`.
2. Generate the new values from the root folder of your shop:

    ```bash
    # secret and cookie_key: run it twice, one value for each
    LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 64; echo

    # new_cookie_key
    php -r 'require "vendor/autoload.php"; echo Defuse\Crypto\Key::createNewRandomKey()->saveToAsciiSafeString(), PHP_EOL;'

    # api_private_key and api_public_key
    openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out api_private_key.pem
    openssl pkey -in api_private_key.pem -pubout -out api_public_key.pem
    ```

3. Replace the values in `parameters.php`. For `api_private_key` and `api_public_key`, paste the whole content of each `.pem` file, including the `-----BEGIN` and `-----END` lines, then delete the two `.pem` files from the server.
4. Clear the cache by deleting the `var/cache/prod` and `var/cache/dev` folders.

These are the same kinds of values that the installer generates. Once the new secrets are in place:

* everyone is logged out: customers, employees, and the Admin API tokens already issued stop working;
* links with a security token that were already sent by email, such as abandoned cart links, stop working;
* passwords keep working, because PrestaShop 1.7 and later store them with bcrypt. Only the passwords still in the MD5 format of PrestaShop 1.6, for accounts that have not logged in since the shop was upgraded, depend on `cookie_key`: those customers and employees need to reset their password.

### Updated dependencies

PrestaShop 9.2.2 also updates several third-party libraries to versions that fix published security advisories. Some of these advisories are old, but they were only reported recently, after Packagist improved its advisory scan.

| Package | Version | Advisories fixed |
| --- | --- | --- |
| `smarty/smarty` | 4.5.7 → 4.6.1 | 4: PHP code injected into cache files (2, high), XSS in `{html_options}` and `{html_select_*}`, SSRF in `{html_image}` |
| `twig/twig` | 3.27.1 → 3.31.1 | 8: sandbox bypasses, one missing autoescape |
| `symfony/http-client` | 6.4.50 → 6.4.51 | 4: credentials sent to other origins on redirect, proxy header injection, ignored default options |
| `symfony/routing` | 6.4.50 → 6.4.51 | 2: URLs generated to another host |
| `symfony/serializer` | 6.4.50 → 6.4.52 | 2: `CsvEncoder` crash, `#[Ignore]` bypass |
| `symfony/http-kernel` | 6.4.50 → 6.4.52 | 1: forwarded headers changing `asset()` and `absolute_url()` |
| `symfony/security-core` | 6.4.50 → 6.4.52 | 1: `access_control` unanimous strategy regression |
| `symfony/security-http` | 6.4.50 → 6.4.51 | 1: login redirect to another host |
| `symfony/framework-bundle` | 6.4.49 → 6.4.51 | 1: `//` redirect to another host |
| `symfony/doctrine-bridge` | 6.4.49 → 6.4.51 | 1: remember-me token reused after logout |
| `symfony/expression-language` | 6.4.48 → 6.4.51 | 1: denial of service through nested ternaries |
| `symfony/ux-icons` | 2.36.1 → 2.36.3 | 4: XSS |

## Can't update right away?

Updating to PrestaShop 9.2.2 is the recommended fix. If you need a few more days, apply **at least one** of the following measures in the meantime. They only protect against this vulnerability: plan the update anyway.

### Disable debug mode

The vulnerability only exists when debug mode is enabled, so turning it off removes the exposure entirely. Go to **Advanced Parameters > Performance** and set **Debug mode** to **No**, or set `_PS_MODE_DEV_` to `false` in `config/defines.inc.php` (or in `config/defines_custom.inc.php` if your shop uses one).

Debug mode should never be enabled on a public shop. When you need it, always add another layer of protection: work on a staging or test copy of the shop, or protect the whole site with HTTP Basic Authentication while you debug. Our [security hygiene checklist]({{< relref "/news/posts/2026/security-hygiene-for-prestashop-stores" >}}) explains how to set up both.

If you really need debug mode on a public shop, limit it to yourself with the **debug cookie**. Under **Advanced Parameters > Performance**, set **Debug mode** to **Yes** and fill in **Debug cookie name** and a long, random **Debug cookie value**, then add the same cookie in your browser. Debug mode, and with it the profiler, is then only enabled for the requests that send this cookie: every other visitor, and every attacker who does not know the value, gets the shop in production mode. Keep the value secret, and turn debug mode off as soon as you are done.

### Block the profiler URLs on your web server

Block every request to the Symfony profiler (`/_profiler`) and debug toolbar (`/_wdt`) paths. These rules also block them in your own development environment, so only apply them to public shops.

**Apache** (2.4): add these lines at the top of the `.htaccess` file at the root of your shop, **before** the `# ~~start~~` line, so that PrestaShop does not remove them when it regenerates the file:

```apache
<If "%{REQUEST_URI} =~ m#/_(profiler|wdt)(/|$)#i">
    Require all denied
</If>
```

Do not use a `RewriteRule` here: the admin folder and the `admin-api` folder have their own `.htaccess` with their own rewrite rules, so the rewrite rules of the root `.htaccess` do not apply to them. The `Require` rule above does.

**Nginx**: add this block to the `server` block of your shop, **before** any other `location ~` block (Nginx uses the first regular expression that matches), then reload Nginx:

```nginx
location ~* /_(profiler|wdt)(/|$) {
    return 403;
}
```

To check the rule, open `https://your-shop.com/admin-api/_profiler` and `https://your-shop.com/<your-admin-folder>/_profiler` in your browser: both should return a **403 Forbidden** error.

### Create a Cloudflare rule

If your shop is behind Cloudflare, you can block these requests before they reach your server. In the Cloudflare dashboard, open your domain, go to the WAF **custom rules**, and create a rule with the following expression and the **Block** action:

```
(http.request.uri.path contains "/_profiler") or (http.request.uri.path contains "/_wdt")
```

Custom rules are available on every Cloudflare plan, including the free one.

### Apply the fix manually

If you are comfortable editing the files of your shop, you can apply the fix of 9.2.2 without updating. It is available in [this commit](https://github.com/PrestaShop/PrestaShop/commit/88392546f0668c1c0100cc300ea1ec0085a617a4). Make a backup of your files, then apply the changes of the six files outside of the `tests` folder:

* `app/config/admin/security.yml` and `app/config/admin/services.yml`, plus a new `src/PrestaShopBundle/EventListener/Admin/DebugToolbarListener.php`, for the back office;
* `app/config/admin-api/services.yml` and `src/PrestaShopBundle/EventListener/API/SSLMiddlewareListener.php`, for the Admin API;
* `src/PrestaShopBundle/Form/Admin/AdvancedParameters/AdminAPI/ConfigurationType.php`, for the help text of **Force security in debug mode**.

Then clear the cache by deleting the `var/cache/prod` and `var/cache/dev` folders.

The commit is made for PrestaShop 9.2.x and may need adjustments on 9.0 and 9.1: on those versions, use the other measures above until you update. These changes are part of 9.2.2, so the update keeps them.

{{% notice type="info" title="Good practice: disable the Admin API if you do not use it" %}}
You can turn it off under **Advanced Parameters > Admin API**. It reduces what your shop exposes, but it does **not** protect against this vulnerability, which also affects the back office.
{{% /notice %}}

## What else is in 9.2.2?

PrestaShop 9.2.2 is the result of nearly two hundred merged pull requests from 42 contributors, fourteen of them contributing to the core for the first time. There are no breaking changes, which makes it a safe and recommended update for every shop running 9.2.

### Faster pages

* The `.htaccess` generated with **Apache optimization** enabled now [also compresses JSON, XML and other text responses](https://github.com/PrestaShop/PrestaShop/pull/43362). Front office Ajax calls (faceted search, cart and product refresh), back office JSON responses and the webservice now travel compressed: a filtered category listing goes from about 620 KB to 20 KB. Save the Performance page once after updating to regenerate the file.
* Database translations are now [merged once per catalogue build](https://github.com/PrestaShop/PrestaShop/pull/43174), and the customization data of a cart is [read once for its products without customization](https://github.com/PrestaShop/PrestaShop/pull/43437).
* A new **Display back-office KPIs** switch under **Shop Parameters > General** [lets you turn off the KPI rows](https://github.com/PrestaShop/PrestaShop/pull/43329) of the Orders, Shopping Carts, Categories, Customers, Customer Service and Translations pages, along with their automatic requests. It is enabled by default. The [KPI cache of the orders and carts lists](https://github.com/PrestaShop/PrestaShop/pull/41474) is also used properly again.

### A more resilient core

* A module hook that throws a PHP `Error` (such as a `TypeError`) [no longer breaks the core page](https://github.com/PrestaShop/PrestaShop/pull/43765) when debug mode is off. The error is now written to **Advanced Parameters > Logs**, once a day, so you can spot the faulty module.
* The [only SuperAdmin of a shop can no longer be disabled or given another profile](https://github.com/PrestaShop/PrestaShop/pull/43738) when editing the employee, including through the Admin API.
* The Admin API can now [return scalar results of CQRS commands](https://github.com/PrestaShop/PrestaShop/pull/41964), which lets modules expose commands such as generating an API client secret.

### Orders, carts and catalog

* Automatic cart rules are [checked on the updated cart](https://github.com/PrestaShop/PrestaShop/pull/43726), and a cart rule whose [gift product can no longer be ordered is removed](https://github.com/PrestaShop/PrestaShop/pull/43642).
* Order totals are [kept when a product or a combination is deleted from the catalog](https://github.com/PrestaShop/PrestaShop/pull/42608), and the carrier of a manual order [matches the shipping price](https://github.com/PrestaShop/PrestaShop/pull/43657).
* The cart share link [uses HTTPS on SSL-enabled shops](https://github.com/PrestaShop/PrestaShop/pull/43664), and a [partial refund of products that cost nothing](https://github.com/PrestaShop/PrestaShop/pull/42593) is now possible.
* The weight of customizations is [no longer counted twice in orders](https://github.com/PrestaShop/PrestaShop/pull/43387), and [duplicating a shop keeps its payment methods](https://github.com/PrestaShop/PrestaShop/pull/42985).

### Under the hood

* Symfony components are updated to [`6.4.52`](https://github.com/PrestaShop/PrestaShop/pull/43681), Twig to [`3.31.1`](https://github.com/PrestaShop/PrestaShop/pull/43762) and Smarty to `4.6.1` (see [Updated dependencies](#updated-dependencies)).
* The Hummingbird theme is [updated to 2.1.3](https://github.com/PrestaShop/PrestaShop/pull/43832).
* Several native modules are updated: [ps_apiresources 0.10.1, ps_emailsubscription 3.0.2 and psgdpr 1.4.6](https://github.com/PrestaShop/PrestaShop/pull/43860), and [blockwishlist 4.0.2, ps_contactinfo 4.0.1, ps_socialfollow 3.0.0 and ps_googleanalytics 6.1.0](https://github.com/PrestaShop/PrestaShop/pull/43842). ps_apiresources 0.10.1 adds Admin API endpoints for customer and employee sessions, image settings, order states, SQL request settings and stores.

## Download PrestaShop 9.2.2

You can download the Classic version from the official PrestaShop website. This version includes the PrestaShop SA modules, such as PrestaShop Checkout, PrestaShop Account, PrestaShop Marketplace in the back office, PrestaShop CloudSync, PrestaShop Shipping, PrestaShop Marketing, PrestaShop Socials, PrestaShop Ask AI, PrestaShop MCP Server, and PrestaShop Automation.

{{< cta "https://prestashop.com/versions/" >}}Download PrestaShop 9.2.2 now!{{< /cta >}}

## Update to PrestaShop 9.2.2

Because this release includes a critical security fix, we recommend applying it on any shop running 9.2.x as soon as possible. Before updating, ensure you create a full backup of your database and files to safeguard your data.

Updating to the latest version of PrestaShop `9.2.x` is straightforward with the [Update Assistant](https://github.com/PrestaShop/autoupgrade/releases/). This tool streamlines the update process, ensuring your shop remains current with minimal effort.

If you encounter any problems during the update that, in your opinion, are not caused by third-party modules or modifications used in your shop, [submit a bug report](https://www.prestashop-project.org/get-involved/report-issues/).

## Full changelog

- Back Office:
  - Improvement:
    - [#43801](https://github.com/PrestaShop/PrestaShop/pull/43801): Clarify the back-office access denied page (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43762](https://github.com/PrestaShop/PrestaShop/pull/43762): Bump twig/twig to 3.31.1 (by [@jolelievre](https://github.com/jolelievre))
    - [#43469](https://github.com/PrestaShop/PrestaShop/pull/43469): Update new-theme npm dependencies to fix security advisories (by [@nicosomb](https://github.com/nicosomb))
    - [#43329](https://github.com/PrestaShop/PrestaShop/pull/43329): Add an option to disable back-office KPIs (by [@Touxten](https://github.com/Touxten))
    - [#43150](https://github.com/PrestaShop/PrestaShop/pull/43150): Clean product_carrier table when carrier is deleted (by [@aomaxime](https://github.com/aomaxime))
    - [#43143](https://github.com/PrestaShop/PrestaShop/pull/43143): Add width on menu icons to keep better display will loading font (by [@tblivet](https://github.com/tblivet))
    - [#43109](https://github.com/PrestaShop/PrestaShop/pull/43109): Replace spl_object_hash() with spl_object_id() (by [@arshidkv12](https://github.com/arshidkv12))
  - Bug fix:
    - [#43744](https://github.com/PrestaShop/PrestaShop/pull/43744): Write the back office login log with the core logger, not a module one (by [@mattgoud](https://github.com/mattgoud))
    - [#43711](https://github.com/PrestaShop/PrestaShop/pull/43711): List the order documents of the same second in their creation order (by [@mattgoud](https://github.com/mattgoud))
    - [#43698](https://github.com/PrestaShop/PrestaShop/pull/43698): Fix shop address on shipment delivery slips without an invoice (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43664](https://github.com/PrestaShop/PrestaShop/pull/43664): Fix the cart share link using HTTP on SSL-enabled shops (by [@denys202](https://github.com/denys202))
    - [#43663](https://github.com/PrestaShop/PrestaShop/pull/43663): Accept '0' as a shop search term in SearchShops (by [@MikeFTV](https://github.com/MikeFTV))
    - [#43657](https://github.com/PrestaShop/PrestaShop/pull/43657): Match the manual order carrier to the shipping price (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43644](https://github.com/PrestaShop/PrestaShop/pull/43644): Fix: Stop calling unregistered PHP functions in back office Smarty templates (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43636](https://github.com/PrestaShop/PrestaShop/pull/43636): Send the shop search term as a query parameter and escape the LIKE wildcards of the shop and attachments searches [OS-270] (by [@mattgoud](https://github.com/mattgoud))
    - [#43620](https://github.com/PrestaShop/PrestaShop/pull/43620): Send the product attachments search phrase as a query parameter [OS-245] (by [@mattgoud](https://github.com/mattgoud))
    - [#43592](https://github.com/PrestaShop/PrestaShop/pull/43592): Validate the length of custom feature values in the product form (by [@MaximeBen](https://github.com/MaximeBen))
    - [#43558](https://github.com/PrestaShop/PrestaShop/pull/43558): Extra properties: apply row options such as label_tag_name to translatable fields (by [@nicohery](https://github.com/nicohery))
    - [#43554](https://github.com/PrestaShop/PrestaShop/pull/43554): Encode the search phrase of the back office entity search inputs (by [@mattgoud](https://github.com/mattgoud))
    - [#43547](https://github.com/PrestaShop/PrestaShop/pull/43547): Fix help sidebar not opening on Aliases page (by [@falydev](https://github.com/falydev))
    - [#43527](https://github.com/PrestaShop/PrestaShop/pull/43527): Fix multilingual KPI values and expiration handling (by [@Codencode](https://github.com/Codencode))
    - [#43462](https://github.com/PrestaShop/PrestaShop/pull/43462): Resolve relative back urls against the admin folder (by [@khushi-git-7](https://github.com/khushi-git-7))
    - [#43440](https://github.com/PrestaShop/PrestaShop/pull/43440): Keep the names typed in the BO address form when the customer email is filled [OS-127] (by [@mattgoud](https://github.com/mattgoud))
    - [#43421](https://github.com/PrestaShop/PrestaShop/pull/43421): Stop the legacy bulk action links from navigating to # [OS-161] (by [@mattgoud](https://github.com/mattgoud))
    - [#43409](https://github.com/PrestaShop/PrestaShop/pull/43409): Fix catalog price rule date range validation (end date before start date) (by [@Pascal-Devif](https://github.com/Pascal-Devif))
    - [#43382](https://github.com/PrestaShop/PrestaShop/pull/43382): Require the mail templates when adding an order state sending e-mails (by [@Quetzacoalt91](https://github.com/Quetzacoalt91))
    - [#43311](https://github.com/PrestaShop/PrestaShop/pull/43311): Fix: [Multistore] Deleting a product from the edit page removes it from all shops regardless of the selected shop context (by [@Codencode](https://github.com/Codencode))
    - [#43299](https://github.com/PrestaShop/PrestaShop/pull/43299): Allow literal percentages in Back Office translations. (by [@SebBareyre](https://github.com/SebBareyre))
    - [#43292](https://github.com/PrestaShop/PrestaShop/pull/43292): Allow profile names up to 128 characters (by [@Nexory](https://github.com/Nexory))
    - [#43264](https://github.com/PrestaShop/PrestaShop/pull/43264): Country: refuse deleting the default country, check the zone exists, reset the bulk handler exceptions (by [@jolelievre](https://github.com/jolelievre))
    - [#43242](https://github.com/PrestaShop/PrestaShop/pull/43242): Correct AdminSecurity controllers permissions for State Controller (by [@ChillCode](https://github.com/ChillCode))
    - [#43215](https://github.com/PrestaShop/PrestaShop/pull/43215): Fix improper route loader used in module tab registration (by [@gross-nvs](https://github.com/gross-nvs))
    - [#43204](https://github.com/PrestaShop/PrestaShop/pull/43204): Fix: A module whose uninstall() returns false stays installed, but its admin tabs (and with "delete files" its folder) are removed anyway (by [@Codencode](https://github.com/Codencode))
    - [#43201](https://github.com/PrestaShop/PrestaShop/pull/43201): Keep the combination image thumbnails visible when a stylesheet sets a global img max-width (by [@nicohery](https://github.com/nicohery))
    - [#43171](https://github.com/PrestaShop/PrestaShop/pull/43171): Keep the creation order of order messages created in the same second (by [@mattgoud](https://github.com/mattgoud))
    - [#43159](https://github.com/PrestaShop/PrestaShop/pull/43159): Only open the row link when the press started on a clickable cell (by [@mattgoud](https://github.com/mattgoud))
    - [#43152](https://github.com/PrestaShop/PrestaShop/pull/43152): Fix undefined submit_form_ajax on legacy cart rule pages (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43142](https://github.com/PrestaShop/PrestaShop/pull/43142): Fix: strncmp(): Passing null to parameter #1 ($string1) of type string is deprecated (by [@Codencode](https://github.com/Codencode))
    - [#43118](https://github.com/PrestaShop/PrestaShop/pull/43118): Fix page names for product listings in SEO & URLs (by [@mateusznarowski](https://github.com/mateusznarowski))
    - [#43114](https://github.com/PrestaShop/PrestaShop/pull/43114): Fix: mailThemesUrl is resolved during mail template generation and may keep the old shop domain (by [@Codencode](https://github.com/Codencode))
    - [#43062](https://github.com/PrestaShop/PrestaShop/pull/43062): Always return an array from Filters::getFilters() (by [@lucasell95](https://github.com/lucasell95))
    - [#43013](https://github.com/PrestaShop/PrestaShop/pull/43013): Fix: SHOP-scoped Extra Property toggle updates shops where the entity is not associated (by [@Codencode](https://github.com/Codencode))
    - [#43010](https://github.com/PrestaShop/PrestaShop/pull/43010): Fix: Extra Property entity CMS is normalized to c_m_s instead of cms_page (by [@Codencode](https://github.com/Codencode))
    - [#43008](https://github.com/PrestaShop/PrestaShop/pull/43008): Fix: Boolean Extra Property toggle on CMS grid displays the JSON response (by [@Codencode](https://github.com/Codencode))
    - [#42985](https://github.com/PrestaShop/PrestaShop/pull/42985): Fix: Shop duplication leaves the new shop with no payment methods (ps_module_carrier is never populated) (by [@Codencode](https://github.com/Codencode))
    - [#42938](https://github.com/PrestaShop/PrestaShop/pull/42938): Match the full name when filtering grids by customer or employee (by [@boo-code](https://github.com/boo-code))
    - [#42864](https://github.com/PrestaShop/PrestaShop/pull/42864): Fix employee login logging in Back Office (by [@Codencode](https://github.com/Codencode))
    - [#42608](https://github.com/PrestaShop/PrestaShop/pull/42608): Keep order totals when a product or a combination was deleted from the catalogue (by [@boo-code](https://github.com/boo-code))
    - [#42593](https://github.com/PrestaShop/PrestaShop/pull/42593): Allow a partial refund of products that cost nothing (by [@boo-code](https://github.com/boo-code))
    - [#42572](https://github.com/PrestaShop/PrestaShop/pull/42572): Allow zero as a valid multilingual value (by [@Hlavtox](https://github.com/Hlavtox))
    - [#42533](https://github.com/PrestaShop/PrestaShop/pull/42533): Size TinyMCE editors again when their tab becomes visible (by [@boo-code](https://github.com/boo-code))
    - [#42501](https://github.com/PrestaShop/PrestaShop/pull/42501): Stop a friendly URL ending on a dash when the name ends on a bracket (by [@boo-code](https://github.com/boo-code))
    - [#42406](https://github.com/PrestaShop/PrestaShop/pull/42406): Fix: Carrier price ranges always display EUR symbol regardless of shop's default currency (by [@Codencode](https://github.com/Codencode))
    - [#42328](https://github.com/PrestaShop/PrestaShop/pull/42328): Make the CMS pages back link climb one level instead of jumping to the root (by [@boo-code](https://github.com/boo-code))
    - [#42326](https://github.com/PrestaShop/PrestaShop/pull/42326): Translate the low stock alert email subject (by [@boo-code](https://github.com/boo-code))
    - [#42316](https://github.com/PrestaShop/PrestaShop/pull/42316): Mention on the carrier page that a zone is inactive (by [@boo-code](https://github.com/boo-code))
    - [#42300](https://github.com/PrestaShop/PrestaShop/pull/42300): Stop the back office cart view from attaching automatic cart rules (by [@boo-code](https://github.com/boo-code))
    - [#42246](https://github.com/PrestaShop/PrestaShop/pull/42246): Fix: Shop selector cannot be expanded when creating or editing a Tax rule group (by [@Codencode](https://github.com/Codencode))
    - [#42219](https://github.com/PrestaShop/PrestaShop/pull/42219): Mask session and client secrets in SQL manager results (by [@boo-code](https://github.com/boo-code))
    - [#42177](https://github.com/PrestaShop/PrestaShop/pull/42177): Keep the HTML of legacy admin errors and confirmations (by [@boo-code](https://github.com/boo-code))
    - [#42164](https://github.com/PrestaShop/PrestaShop/pull/42164): Let the raw_purified filter render a null value (by [@boo-code](https://github.com/boo-code))
    - [#42140](https://github.com/PrestaShop/PrestaShop/pull/42140): Prevent disabling multiple selection in MaterialChoiceTableType (by [@Codencode](https://github.com/Codencode))
    - [#42085](https://github.com/PrestaShop/PrestaShop/pull/42085): Use PDF template object returned by hook (by [@Codencode](https://github.com/Codencode))
    - [#41954](https://github.com/PrestaShop/PrestaShop/pull/41954): Reassign per-shop default carrier when a carrier is re-versioned (by [@boo-code](https://github.com/boo-code))
    - [#41897](https://github.com/PrestaShop/PrestaShop/pull/41897): Fix parent ID validation when reordering root-level items (by [@Codencode](https://github.com/Codencode))
    - [#41872](https://github.com/PrestaShop/PrestaShop/pull/41872): Fix bulk combination edit not saving the unit price impact (by [@boo-code](https://github.com/boo-code))
    - [#41867](https://github.com/PrestaShop/PrestaShop/pull/41867): Fix TypeError on tax rules bulk delete when no rule is selected (by [@boo-code](https://github.com/boo-code))
    - [#41841](https://github.com/PrestaShop/PrestaShop/pull/41841): Allow editing a combination whose identifiers are NULL in the database (by [@boo-code](https://github.com/boo-code))
    - [#41474](https://github.com/PrestaShop/PrestaShop/pull/41474): Fix KPI cache bypass in admin orders/carts list (autowire + KpiConfiguration::get) (by [@riccardonovelli](https://github.com/riccardonovelli))
    - [#40893](https://github.com/PrestaShop/PrestaShop/pull/40893): Fix: Custom delivery time gets deleted when switching to default (by [@Codencode](https://github.com/Codencode))
  - Refactoring:
    - [#43320](https://github.com/PrestaShop/PrestaShop/pull/43320): Remove core Modernizr usage (by [@Hlavtox](https://github.com/Hlavtox))
- Front Office:
  - New feature:
    - [#43832](https://github.com/PrestaShop/PrestaShop/pull/43832): Update hummingbird (by [@tblivet](https://github.com/tblivet))
  - Improvement:
    - [#43437](https://github.com/PrestaShop/PrestaShop/pull/43437): Read the customization data of a cart once for its products without customization (by [@boo-code](https://github.com/boo-code))
    - [#43384](https://github.com/PrestaShop/PrestaShop/pull/43384): Front-office forms: trim surrounding whitespace from text fields (by [@webglobepl](https://github.com/webglobepl))
    - [#43037](https://github.com/PrestaShop/PrestaShop/pull/43037): Perf: Use the presented quantities for the out-of-stock label (by [@LameuleFR](https://github.com/LameuleFR))
  - Bug fix:
    - [#43652](https://github.com/PrestaShop/PrestaShop/pull/43652): Fix duplicated query string in the www redirect of Shop::initialize() (by [@matthieu-rolland](https://github.com/matthieu-rolland))
    - [#43648](https://github.com/PrestaShop/PrestaShop/pull/43648): Ignore non-string ?order= values on product listings (by [@Prestaplugins](https://github.com/Prestaplugins))
    - [#43642](https://github.com/PrestaShop/PrestaShop/pull/43642): Fix: Remove a cart rule whose gift product can no longer be ordered (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43525](https://github.com/PrestaShop/PrestaShop/pull/43525): Fix customer logout redirect to external URLs (by [@Codencode](https://github.com/Codencode))
    - [#43513](https://github.com/PrestaShop/PrestaShop/pull/43513): Use the computed pack stock for the cart line stock quantity (by [@axel-paillaud](https://github.com/axel-paillaud))
    - [#43471](https://github.com/PrestaShop/PrestaShop/pull/43471): Fall back to default product sorting for invalid URL sort orders (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43441](https://github.com/PrestaShop/PrestaShop/pull/43441): Fix: JavaScript CCC can generate invalid bundles for regex literals after arrow functions (by [@Codencode](https://github.com/Codencode))
    - [#43403](https://github.com/PrestaShop/PrestaShop/pull/43403): Index joined forms of separator-containing search words (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43389](https://github.com/PrestaShop/PrestaShop/pull/43389): Fix: Incorrect OrderCarrier weight when a shipment contains multiple products with improved_shipment enabled (by [@Codencode](https://github.com/Codencode))
    - [#43387](https://github.com/PrestaShop/PrestaShop/pull/43387): Fix: Customization weight impact counted twice in order_detail.product_weight (and order weight) since 9.0.0 (by [@Codencode](https://github.com/Codencode))
    - [#43348](https://github.com/PrestaShop/PrestaShop/pull/43348): Fix: CategoryController::getCategoryToRedirectTo(): int returns null in multistore → fatal TypeError (HTTP 500) instead of 404/redirect (by [@Codencode](https://github.com/Codencode))
    - [#43226](https://github.com/PrestaShop/PrestaShop/pull/43226): Fix: restore original shop context after hook execution (by [@Codencode](https://github.com/Codencode))
    - [#43203](https://github.com/PrestaShop/PrestaShop/pull/43203): Fix: No-picture placeholder never gets WebP/AVIF sources: getNoPictureImage() returns no 'sources' (by [@Codencode](https://github.com/Codencode))
    - [#43162](https://github.com/PrestaShop/PrestaShop/pull/43162): Fix: CartController ajax refresh logs "No template found for checkout/_partials/cart-summary-items-subtotal" with Hummingbird theme (by [@Codencode](https://github.com/Codencode))
    - [#43130](https://github.com/PrestaShop/PrestaShop/pull/43130): Handle module URLs without a controller (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43100](https://github.com/PrestaShop/PrestaShop/pull/43100): Fix: PHP 8.5 deprecation: null array offset in classes/Cart.php lines 1387, 1391, 1397 (by [@Codencode](https://github.com/Codencode))
    - [#43079](https://github.com/PrestaShop/PrestaShop/pull/43079): Initialize context country before automatic cart rules (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43047](https://github.com/PrestaShop/PrestaShop/pull/43047): Fix UTF-8 feature values in product structured data (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43042](https://github.com/PrestaShop/PrestaShop/pull/43042): Fix product page crash when its brand no longer exists (by [@ShaiMagal](https://github.com/ShaiMagal))
    - [#42979](https://github.com/PrestaShop/PrestaShop/pull/42979): Fix: Missing input validation in AuthController (by [@Codencode](https://github.com/Codencode))
    - [#42767](https://github.com/PrestaShop/PrestaShop/pull/42767): Do not reuse a memoized session that does not match the requested id (by [@Kaikina](https://github.com/Kaikina))
    - [#42349](https://github.com/PrestaShop/PrestaShop/pull/42349): Expose generated dimensions for bound thumbnails (by [@Hlavtox](https://github.com/Hlavtox))
    - [#41895](https://github.com/PrestaShop/PrestaShop/pull/41895): Scope Store::atLeastOneStoreExists() to the current shop (by [@boo-code](https://github.com/boo-code))
    - [#41894](https://github.com/PrestaShop/PrestaShop/pull/41894): Build CMS links with the target shop's link_rewrite on multishop (by [@boo-code](https://github.com/boo-code))
    - [#41888](https://github.com/PrestaShop/PrestaShop/pull/41888): Check every group of the context customer for catalog access (by [@boo-code](https://github.com/boo-code))
    - [#41839](https://github.com/PrestaShop/PrestaShop/pull/41839): List should honour 'Display unavailable attributes' for the default combination (by [@boo-code](https://github.com/boo-code))
- Core:
  - New feature:
    - [#42972](https://github.com/PrestaShop/PrestaShop/pull/42972): Update composer for hummingbird v2.1.2 (by [@tblivet](https://github.com/tblivet))
  - Improvement:
    - [#43860](https://github.com/PrestaShop/PrestaShop/pull/43860): Update ps_apiresources, ps_emailsubscription and psgdpr (by [@jolelievre](https://github.com/jolelievre))
    - [#43842](https://github.com/PrestaShop/PrestaShop/pull/43842): Update blockwishlist, ps_contactinfo, ps_socialfollow and ps_googleanalytics (by [@jolelievre](https://github.com/jolelievre))
    - [#43681](https://github.com/PrestaShop/PrestaShop/pull/43681): Update Symfony components after 6.4.52 release (by [@nicosomb](https://github.com/nicosomb))
    - [#43608](https://github.com/PrestaShop/PrestaShop/pull/43608): Keep ARIA attributes and hreflang in purified HTML (by [@30knees](https://github.com/30knees))
    - [#43495](https://github.com/PrestaShop/PrestaShop/pull/43495): Bump version to 9.2.2 (by [@mattgoud](https://github.com/mattgoud))
    - [#43457](https://github.com/PrestaShop/PrestaShop/pull/43457): Update Symfony components after 6.4.50 release (by [@nicosomb](https://github.com/nicosomb))
    - [#43369](https://github.com/PrestaShop/PrestaShop/pull/43369): Admin API: error responses and payloads, DELETE bodies and queries, collection write operations, serializer fixes [OS-152] (by [@jolelievre](https://github.com/jolelievre))
    - [#43367](https://github.com/PrestaShop/PrestaShop/pull/43367): Update Symfony components after 6.4.49 release (by [@nicosomb](https://github.com/nicosomb))
    - [#43362](https://github.com/PrestaShop/PrestaShop/pull/43362): Perf: Compress JSON, XML and other text responses in generated .htaccess (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43252](https://github.com/PrestaShop/PrestaShop/pull/43252): AI context: Admin API routing table, component context, path-scoped rule and endpoint index [OS-51] (by [@jolelievre](https://github.com/jolelievre))
    - [#43241](https://github.com/PrestaShop/PrestaShop/pull/43241): Update Symfony components after 6.4.48 release (by [@nicosomb](https://github.com/nicosomb))
    - [#43237](https://github.com/PrestaShop/PrestaShop/pull/43237): Admin API: boolean cast of the query results, paginated list envelope, OpenAPI cleanup, customer group reduction check (by [@jolelievre](https://github.com/jolelievre))
    - [#43174](https://github.com/PrestaShop/PrestaShop/pull/43174): Perf: Merge database translations once per catalogue build [OS-155] (by [@jolelievre](https://github.com/jolelievre))
    - [#43145](https://github.com/PrestaShop/PrestaShop/pull/43145): Bump version to 9.2.1 (by [@mattgoud](https://github.com/mattgoud))
    - [#43066](https://github.com/PrestaShop/PrestaShop/pull/43066): Fix: Skip vendor and non-source folders when registering module controllers (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43030](https://github.com/PrestaShop/PrestaShop/pull/43030): Update Symfony components after 6.4.47 release (by [@nicosomb](https://github.com/nicosomb))
    - [#42856](https://github.com/PrestaShop/PrestaShop/pull/42856): Update Symfony components after 6.4.46 release (by [@nicosomb](https://github.com/nicosomb))
    - [#42851](https://github.com/PrestaShop/PrestaShop/pull/42851): Harden extra property definitions on the write and read paths (by [@jolelievre](https://github.com/jolelievre))
    - [#42831](https://github.com/PrestaShop/PrestaShop/pull/42831): Add changelog for PrestaShop 9.2.0 RC1 (by [@nicosomb](https://github.com/nicosomb))
    - [#42771](https://github.com/PrestaShop/PrestaShop/pull/42771): Attach the shop logo only to emails that show it (by [@boo-code](https://github.com/boo-code))
    - [#42021](https://github.com/PrestaShop/PrestaShop/pull/42021): Use CSPRNG for password reset token generation (by [@nabhan06](https://github.com/nabhan06))
    - [#41964](https://github.com/PrestaShop/PrestaShop/pull/41964): Allow scalar CQRS command results to be returned by the Admin API (by [@PrestaEdit](https://github.com/PrestaEdit))
  - Bug fix:
    - Update smarty/smarty to 4.6.1 (by [@jolelievre](https://github.com/jolelievre))
    - [#43829](https://github.com/PrestaShop/PrestaShop/pull/43829): Explain how to customize the .env contents (by [@Quetzacoalt91](https://github.com/Quetzacoalt91))
    - [#43765](https://github.com/PrestaShop/PrestaShop/pull/43765): Keep core pages working when a module hook throws an Error (by [@jolelievre](https://github.com/jolelievre))
    - [#43738](https://github.com/PrestaShop/PrestaShop/pull/43738): Keep the only SuperAdmin enabled and SuperAdmin when editing an employee (by [@cnavarro-prestashop](https://github.com/cnavarro-prestashop))
    - [#43726](https://github.com/PrestaShop/PrestaShop/pull/43726): Check automatic cart rules on the updated cart, not the context one (by [@pierre-kiwik](https://github.com/pierre-kiwik))
    - [#43715](https://github.com/PrestaShop/PrestaShop/pull/43715): Order States: Add a email template validator and fix payload with the proper getter (by [@Quetzacoalt91](https://github.com/Quetzacoalt91))
    - [#43595](https://github.com/PrestaShop/PrestaShop/pull/43595): Fix deprecation in Shop::getGroupFromShop() with a null shop id on PHP 8.5 (by [@MikeFTV](https://github.com/MikeFTV))
    - [#43591](https://github.com/PrestaShop/PrestaShop/pull/43591): Let FileLogger write to stream wrappers and throw instead of dying (by [@MaximeBen](https://github.com/MaximeBen))
    - [#43461](https://github.com/PrestaShop/PrestaShop/pull/43461): Export dot files of the theme, except .env (by [@pierre-kiwik](https://github.com/pierre-kiwik))
    - [#43443](https://github.com/PrestaShop/PrestaShop/pull/43443): Update psgdpr to 1.4.4 (by [@nicosomb](https://github.com/nicosomb))
    - [#43394](https://github.com/PrestaShop/PrestaShop/pull/43394): Fix: Show the shop name unescaped in the text part of emails (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43343](https://github.com/PrestaShop/PrestaShop/pull/43343): Update phpoffice/phpspreadsheet to 1.30.7 (by [@nicosomb](https://github.com/nicosomb))
    - [#43336](https://github.com/PrestaShop/PrestaShop/pull/43336): Lock every application as soon as the Symfony cache clear is requested [OS-124] (by [@mattgoud](https://github.com/mattgoud))
    - [#43303](https://github.com/PrestaShop/PrestaShop/pull/43303): Fix: Clear customer address caches in Customer::resetAddressCache (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43302](https://github.com/PrestaShop/PrestaShop/pull/43302): Customer service: reply without an employee in the context, refuse an unknown thread (by [@nicosomb](https://github.com/nicosomb))
    - [#43298](https://github.com/PrestaShop/PrestaShop/pull/43298): Permissions configuration: compute the edit right for the queried profile, deny back office pages to non-employee users (by [@nicosomb](https://github.com/nicosomb))
    - [#43276](https://github.com/PrestaShop/PrestaShop/pull/43276): Employee: handle a missing context employee, edit only the fields set on the command (by [@nicosomb](https://github.com/nicosomb))
    - [#43270](https://github.com/PrestaShop/PrestaShop/pull/43270): OrderReturn: refuse deleting an unknown line, collect the failures of the bulk deletes (by [@nicosomb](https://github.com/nicosomb))
    - [#43269](https://github.com/PrestaShop/PrestaShop/pull/43269): CMS: read the root category, refuse an unknown parent category (by [@nicosomb](https://github.com/nicosomb))
    - [#43268](https://github.com/PrestaShop/PrestaShop/pull/43268): OrderState: keep the unremovable states on bulk delete, merge the localized values on edit (by [@nicosomb](https://github.com/nicosomb))
    - [#43166](https://github.com/PrestaShop/PrestaShop/pull/43166): Use an anonymous employee in CLI commands instead of employee 42 (by [@Jeremie-Kiwik](https://github.com/Jeremie-Kiwik))
    - [#43116](https://github.com/PrestaShop/PrestaShop/pull/43116): Admin API: customer fixes, API test environment and OpenAPI documentation improvements (by [@mattgoud](https://github.com/mattgoud))
    - [#43108](https://github.com/PrestaShop/PrestaShop/pull/43108): Fix PHP 8.5 deprecation of finfo_close() (by [@arshidkv12](https://github.com/arshidkv12))
    - [#43065](https://github.com/PrestaShop/PrestaShop/pull/43065): FIX: Skip non-template files when warming up the Twig cache (by [@LameuleFR](https://github.com/LameuleFR))
    - [#43063](https://github.com/PrestaShop/PrestaShop/pull/43063): Invalidate Customer groups cache in cleanGroups() and addGroups() (by [@lucasell95](https://github.com/lucasell95))
    - [#42977](https://github.com/PrestaShop/PrestaShop/pull/42977): Fix: Payment created on a paid order status keeps only the first 9 characters of the order reference (by [@Codencode](https://github.com/Codencode))
    - [#42765](https://github.com/PrestaShop/PrestaShop/pull/42765): Remove deprecated imagedestroy calls (by [@Codencode](https://github.com/Codencode))
    - [#42753](https://github.com/PrestaShop/PrestaShop/pull/42753): Declare the HTML5 elements to HTML Purifier so CMS content keeps its structure (by [@boo-code](https://github.com/boo-code))
    - [#42716](https://github.com/PrestaShop/PrestaShop/pull/42716): Give the session handler a lifetime, not an expiry date (by [@boo-code](https://github.com/boo-code))
    - [#42539](https://github.com/PrestaShop/PrestaShop/pull/42539): Fix shipment entity (by [@Quetzacoalt91](https://github.com/Quetzacoalt91))
    - [#42319](https://github.com/PrestaShop/PrestaShop/pull/42319): Allow an already invalid object to be soft deleted (by [@boo-code](https://github.com/boo-code))
    - [#42307](https://github.com/PrestaShop/PrestaShop/pull/42307): Let the caller name the author of a stock movement (by [@boo-code](https://github.com/boo-code))
    - [#42160](https://github.com/PrestaShop/PrestaShop/pull/42160): Check escapeshellarg before shelling out to detect a mime type (by [@boo-code](https://github.com/boo-code))
    - [#41869](https://github.com/PrestaShop/PrestaShop/pull/41869): Fix BIGINT UNSIGNED underflow when recomputing reserved stock quantity (by [@boo-code](https://github.com/boo-code))
    - [#41858](https://github.com/PrestaShop/PrestaShop/pull/41858): Fix CMS::getCMSContent ignoring target shop default language (by [@boo-code](https://github.com/boo-code))
    - [#41848](https://github.com/PrestaShop/PrestaShop/pull/41848): Don't fatal on invokable controllers when resolving multishop context (by [@boo-code](https://github.com/boo-code))
    - [#41838](https://github.com/PrestaShop/PrestaShop/pull/41838): Prevent a malformed translation from fataling the front office (by [@boo-code](https://github.com/boo-code))
    - [#41833](https://github.com/PrestaShop/PrestaShop/pull/41833): Set the default currency on the context when a console command starts (by [@boo-code](https://github.com/boo-code))
    - [GHSA-cw6r-fp2q-93mx](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-cw6r-fp2q-93mx): Harden debug tools access (by [@jolelievre](https://github.com/jolelievre))
  - Refactoring:
    - [#43819](https://github.com/PrestaShop/PrestaShop/pull/43819): Use softDeleteObjectModel when versioning a carrier (by [@Hlavtox](https://github.com/Hlavtox))
    - [#43666](https://github.com/PrestaShop/PrestaShop/pull/43666): Remove obsolete Doctrine annotation metadata loader (by [@ChillCode](https://github.com/ChillCode))
- Installer:
  - Improvement:
    - [#43848](https://github.com/PrestaShop/PrestaShop/pull/43848): Update default catalog 9.2.x (by [@ps-jarvis](https://github.com/ps-jarvis))
    - [#43730](https://github.com/PrestaShop/PrestaShop/pull/43730): Remove the CodeRabbit configuration from the release (by [@M0rgan01](https://github.com/M0rgan01))
  - Bug fix:
    - [#43016](https://github.com/PrestaShop/PrestaShop/pull/43016): Fix CLI installer crash when a previous run left an unreachable parameters.php (by [@jolelievre](https://github.com/jolelievre))
    - [#43011](https://github.com/PrestaShop/PrestaShop/pull/43011): Fix url to installation doc in the installer (by [@jolelievre](https://github.com/jolelievre))
    - [#42294](https://github.com/PrestaShop/PrestaShop/pull/42294): Move the admin folder across devices instead of failing the install (by [@boo-code](https://github.com/boo-code))
- Web Services:
  - Improvement:
    - [#43147](https://github.com/PrestaShop/PrestaShop/pull/43147): Describe the experimental multistore support in the Admin API doc (by [@jolelievre](https://github.com/jolelievre))
  - Bug fix:
    - [#43515](https://github.com/PrestaShop/PrestaShop/pull/43515): Pin ps_apiresources without the polyfill autoload file (by [@M0rgan01](https://github.com/M0rgan01))
    - [#42336](https://github.com/PrestaShop/PrestaShop/pull/42336): Keep the invoice number when the webservice changes an order status (by [@boo-code](https://github.com/boo-code))
    - [#41870](https://github.com/PrestaShop/PrestaShop/pull/41870): Do not turn PHP deprecation notices into webservice 500 errors (by [@boo-code](https://github.com/boo-code))
- Tests:
  - Improvement:
    - [#43796](https://github.com/PrestaShop/PrestaShop/pull/43796): UI Tests : API : Add test for PATCH /attributes/attributes/{attributeId} (by [@Progi1984](https://github.com/Progi1984))
    - [#43759](https://github.com/PrestaShop/PrestaShop/pull/43759): UI Tests : API : Add test for GET /attachments/search (by [@Progi1984](https://github.com/Progi1984))
    - [#43737](https://github.com/PrestaShop/PrestaShop/pull/43737): Name the JS unit test check without the Node version (by [@mattgoud](https://github.com/mattgoud))
    - [#43697](https://github.com/PrestaShop/PrestaShop/pull/43697): Functional Tests : Bump @prestashop-core/ui-testing (by [@Progi1984](https://github.com/Progi1984))
    - [#43624](https://github.com/PrestaShop/PrestaShop/pull/43624): Functional Tests : Bump @prestashop-core/ui-testing (by [@Progi1984](https://github.com/Progi1984))
    - [#43580](https://github.com/PrestaShop/PrestaShop/pull/43580): E2E Tests : Use Node 26 (by [@Progi1984](https://github.com/Progi1984))
    - [#43556](https://github.com/PrestaShop/PrestaShop/pull/43556): Expect the tax rules listing of a tax rules group in the Admin API endpoints (by [@M0rgan01](https://github.com/M0rgan01))
    - [#43541](https://github.com/PrestaShop/PrestaShop/pull/43541): Point ps_apiresources back to upstream dev and drop the tests patch (by [@M0rgan01](https://github.com/M0rgan01))
    - [#43511](https://github.com/PrestaShop/PrestaShop/pull/43511): Functional Tests : Bump @prestashop-core/ui-testing (by [@Progi1984](https://github.com/Progi1984))
    - [#43496](https://github.com/PrestaShop/PrestaShop/pull/43496): Add the product feature values endpoints to the expected Admin API endpoint list [OS-73] (by [@mattgoud](https://github.com/mattgoud))
    - [#43408](https://github.com/PrestaShop/PrestaShop/pull/43408): Restore the context after each AdminControllerTest test (by [@boo-code](https://github.com/boo-code))
    - [#43110](https://github.com/PrestaShop/PrestaShop/pull/43110): Fix PHP 8.5 Reflection setAccessible() deprecation (by [@arshidkv12](https://github.com/arshidkv12))
    - [#43014](https://github.com/PrestaShop/PrestaShop/pull/43014): Complete the extra property tests and clean the ExtraProperty AI context [OS-156] (by [@jolelievre](https://github.com/jolelievre))
  - Bug fix:
    - [#43818](https://github.com/PrestaShop/PrestaShop/pull/43818): Mark the hook execution of the module error test as impure for PHPStan 2 (by [@mattgoud](https://github.com/mattgoud))
    - [#43709](https://github.com/PrestaShop/PrestaShop/pull/43709): Stop the front-office discount scenarios from expiring with the calendar (by [@M0rgan01](https://github.com/M0rgan01))
    - [#43456](https://github.com/PrestaShop/PrestaShop/pull/43456): Check that the Wall of Fame modal shows a company, not a given live value [OS-179] (by [@mattgoud](https://github.com/mattgoud))
    - [#43454](https://github.com/PrestaShop/PrestaShop/pull/43454): Fix docker logs export in sanity workflow (by [@marsaldev](https://github.com/marsaldev))
    - [#43391](https://github.com/PrestaShop/PrestaShop/pull/43391): Collect the two LanguageFormDataProvider default-data tests (by [@dylanpulver](https://github.com/dylanpulver))
    - [#43378](https://github.com/PrestaShop/PrestaShop/pull/43378): Bump the UI testing library to the commit fixing the stock bulk edit wait [OS-146] (by [@mattgoud](https://github.com/mattgoud))
    - [#43368](https://github.com/PrestaShop/PrestaShop/pull/43368): Update tests UI dependencies (by [@Quetzacoalt91](https://github.com/Quetzacoalt91))
    - [#43295](https://github.com/PrestaShop/PrestaShop/pull/43295): Wait for the email to be listed by maildev in the password reset Behat step [OS-132] (by [@mattgoud](https://github.com/mattgoud))
    - [#42957](https://github.com/PrestaShop/PrestaShop/pull/42957): Pass the shop list resolver in the invokable controller shop context test (by [@boo-code](https://github.com/boo-code))

## Acknowledgments

A warm welcome to the new contributors joining this cycle: [@30knees](https://github.com/30knees), [Arshid](https://github.com/arshidkv12), [Dylan Pulver](https://github.com/dylanpulver), [Faly Dev](https://github.com/falydev), [Khushi](https://github.com/khushi-git-7), [@lucasell95](https://github.com/lucasell95), [Maciek](https://github.com/webglobepl), [Mateusz Narowski](https://github.com/mateusznarowski), [Maxime Bénard](https://github.com/MaximeBen), [Mickael Saidi](https://github.com/MikeFTV), [Nexory](https://github.com/Nexory), [Pascal Devif](https://github.com/Pascal-Devif), [@pierre-kiwik](https://github.com/pierre-kiwik) and [@riccardonovelli](https://github.com/riccardonovelli). Their first contributions are part of this release. Thank you and welcome!

{{< contributors-grid "30knees" "aomaxime" "arshidkv12" "axel-paillaud" "boo-code" "ChillCode" "cnavarro-prestashop" "Codencode" "denys202" "dylanpulver" "falydev" "gross-nvs" "Hlavtox" "Jeremie-Kiwik" "jolelievre" "Kaikina" "khushi-git-7" "LameuleFR" "lucasell95" "M0rgan01" "marsaldev" "mateusznarowski" "mattgoud" "matthieu-rolland" "MaximeBen" "MikeFTV" "nabhan06" "Nexory" "nicohery" "nicosomb" "Pascal-Devif" "pierre-kiwik" "PrestaEdit" "Prestaplugins" "Progi1984" "Quetzacoalt91" "riccardonovelli" "SebBareyre" "ShaiMagal" "tblivet" "Touxten" "webglobepl" / >}}
