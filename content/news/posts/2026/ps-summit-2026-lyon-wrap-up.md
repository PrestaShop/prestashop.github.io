---
layout: post
title: "PS Summit 2026 in Lyon: a wrap-up"
subtitle: "Two days with the PrestaShop and Sylius communities, in pictures: the keynote, the talks, the expo and the people who made it happen."
date: 2026-12-22
authors: [ marsaldev ]
icon: icon-leaf
opengraph_image: /assets/images/2026/12/ps-summit-2026-lyon-wrap-up.jpg
twitter_image: /assets/images/2026/12/ps-summit-2026-lyon-wrap-up.jpg
tags: [news, event, community]
---

On November 4 and 5, the PrestaShop and Sylius communities met at the Centre de Congrès de Lyon for the very first **PS Summit powered by PrestaShop & Sylius**. **More than 500 developers, agencies, partners and merchants** joined us for a day of hands-on work, a day of talks on two stages, and plenty of conversations in between.

Here is a look back at the event, session by session.

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-auditorium.jpg" alt="The auditorium of the Centre de Congrès de Lyon during PS Summit 2026">
  <figcaption style="font-size: 0.875em; color: #6c757d;">A full auditorium for the opening of PS Summit 2026</figcaption>
</figure>

## Day 1: workshop and hackathon

The Summit started on Wednesday, November 4 with a day called "Cross the aisle". In the morning, PrestaShop developers learned the foundations of Sylius with **Gracjan Józefczyk**, Sylius Academy creator at BitBag, while Sylius developers dived into PrestaShop with [Krystian Podemski](https://www.linkedin.com/in/krystian-podemski/), VP Technology at PrestaShop.

In the afternoon, everyone came together for a hackathon: two parallel teams, each building a similar feature in Sylius and in PrestaShop. A few dozen developers took part. There were no winners in the end: everyone went home with a pin.

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-day-1.jpg" alt="Developers with their laptops open during the first day of PS Summit 2026, with the Symfony profiler on the projector screen">
  <figcaption style="font-size: 0.875em; color: #6c757d;">Laptops open on day 1</figcaption>
</figure>

## Day 2: the conference

### Opening keynote

[Mikołaj Król](https://www.linkedin.com/in/bitbager/), CEO of PrestaShop and Sylius, opened the conference with one message: PrestaShop has a plan, and the group is investing in both platforms for the long term. The keynote came with several announcements:

* **PrestaShop Payments**, a new payment solution designed by PrestaShop and built on PayPal's infrastructure. Cards, PayPal, Apple Pay, Google Pay and local European payment methods, all managed from the back office you already use. PrestaShop designs the solution, sets the pricing and becomes your main point of contact, and 30% of PrestaShop's tech and R&D effort is now dedicated to it. It will be available to all merchants in early 2027, and agencies and merchants can already [request early access](https://www.prestashop.com/prestashop-payments). Read [the full announcement](https://prestashop.com/blog/news/prestashop-payments-announcement/).
* **Solenne**, a new Sylius distribution for B2C stores, joining Elesto (B2B) and Dafré (marketplaces). Sylius also released **B2B Kit 4.0**, and its One-Page Checkout is now free for everyone.
* **AI in the back office** on both platforms: on PrestaShop, Ask AI answers questions about your store and asks for your permission before it does anything.
* **A new telemetry project** to replace CloudSync on PrestaShop: less data, more transparency, and only what is really needed.
* **Sylius 3 and PrestaShop 10** will be built with the developer communities, while they are being designed. For PrestaShop 10, it starts with upgrades: we are building AI-powered tools to help move stores from old versions of PrestaShop to new ones (the first one is already available, see below).

<div style="display: flex; flex-wrap: wrap; justify-content: space-around;">
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-keynote.jpg" alt="Mikołaj Król on stage during the opening keynote">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Mikołaj Król during the opening keynote</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-prestashop-payments.jpg" alt="The PrestaShop Payments early access QR code on screen behind the PS Summit lectern">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Early access to PrestaShop Payments, one QR code away</figcaption>
  </figure>
 </div>
</div>

### PrestaShop's upgrade nightmare: a thing of the past

Right after the keynote, **Olivier Binet**, Managing Director of PrestaShop, took on the topic every PrestaShop agency knows too well: upgrades. The starting point was a real store, dessinoriginal.com, the second shop ever built on PrestaShop, online since 2007 and still running PrestaShop 1.6. The session ended with a live demo of the AI-powered upgrade tooling the team was building, and that tooling is now live: the [PrestaShop Upgrade Toolbox](https://github.com/PrestaShopCorp/PrestaShop-Upgrade-Toolbox/) is a set of AI agent skills that walk you through moving a PrestaShop 1.6 or 1.7 shop to PrestaShop 9, from the audit to the cutover. It works with Claude Code, Cursor, Codex and Gemini CLI.

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; max-height: 800px; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-upgrade-nightmare.jpg" alt="On stage during the upgrade session, with a slide about dessinoriginal.com, the second shop ever built on PrestaShop">
  <figcaption style="font-size: 0.875em; color: #6c757d;">dessinoriginal.com: on PrestaShop since 2007, still on 1.6</figcaption>
</figure>

### New risks, new opportunities: how AI is reshaping security at PrestaShop

**Cyril Navarro**, Senior Engineering Manager, and **Matthieu Rolland**, Developer and Core Security Lead at PrestaShop, were joined by **Clotaire Renaud**, CTO of 202 ecommerce and long-time partner on security. They explained how AI changes both sides of the job: attackers need less effort to find a vulnerability and can probe stores far more systematically, while the security team now receives AI-generated vulnerability reports that a human still has to read, check and answer. They also covered the opportunities AI opens up on the defense side.

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-ai-security.jpg" alt="The AI and security session on stage, with the slide Act 1: New risks">
  <figcaption style="font-size: 0.875em; color: #6c757d;">Act 1: new risks</figcaption>
</figure>

### Ask AI, live from the shop

**Paule Morizot**, Head of Product at PrestaShop, and **Anatole Rozan**, co-founder and CEO of Ma Coque, ran Ask AI live on the Ma Coque store. Ask AI is PrestaShop's own AI assistant in the back office: you ask it a question about your store, and it answers; you ask it to do something, and it asks for your permission first.

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-ask-ai.jpg" alt="The Ask AI live demo with Ma Coque on stage">
  <figcaption style="font-size: 0.875em; color: #6c757d;">The Ask AI live demo with Ma Coque</figcaption>
</figure>

### More sessions

The program also covered agentic commerce, B2B, payments and checkout, AI tooling for developers, and the future of Sylius. All the talks:

* **Stripe – Agentic Commerce: Under the Hood**, by Dimitri Mouillard (Stripe)
* **What 2.0 Taught Us About Sylius 3.0**, by the Sylius team, to start the conversation on Sylius 3 with the community
* **10,000 PrestaShop stores, zero fake humans: How our robot learned to help devs?**, by Magdalena Paciorek (cyber_Folks)
* **Discussion panel: B2B eCommerce with PrestaShop & Sylius**, with Łukasz Janik (Waynet), Krystian Podemski (PrestaShop), Przemysław Połeć (Sylius) and Radosław Żurawski (Cyber_Pixel Group)
* **Hands-On Sylius Stack**, by Stephan Hochdörfer (bitExpert)
* **Shoppers Spend Smarter. Is Your Checkout Keeping Up?**, by Guillaume Demier (PayPal)
* **When E-commerce Becomes Healthcare**, by Gracjan Józefczyk (BitBag) and Alexandru Dan Olaru
* **Why do most customers only buy once?**, on how lifecycle automation turns one-time buyers into loyal customers, by Konrad Kempiński (GetResponse)
* **Your AI Knows PHP. But Does It Know Your Sylius Project?**, by Michał Pysiak (Sylius)
* **Merchants round table: How PrestaShop Helps Accelerate My Business**, hosted by Angelo Aouad (PrestaShop) with Love Radius, Chausséa, VET Sécurité, Ma Coque and Durance
* **Rockstar features in PrestaShop & Sylius**, with Loïc Caillieux (Emagma), Jérôme Gimbert (Soledis) and Paule Morizot (PrestaShop)
* **From checkout to returns: building a delivery experience that converts**, by Léa Crouzevialle and Bas Smeulders (Sendcloud)
* **Building a Successful B2B E-commerce Project on Elesto**, by Antoine Plus and Ozkan Topcan (Hello Pomelo)

<div style="display: flex; flex-wrap: wrap; justify-content: space-around;">
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-stripe-agentic-commerce.jpg" alt="Stripe's agentic commerce session">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Agentic commerce, under the hood</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-robot-for-devs.jpg" alt="The cyber_Folks session about a robot trained on 10,000 PrestaShop stores">
    <figcaption style="font-size: 0.875em; color: #6c757d;">10,000 PrestaShop stores, zero fake humans</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-sylius-3.jpg" alt="The Sylius 3.0 session">
    <figcaption style="font-size: 0.875em; color: #6c757d;">What 2.0 taught us about Sylius 3.0</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-b2b-panel.jpg" alt="The B2B eCommerce discussion panel">
    <figcaption style="font-size: 0.875em; color: #6c757d;">The B2B eCommerce panel</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-sylius-stack.jpg" alt="The Hands-On Sylius Stack session, with code on screen">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Hands-On Sylius Stack</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-paypal-checkout.jpg" alt="PayPal's session about checkout">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Is your checkout keeping up?</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-healthcare.jpg" alt="The When E-commerce Becomes Healthcare session">
    <figcaption style="font-size: 0.875em; color: #6c757d;">When e-commerce becomes healthcare</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-getresponse.jpg" alt="GetResponse's session about lifecycle automation">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Turning one-time buyers into loyal customers</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-sylius-ai.jpg" alt="The session about AI tools for Sylius projects">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Your AI knows PHP, but does it know your Sylius project?</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-merchants-round-table.jpg" alt="The merchants round table on the main stage">
    <figcaption style="font-size: 0.875em; color: #6c757d;">The merchants round table</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-rockstar-features.jpg" alt="The Rockstar features in PrestaShop and Sylius session">
    <figcaption style="font-size: 0.875em; color: #6c757d;">Rockstar features in PrestaShop & Sylius</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-sendcloud.jpg" alt="Sendcloud's session about delivery experience">
    <figcaption style="font-size: 0.875em; color: #6c757d;">From checkout to returns</figcaption>
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-elesto-b2b.jpg" alt="Hello Pomelo's session about a B2B project on Elesto">
    <figcaption style="font-size: 0.875em; color: #6c757d;">A B2B project on Elesto</figcaption>
  </figure>
 </div>
</div>

All sessions were recorded, and we will share the videos later on. Stay tuned!

## The expo

Between the talks, more than 40 exhibitors welcomed attendees on their booths, and the PrestaShop and Sylius teams were around all day to answer questions.

<div style="display: flex; flex-wrap: wrap; justify-content: space-around;">
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-expo-prestashop.jpg" alt="The PrestaShop team at the PrestaShop booth">
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-expo-sylius.jpg" alt="Attendees at the Sylius booth">
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-expo-bitbag.jpg" alt="Attendees at the BitBag booth">
  </figure>
 </div>
 <div style="flex: 1 1 48%; margin: 1%;">
  <figure style="text-align: center;">
    <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-expo-stripe.jpg" alt="Attendees at the Stripe booth">
  </figure>
 </div>
</div>

## The first PrestaShop Community Awards

At the end of the day, the main stage also hosted the very first PrestaShop Community Awards, to thank the contributors, agencies, partners and advocates who stood out this year. Meet all the winners in [our dedicated article](/news/2026/ps-summit-2026-prestashop-community-awards/).

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-awards.jpg" alt="Winners of the Community Awards on stage at PS Summit 2026">
  <figcaption style="font-size: 0.875em; color: #6c757d;">Community Awards winners on stage</figcaption>
</figure>

## Thank you to our sponsors

The PS Summit would not have been possible without our sponsors. A big thank you to all of them!

**Platinum sponsors**

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 2rem; margin: 1.5rem 0;">
  <a href="https://www.ps-summit.com/en/partner/fe3c7120-d068-f111-8fcb-6045bd954326/paypal" target="_blank" rel="noopener"><img style="max-height: 50px; max-width: 180px;" src="/assets/images/2026/12/ps-summit-sponsor-paypal.png" alt="PayPal"></a>
  <a href="https://www.ps-summit.com/en/partner/ae6f78eb-c1aa-f111-9b33-000d3a20628d/bitbag" target="_blank" rel="noopener"><img style="max-height: 50px; max-width: 180px;" src="/assets/images/2026/12/ps-summit-sponsor-bitbag.png" alt="BitBag"></a>
  <a href="https://www.ps-summit.com/en/partner/abcd9fdd-16a5-f111-9b32-000d3a20b1f9/sendcloud" target="_blank" rel="noopener"><img style="max-height: 50px; max-width: 180px;" src="/assets/images/2026/12/ps-summit-sponsor-sendcloud.png" alt="Sendcloud"></a>
  <a href="https://www.ps-summit.com/en/partner/6d6686cf-30b8-f111-a6a9-000d3a20bbba/get-response" target="_blank" rel="noopener"><img style="max-height: 50px; max-width: 180px;" src="/assets/images/2026/12/ps-summit-sponsor-getresponse.svg" alt="GetResponse"></a>
</div>

**Gold sponsors**

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 2rem; margin: 1.5rem 0;">
  <a href="https://www.ps-summit.com/en/partner/2c2d0e49-3bc2-f111-bf5b-000d3a20cb52/stripe" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-stripe.png" alt="Stripe"></a>
  <a href="https://www.ps-summit.com/en/partner/495b09f9-4ea1-f111-9b33-000d3a203d8e/mollie" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-mollie.png" alt="Mollie"></a>
  <a href="https://www.ps-summit.com/en/partner/6fe0bfaa-e1b8-f111-a6a9-000d3a20bbba/store-commander" target="_blank" rel="noopener"><img style="max-height: 60px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-store-commander.png" alt="Store Commander"></a>
  <a href="https://www.ps-summit.com/en/partner/872482d0-f1ad-f111-9b33-000d3a20628d/shippingbo" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-shippingbo.png" alt="Shippingbo"></a>
  <a href="https://www.ps-summit.com/en/partner/68ac98b5-7cb3-f111-a6a7-000d3a20b67c/soledis" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-soledis.png" alt="Soledis"></a>
  <a href="https://www.ps-summit.com/en/partner/8de5a1a4-97b2-f111-a6a7-000d3a20b67c/cawl" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-cawl.png" alt="CAWL"></a>
  <a href="https://www.ps-summit.com/en/partner/26995dde-15a5-f111-9b32-000d3a20b1f9/77-24" target="_blank" rel="noopener"><img style="max-height: 40px; max-width: 140px;" src="/assets/images/2026/12/ps-summit-sponsor-77-24.svg" alt="77-24"></a>
</div>

**Silver sponsors**: 202 ecommerce, ACSEO, Airwallex, Alsendo, Atoo Next, BoostMyShop, Cartmelai, Centric Shoppingfeed, Connectif, Cyllene, DATASOLUTION, Emagma, Ergonode, Evolutive, MaPS System, Mintfull Agency, OpenSi, Pimcore, Positive, Prestarock, Société des Avis Garantis, SQLI, Synolia, Vaisonet and Waays.

**Bronze sponsors**: bitExpert, Doofinder, EcomiZ, Kiwik, Motive and Weeby.

You can learn more about each of them on the [PS Summit partners page](https://www.ps-summit.com/en/partners).

## See you next time

Thank you to everyone who came to Lyon: the speakers who shared their experience on stage, the workshop and hackathon participants, the exhibitors, the volunteers, and the PrestaShop and Sylius teams who organized the event.

The next edition is already in the works. Stay tuned, we will share more about it soon!

<figure style="text-align: center;">
  <img style="max-width: 100%; height: auto; border-radius: 0.25rem;" src="/assets/images/2026/12/ps-summit-wrap-up-group-photo.jpg" alt="Group photo on the PS Summit 2026 stage">
  <figcaption style="font-size: 0.875em; color: #6c757d;">See you at the next PS Summit!</figcaption>
</figure>

*Want to [get involved](https://www.prestashop-project.org/get-involved/) in the PrestaShop project? See ways you can contribute!*

*If you have questions, you are welcome to join the [project's Slack](https://www.prestashop-project.org/slack/).*
