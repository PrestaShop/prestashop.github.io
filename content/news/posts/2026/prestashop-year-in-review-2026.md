---
layout: post
title: "PrestaShop 2026: Year in Review"
subtitle: "Two minor releases, a new default theme, AI in the back office, and our first PS Summit: a look back at the year."
date: 2026-12-28
authors: [ marsaldev ]
icon: icon-calendar
image: /assets/images/2026/12/year-in-review-2026_1534x424.png
opengraph_image: /assets/images/2026/12/year-in-review-2026_1200x628.png
twitter_image: /assets/images/2026/12/year-in-review-2026_1024x512.png
tags: [community, news, year-in-review]
---

A year ago, we closed 2025 with PrestaShop 9 freshly released and the promise of a busy 2026. The promise was kept. This year we shipped **two minor versions**, made **Hummingbird 2** the default theme, brought **One Page Checkout**, **Extra Properties** and an **AI assistant** into the core, and met more than 500 of you in Lyon for the very first **PS Summit**.

Let's take a month-by-month look at the milestones that shaped 2026.

{{< toc >}}

## January: PrestaShop 9.1 enters beta

The year started with the [PrestaShop 9.1 Beta]({{< relref "/news/releases/prestashop-9-1-beta1" >}}), the first chance to try three big changes: Hummingbird 2 as the new default theme, multi-carrier shipping, and a redesigned discount system.

To explain the two features in depth, we published [Improved Discounts System in PrestaShop 9.1]({{< relref "/news/posts/2026/improved-discounts-system" >}}) and [Introducing Shipments]({{< relref "/news/posts/2026/introducing-shipments" >}}), which moves the center of gravity of order management from the carrier to the shipment.

We also started a blog series on the filmed sessions of the [PrestaShop Developer Conference 2025]({{< relref "/news/posts/2026/prestashop-developer-conference-2025-keynote-sessions" >}}): [modern development and architecture]({{< relref "/news/posts/2026/developer-conference-2025-filmed-modern-development-architecture" >}}), [AI and productivity]({{< relref "/news/posts/2026/developer-conference-2025-film-AI-productivity" >}}), and [developer enablement and growth]({{< relref "/news/posts/2026/prestashop-developer-conference-2025-developer-enablement-and-growth" >}}).

## February: maintenance and a theme guide

February opened with two maintenance releases, [PrestaShop 9.0.3]({{< relref "/news/releases/prestashop-9-0-3-maintenance-release" >}}) and [8.2.4]({{< relref "/news/releases/prestashop-8-2-4-maintenance-release" >}}), and the last episode of the DevCon series, on [community and security]({{< relref "/news/posts/2026/prestashop-developer-conference-2025-filmed-community-security" >}}).

Behind the scenes, we [cleaned up old branches]({{< relref "/news/posts/2026/cleaning-old-branches" >}}) in the main repository, and the theme team published [Hummingbird v2: Architecture, Best Practices, and Contribution Guide]({{< relref "/news/posts/2026/hummingbird-v2-architecture-best-practices-contribution" >}}), the reference for anyone building on the new default theme.

## March: PrestaShop 9.1 is here

March was the busiest month of the first half of the year, with 372 pull requests merged across the project.

![PrestaShop 9.1](/assets/images/2026/03/PrestaShop-91-2000x553.png)

After a [Release Candidate]({{< relref "/news/releases/prestashop-9-1-rc1" >}}) on March 5, [PrestaShop 9.1]({{< relref "/news/releases/prestashop-9-1-0-available" >}}) was released on March 23. Its headline is **Hummingbird 2.0**, the new default front office theme: modern, fast, and built with European Accessibility Act compliance in mind. It also introduced multi-carrier shipping and the improved discounts as experimental features, PHP 8.5 support, new CLI commands and new hooks. On the same day, [8.2.5]({{< relref "/news/releases/prestashop-8-2-5-maintenance-release" >}}) shipped for the 8.2 branch.

A few other highlights of the month:

* On March 12, developers from across PrestaShop's tech teams held an [AI-powered hackathon]({{< relref "/news/posts/2026/ai-powered-api-hackathon-14-endpoints-one-day" >}}) and created **14+ Admin API endpoints in a single day**, plus a reusable Claude Code skill to create endpoints faster.
* We introduced the [example-modules repository]({{< relref "/news/posts/2026/discover-example-modules" >}}), more than 20 small modules that each show one technique in working code.
* The [Update Assistant](https://github.com/PrestaShop/autoupgrade) shipped [version 7.6.0](https://github.com/PrestaShop/autoupgrade/releases/tag/v7.6.0), with module compatibility checks.
* We announced the [retirement of the legacy translation platform]({{< relref "/news/posts/2026/sunsetting-translations-for-legacy-prestashop-versions" >}}) for PrestaShop 1.6 and older, on April 1.

On March 26, Friends of Presta gathered the community in Issy-les-Moulineaux for the first [Ecommerce Open Source Summit (EO2S)]({{< relref "/news/posts/2026/Ecommerce-Open-Source-Summit-2026-wrapup" >}}), the new name of FOP Days, with a wider scope.

![EO2S 2026 main room](/assets/images/2026/03/MainRoomEO2S.jpg)

And on March 31, the [first Live Update of the year]({{< relref "/news/public-oss-demo/2026/live-update-march-2026" >}}) was a special edition: [Mikołaj Król](https://www.linkedin.com/in/bitbager/) (CEO), [Damian Murawski](https://www.linkedin.com/in/damian-murawski/) (COO) and [Olivier Binet](https://www.linkedin.com/in/olivierbinet/) answered community questions together for the first time since PrestaShop's acquisition, and we gave a first look at One Page Checkout.

## April: a critical fix and a heads-down month

On April 28, we released [PrestaShop 9.1.1]({{< relref "/news/releases/prestashop-9-1-1-security-release" >}}) and [8.2.6]({{< relref "/news/releases/prestashop-8-2-6-security-release" >}}) to fix a critical stored XSS vulnerability in the back office Customer Service view.

The rest of April was heads-down work: One Page Checkout, the new pricing engine, and an AI pre-review workflow on pull requests all kept moving forward.

## May: teaching AI to speak PrestaShop

AI assistants are only as good as what they know about a project. In [Teaching AI to speak PrestaShop]({{< relref "/news/posts/2026/teaching-ai-to-speak-prestashop" >}}), we explained how **Repository Intelligence** makes the project's conventions readable by every AI tool, so that they stop suggesting patterns from PrestaShop 1.7.

We were also interviewed by the OSPO Alliance about how we [turn community energy into impact]({{< relref "/news/posts/2026/PrestaShop-ospo-alliance-turning-community-energy-into-impact" >}}), through Calls for Contributions and the Wall of Fame.

On the release side, [PrestaShop 9.1.2]({{< relref "/news/releases/prestashop-9-1-2-maintenance-release" >}}) was the first regular maintenance release of the 9.1 branch, quickly followed by [9.1.3]({{< relref "/news/releases/prestashop-9-1-3-maintenance-release" >}}) for the upstream Symfony and Twig security releases.

And at the end of the month, we opened the [Call for Papers for PS Summit 2026]({{< relref "/news/posts/2026/ps-summit-2026-call-for-papers-open" >}}).

## June: security, an award, and a Figma file

In early June, we published a [security update for the Faceted Search module]({{< relref "/news/posts/2026/security-update-faceted-search-module-ps-facetedsearch" >}}) (v4.0.4), and released [PrestaShop 9.1.4 and 8.2.7]({{< relref "/news/releases/prestashop-9-1-4-and-8-2-7-available" >}}) so that new installations ship with the patched module.

At the same time, we were in Paris-Châtillon for [OW2con'26]({{< relref "/news/posts/2026/OW2con26-open-source-conversations-PrestaShop" >}}) as Gold Sponsor, where PrestaShop received an **OW2 Best Project Award** in the community category.

![PrestaShop receives the OW2 Best Project Award](/assets/images/2026/06/OW2Con26Award.jpeg)

To close the month, Hummingbird v2 got its [official public Figma file]({{< relref "/news/posts/2026/hummingbird-official-figma-file" >}}), with components, tokens and layouts for designers and theme developers.

## July: PrestaShop 9.2 Beta

July had a clear arc: registrations for [PS Summit in Lyon]({{< relref "/news/posts/2026/ps-summit-2026-lyon-registrations-call-for-papers-workshops" >}}) opened on July 2, [PrestaShop 9.2 entered feature freeze]({{< relref "/news/releases/prestashop-9-2-feature-freeze" >}}) on July 9, and the [9.2 Beta]({{< relref "/news/releases/prestashop-9-2-beta1" >}}) arrived on July 22.

The beta came with three of the most requested features of recent years, each with its own article:

* [One Page Checkout]({{< relref "/news/posts/2026/introducing-one-page-checkout" >}}), the native `ps_onepagecheckout` module that brings the whole checkout onto a single page.
* [Extra Properties]({{< relref "/news/posts/2026/extra-properties-custom-data-fields" >}}), a native way to attach custom data fields to any entity, with multistore, multilang, Back Office, Front Office and Admin API support, and no overrides.
* **Ask AI**, a conversational assistant right inside the back office.

![One Page Checkout](/assets/images/2026/07/OPC1.png)

With 434 pull requests merged, July was the most active month of the year. A big part of it was a maintenance sweep across the native modules led by [@Progi1984](https://github.com/Progi1984), adding PrestaShop 9.2 support and extending PHP compatibility from 7.2 to 8.5.

## August: closing the 9.1 line

August is traditionally quieter, but not empty. On August 18, [PrestaShop 9.1.5]({{< relref "/news/releases/prestashop-9-1-5-security-release" >}}) and [8.2.8]({{< relref "/news/releases/prestashop-8-2-8-security-release" >}}) fixed five vulnerabilities reported through coordinated disclosure. 9.1.5 also brought around a hundred bug fixes and closed the 9.1.x line before 9.2.

## September: PrestaShop 9.2 is here

In the space of nine days, we published the [9.2 Release Candidate]({{< relref "/news/releases/prestashop-9-2-rc1" >}}) and then, on September 30, [PrestaShop 9.2]({{< relref "/news/releases/prestashop-9-2-0-available" >}}).

![PrestaShop 9.2](/assets/images/2026/09/1534x434_9.2.png)

PrestaShop 9.2 brings One Page Checkout, Ask AI (powered by the PrestaShop MCP Server, with the AI provider of your choice) and Extra Properties into the stable release. It also ships PrestaShop Automation with Klaviyo in the Classic edition, Hummingbird 2.1.2, and another batch of back office pages migrated to Symfony: Countries, Merchandise Return, Hook a module, Quick Access, Email body translations and Tax rules.

## October: consolidation and a PHP alert

With 9.2 out of the door, October was a month of consolidation. The Admin API took a big step towards maturity: its conventions were written down in an ADR, every endpoint now requires a scope, and the missing Product endpoints were added. The core and `ps_apiresources` repositories also started shipping AI context files, so that AI assistants contributing to the codebase follow the same rules as the maintainers.

We also welcomed a new project committer: Benjamin Bendaoui ([@LameuleFR](https://github.com/LameuleFR)), after a series of performance improvements in the core and the faceted search.

On October 21, two critical vulnerabilities were fixed in PHP itself. We published [what PrestaShop users need to know]({{< relref "/news/posts/2026/php-security-updates-october-2026" >}}) the same day, with the PHP versions to update to.

## November: PS Summit in Lyon

November started with [PrestaShop 9.2.1]({{< relref "/news/releases/prestashop-9-2-1-security-release" >}}) and [8.2.9]({{< relref "/news/releases/prestashop-8-2-9-security-release" >}}), two security releases fixing vulnerabilities reported through coordinated disclosure. A few weeks later, we followed up with a [security hygiene checklist]({{< relref "/news/posts/2026/security-hygiene-for-prestashop-stores" >}}) to protect everything around the store: WAF, Back Office lockdown, database isolation, backups and more.

![PS Summit 2026 opening keynote](/assets/images/2026/12/ps-summit-wrap-up-keynote.jpg)

On November 4 and 5, more than 500 developers, agencies, partners and merchants met at the Centre de Congrès de Lyon for the first **PS Summit powered by PrestaShop & Sylius**. The opening keynote by Mikołaj Król came with several announcements, including **PrestaShop Payments**, a payment solution designed by PrestaShop and built on PayPal's infrastructure, coming to all merchants in early 2027, a new telemetry project to replace CloudSync, and a PrestaShop 10 that will be designed together with the developer community, starting with AI-powered upgrade tools. Relive the two days in our [PS Summit wrap-up]({{< relref "/news/posts/2026/ps-summit-2026-lyon-wrap-up" >}}).

The main stage also hosted the [first PrestaShop Community Awards]({{< relref "/news/posts/2026/ps-summit-2026-prestashop-community-awards" >}}), to thank the contributors, agencies, partners and advocates who stood out this year.

## December: AI that reads the docs, and a critical fix

December opened with the [DevDocs MCP server]({{< relref "/news/posts/2026/devdocs-mcp-server" >}}): add it to your AI assistant once, and it can search and read the official PrestaShop 9 documentation instead of guessing.

On December 17, we released [PrestaShop 9.2.2]({{< relref "/news/releases/prestashop-9-2-2-maintenance-release" >}}), the first regular maintenance release of the 9.2 branch, with nearly two hundred merged pull requests and **one critical security fix** for shops running with debug mode enabled. For the first time, we [announced the critical fix a few days in advance]({{< relref "/news/releases/prestashop-9-2-2-upcoming-security-release" >}}), so that merchants and agencies could plan the update.

On `develop`, PrestaShop 9.3 keeps taking shape, with more pages migrated to Symfony and PHP 8.6 support.

## 2026 in numbers

* **2 minor versions**: [PrestaShop 9.1]({{< relref "/news/releases/prestashop-9-1-0-available" >}}) and [PrestaShop 9.2]({{< relref "/news/releases/prestashop-9-2-0-available" >}}).
* **14 patch releases**: 9.0.3, 9.1.1 to 9.1.5, 9.2.1 and 9.2.2 on the 9 branch, and 8.2.4 to 8.2.9 on the 8.2 branch.
* **3,251 pull requests merged** across the project repositories from January to November.
* **133 contributors** who had at least one pull request merged over the same period.
* **3 events** where we met the community: EO2S in Paris, OW2con'26 in Paris-Châtillon, and PS Summit in Lyon.

## Thank you!

2026 has been the year PrestaShop 9 grew up. Hummingbird 2 became the default theme, One Page Checkout and Extra Properties answered requests that are years old, and AI moved from experiments to tools you can use every day: Ask AI in the back office, Repository Intelligence in the codebase, and the DevDocs MCP server in your editor.

None of this would have been possible without you. Thank you to everyone who wrote code, reviewed pull requests, tested betas and release candidates, reported vulnerabilities responsibly, answered questions, or joined us in Paris and Lyon.

2027 is already taking shape, with PrestaShop 9.3, PrestaShop Payments, and the first steps towards PrestaShop 10, built with the community. If you want to take part, join the conversation on [Slack](https://www.prestashop-project.org/slack/) and [GitHub Discussions](https://github.com/PrestaShop/PrestaShop/discussions), or pick an issue and send your first pull request.

Happy New Year from all of us at PrestaShop!
