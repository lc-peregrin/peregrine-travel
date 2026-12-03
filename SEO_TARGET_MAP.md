# SEO_TARGET_MAP.md — per-page on-page targets for Peregrin

For Claude Code's `seo` teammate. Grounded in peregrin/research/MARKET_RESEARCH.md. DROP THIS IN THE REPO ROOT so Claude Code can read it (it cannot read the Claude Project). Rules for every page:

* Title tag < 60 chars. Meta description < 155 chars. Exactly ONE H1.
* NO EM DASHES anywhere. Never the word "fake" (except warning against faked documents). Core noun "reservation"; "ticket" only in "ticket reservation" / "e-ticket".
* Every guide gets JSON-LD: Article + BreadcrumbList, plus FAQPage if it has an FAQ section.
* Country/topic guides not listed here (the overnight-generated ones) follow the COUNTRY TEMPLATE at the bottom; the `writer` teammate should extend this map for each new guide.

## Core pages

### / (homepage)

* Primary keyword: proof of onward travel · secondary: flight reservation for visa
* Intent: transactional
* Title: `Verifiable Flight Reservations for Visa & Onward Travel`
* Meta: `Get a genuine, verifiable flight reservation in minutes: a real airline booking with a PNR you can verify for visa, immigration, and onward-travel proof.`
* H1: `Get a verifiable flight reservation in minutes`
* Internal links: /blog · /blog/dummy-ticket-visa-application · /blog/flight-reservation-schengen-visa
* Schema: Organization + WebSite

### /blog (guide index)

* Primary keyword: proof of onward travel guides
* Intent: informational hub
* Title: `Proof of Onward Travel Guides by Country | Peregrin`
* Meta: `Practical, up-to-date guides on proof of onward travel, visas, and entry rules by country. Know exactly what to show at check-in and immigration.`
* H1: `Travel and visa guides`
* Internal links: the 3 pillar guides (dummy-ticket, flight-itinerary, digital-nomad)
* Schema: CollectionPage (or Blog) + BreadcrumbList

### /sample-reservation

* Primary keyword: sample flight reservation for visa
* Intent: evaluation
* Title: `See a Sample Flight Reservation (Real PNR) | Peregrin`
* Meta: `See exactly what a Peregrin reservation looks like: a real airline booking reference you can verify, formatted as proof for a visa and airline check-in.`
* H1: `A sample reservation`
* Internal links: / · /blog/dummy-ticket-visa-application
* Schema: WebPage

### /privacy

* Intent: utility (can be indexed; low priority)
* Title: `Privacy Policy | Peregrin`
* Meta: `How Peregrin collects, uses, and protects your personal information when you use our reservation service.`
* H1: `Privacy Policy`
* Schema: WebPage

## Pillar guides (highest commercial value)

### /blog/best-onward-ticket-services-2026

* Primary keyword: best onward ticket service
* Intent: commercial (comparison)
* Title: `Best Onward Ticket Services in 2026: Honest Comparison`
* Meta: `Seven onward ticket services compared on price, validity window and whether the reservation is real and verifiable, as of July 2026.`
* H1: `Best Onward Ticket Services in 2026`
* Internal links: /blog/peregrin-vs-onwardticket · /blog/dummy-ticket-visa-application · /blog/how-to-show-proof-of-onward-travel
* Schema: Article + FAQPage + BreadcrumbList
* Note: table-led, neutral, all competitor data dated 27 Jul 2026; "not stated" used where a site doesn't answer, never a negative claim.

### /blog/peregrin-vs-onwardticket

* Primary keyword: peregrin vs onwardticket
* Intent: commercial (branded comparison)
* Title: `Peregrin vs OnwardTicket: Compared Honestly (2026)`
* Meta: `Peregrin and OnwardTicket both sell onward travel reservations. Price, validity windows and verifiability compared side by side, as of July 2026.`
* H1: `Peregrin vs OnwardTicket (2026)`
* Internal links: /blog/best-onward-ticket-services-2026 · /blog/dummy-ticket-visa-application · /blog/onward-ticket-meaning
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-{argentina,chile,laos,egypt,taiwan,ecuador,panama,guatemala,south-africa,jordan} + /blog/proof-of-accommodation-for-visa

Published 2026-07-30 from the Cowork publish batch (peregrin-publish-batch-2026-07-30.zip). Titles
follow the country pattern `Proof of Onward Travel for X (2026)` (all < 60), metas < 155, H1 = the
guide's own heading, 3 cluster internal links each (regional neighbours + a pillar). Full values
transcribed in site/seo-targets.js.

### /blog/dummy-ticket-visa-application

* Primary keyword: dummy ticket for visa
* Intent: commercial
* Title: `Dummy Ticket for a Visa: The Legit Way (2026)`
* Meta: `"Dummy ticket" advice is often risky. Here's what embassies actually want and how to show a real, verifiable onward flight without buying one you may not use.`
* H1: `Dummy Ticket for a Visa Application: What It Really Means in 2026`
* Internal links: /blog/flight-itinerary-for-visa-application · /blog/flight-reservation-schengen-visa · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/flight-itinerary-for-visa-application

* Primary keyword: flight itinerary for visa application
* Intent: commercial
* Title: `Flight Itinerary for a Visa Application (2026)`
* Meta: `Visa forms often ask for a flight itinerary. Here's what it means, why not to buy the ticket first, and how to show a verifiable reservation instead.`
* H1: `Flight Itinerary for a Visa Application: The Safe Way in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/flight-reservation-schengen-visa · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/digital-nomad-visa-onward-travel

* Primary keyword: digital nomad visa proof of onward travel
* Intent: informational + commercial
* Title: `Digital Nomad Visas & Proof of Onward Travel (2026)`
* Meta: `Dozens of countries now offer nomad visas. Here's where proof of onward travel and entry checks fit, and how to cover them without buying a ticket.`
* H1: `Digital Nomad Visas and Proof of Onward Travel in 2026`
* Internal links: /blog/proof-of-onward-travel-thailand · /blog/proof-of-onward-travel-bali-indonesia · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/flight-reservation-schengen-visa

* Primary keyword: flight reservation for Schengen visa
* Intent: commercial
* Title: `Flight Reservation for a Schengen Visa (2026)`
* Meta: `Schengen embassies advise against buying a ticket before approval. Here's how to show a verifiable flight reservation for your Schengen visa instead.`
* H1: `Flight Reservation for a Schengen Visa: Why You Should Not Buy the Ticket Yet`
* Internal links: /blog/dummy-ticket-visa-application · /blog/flight-itinerary-for-visa-application · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

## Country / destination guides

### /blog/proof-of-onward-travel-thailand

* Keyword: proof of onward travel Thailand · Intent: informational-commercial
* Title: `Proof of Onward Travel for Thailand (2026)`
* Meta: `Thailand asks visa-exempt visitors for proof of onward travel. Here's what's required, how it's checked, and how to show it without buying a ticket.`
* H1: `Proof of Onward Travel for Thailand: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-vietnam · /blog/onward-ticket-philippines
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-vietnam

* Keyword: proof of onward travel Vietnam · Intent: informational-commercial
* Title: `Proof of Onward Travel for Vietnam (2026)`
* Meta: `Vietnam's e-visa is generous, but airlines still check for onward travel at the gate. Here's what you need and how to show it without buying a ticket.`
* H1: `Proof of Onward Travel for Vietnam: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-thailand · /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-bali-indonesia
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-bali-indonesia

* Keyword: proof of onward travel Bali · Intent: informational-commercial
* Title: `Proof of Onward Travel for Bali & Indonesia (2026)`
* Meta: `Flying to Bali? Indonesia and the airlines want proof of onward travel. Here's exactly what to show at check-in and immigration, without overspending.`
* H1: `Proof of Onward Travel for Bali and Indonesia: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-thailand · /blog/proof-of-onward-travel-vietnam · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/onward-ticket-philippines

* Keyword: onward ticket Philippines · Intent: informational-commercial
* Title: `Onward Ticket for the Philippines (2026)`
* Meta: `The Philippines rule airlines actually enforce: no onward ticket, no boarding. Here's what counts as proof and how to get it without buying a flight.`
* H1: `Onward Ticket for the Philippines: The Rule Airlines Actually Enforce in 2026`
* Internal links: /blog/proof-of-onward-travel-thailand · /blog/proof-of-onward-travel-vietnam · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-colombia

* Keyword: proof of onward travel Colombia · Intent: informational-commercial
* Title: `Proof of Onward Travel for Colombia (2026)`
* Meta: `Colombia is one of the places airlines really do deny boarding without onward proof. Here's what to show and how to do it without buying a ticket.`
* H1: `Proof of Onward Travel for Colombia: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-peru · /blog/proof-of-onward-travel-mexico · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-mexico

* Keyword: proof of onward travel Mexico · Intent: informational-commercial
* Title: `Proof of Onward Travel for Mexico (2026)`
* Meta: `Mexico and the airlines can ask for onward travel on arrival. Here's what's required, who gets asked, and how to show it without buying a ticket.`
* H1: `Proof of Onward Travel for Mexico: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-costa-rica · /blog/proof-of-onward-travel-colombia · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-costa-rica

* Keyword: proof of onward travel Costa Rica · Intent: informational-commercial
* Title: `Proof of Onward Travel for Costa Rica (2026)`
* Meta: `Costa Rica is famous for onward-travel checks at check-in. Here's what officers and airlines want and how to show it without buying a ticket you won't use.`
* H1: `Proof of Onward Travel for Costa Rica: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-mexico · /blog/proof-of-onward-travel-peru · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-japan

* Keyword: proof of onward travel Japan · Intent: informational-commercial
* Title: `Proof of Onward Travel for Japan (2026)`
* Meta: `Most visitors enter Japan visa-free, but airlines and immigration can still ask for a return or onward booking. Here's how to be ready without overspending.`
* H1: `Proof of Onward Travel for Japan: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-thailand · /blog/proof-of-onward-travel-vietnam · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-peru

* Keyword: proof of onward travel Peru · Intent: informational-commercial
* Title: `Proof of Onward Travel for Peru (2026)`
* Meta: `Peru and the airlines can ask for proof of onward travel. Here's what's required, where you'll be asked, and how to show it without buying a ticket.`
* H1: `Proof of Onward Travel for Peru: What You Actually Need in 2026`
* Internal links: /blog/proof-of-onward-travel-colombia · /blog/proof-of-onward-travel-costa-rica · /blog/dummy-ticket-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/onward-ticket-turkey

* Keyword: onward ticket Turkey · Intent: informational-commercial
* Title: `Onward Ticket for Turkey: What Airlines Check (2026)`
* Meta: `Turkey's e-visa is easy, but airlines can still ask for an onward ticket at check-in. Here's what counts and how to show it without buying a flight.`
* H1: `Onward Ticket for Turkey: What Airlines Actually Check in 2026`
* Internal links: /blog/flight-reservation-schengen-visa · /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

## COUNTRY TEMPLATE (for overnight-generated guides — writer teammate, extend this map)

* Slug: `proof-of-onward-travel-<country>` (or `onward-ticket-<country>` where that phrasing has more search)
* Keyword: `proof of onward travel <Country>` (or `onward ticket <Country>`)
* Title: `Proof of Onward Travel for <Country> (2026)` (keep < 60 chars)
* Meta (make it UNIQUE per country, < 155 chars, mention the country + a specific local angle so metas don't duplicate): `<Country> can ask for proof of onward travel at check-in and immigration. Here's what's required and how to show it without buying a ticket.`
* H1: `Proof of Onward Travel for <Country>: What You Actually Need in 2026`
* Internal links: the dummy-ticket pillar + 2 nearby/relevant country guides
* Schema: Article + FAQPage + BreadcrumbList

## SEO expansion rows (added 2026-07-25, in sync with seo-targets.js)

### /blog/proof-of-onward-travel-brazil

* Keyword: `proof of onward travel Brazil`
* Title: `Proof of Onward Travel for Brazil (2026)`
* Meta: `Brazil asks some travellers for an e-visa, and airlines check onward travel at the gate. Here's what proof of onward travel means for Brazil, and how.`
* H1: `Proof of Onward Travel for Brazil: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-colombia · /blog/proof-of-onward-travel-peru
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-cambodia

* Keyword: `proof of onward travel Cambodia`
* Title: `Proof of Onward Travel for Cambodia (2026)`
* Meta: `Cambodia is easygoing until an airline check-in desk isn't. Here's what proof of onward travel means for Cambodia and how to show it without fuss.`
* H1: `Proof of Onward Travel for Cambodia: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-vietnam · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-dubai

* Keyword: `proof of onward travel UAE Dubai`
* Title: `Proof of Onward Travel for Dubai (2026)`
* Meta: `Flying into Dubai or the UAE? Airlines check for return or onward travel at the gate. Here's what proof of onward travel means, who asks, and how to.`
* H1: `Proof of Onward Travel for the UAE and Dubai: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-morocco · /blog/proof-of-onward-travel-india
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-georgia

* Keyword: `proof of onward travel Georgia`
* Title: `Proof of Onward Travel for Georgia (2026)`
* Meta: `Georgia is famously easy to enter, but airlines can still ask for onward travel. Here's what proof of onward travel means for Georgia and how to show.`
* H1: `Proof of Onward Travel for Georgia: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/onward-ticket-turkey · /blog/proof-of-onward-travel-india
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-india

* Keyword: `proof of onward travel India`
* Title: `Proof of Onward Travel for India (2026)`
* Meta: `India's e-visa asks for return or onward travel, and airlines check at the gate. Here's what proof of onward travel means for India and how to show it.`
* H1: `Proof of Onward Travel for India: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-nepal · /blog/proof-of-onward-travel-sri-lanka
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-malaysia

* Keyword: `proof of onward travel Malaysia`
* Title: `Proof of Onward Travel for Malaysia (2026)`
* Meta: `Malaysia waves a lot of people in visa-free, but the airline flying you there can still ask for onward travel at check-in. Here's what to have ready.`
* H1: `Proof of Onward Travel for Malaysia: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-singapore · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-morocco

* Keyword: `proof of onward travel Morocco`
* Title: `Proof of Onward Travel for Morocco (2026)`
* Meta: `Morocco is visa-free for many, but airlines still check onward travel at the gate. Here's what proof of onward travel means for Morocco, and how to.`
* H1: `Proof of Onward Travel for Morocco: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-dubai · /blog/onward-ticket-turkey
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-nepal

* Keyword: `proof of onward travel Nepal`
* Title: `Proof of Onward Travel for Nepal (2026)`
* Meta: `Nepal offers visa on arrival for many, but airlines still check onward travel at the gate. Here's what proof of onward travel means for Nepal, and how.`
* H1: `Proof of Onward Travel for Nepal: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-india · /blog/proof-of-onward-travel-sri-lanka
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-singapore

* Keyword: `proof of onward travel Singapore`
* Title: `Proof of Onward Travel for Singapore (2026)`
* Meta: `Singapore is strict, and airlines flying you in are stricter. Here's what proof of onward travel means for Singapore and how to show it without stress.`
* H1: `Proof of Onward Travel for Singapore: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-malaysia · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-south-korea

* Keyword: `proof of onward travel South Korea`
* Title: `Proof of Onward Travel for South Korea (2026)`
* Meta: `South Korea uses a K-ETA for many visa-free visitors, but the airline can still ask for onward travel at check-in. Here's what to have ready before you.`
* H1: `Proof of Onward Travel for South Korea: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-japan · /blog/proof-of-onward-travel-vietnam
* Schema: Article + FAQPage + BreadcrumbList

### /blog/proof-of-onward-travel-sri-lanka

* Keyword: `proof of onward travel Sri Lanka`
* Title: `Proof of Onward Travel for Sri Lanka (2026)`
* Meta: `Sri Lanka's ETA and airline check-in can both ask for onward travel. Here's what proof of onward travel means for Sri Lanka and how to show it calmly.`
* H1: `Proof of Onward Travel for Sri Lanka: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/proof-of-onward-travel-india · /blog/proof-of-onward-travel-nepal
* Schema: Article + FAQPage + BreadcrumbList

### /blog/how-to-show-proof-of-onward-travel

* Keyword: `how to show proof of onward travel`
* Title: `How to Show Proof of Onward Travel (2026)`
* Meta: `Asked for proof of onward travel and not sure what to show? Here's how to show proof of onward travel at check-in and immigration, the honest way.`
* H1: `How to Show Proof of Onward Travel: A Calm, Practical Guide for 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/flight-itinerary-for-visa-application · /blog/proof-of-onward-travel-thailand
* Schema: Article + FAQPage + BreadcrumbList

### /blog/onward-ticket-meaning

* Keyword: `onward ticket meaning`
* Title: `What an Onward Ticket Means (2026)`
* Meta: `What does 'onward ticket' actually mean? Here's the plain-English definition, when airlines and borders ask for one, and how to show it without wasting.`
* H1: `Onward Ticket Meaning: What It Actually Is and When You Need One in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/how-to-show-proof-of-onward-travel · /blog/flight-itinerary-for-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/onward-ticket-schengen-visa

* Keyword: `onward ticket for a Schengen visa`
* Title: `Onward Ticket for a Schengen Visa (2026)`
* Meta: `A Schengen visa needs proof you'll leave. Here's what an onward ticket for a Schengen visa really means, who checks it, and how to show it without.`
* H1: `Onward Ticket for a Schengen Visa: What You Actually Need in 2026`
* Internal links: /blog/flight-reservation-schengen-visa · /blog/dummy-ticket-visa-application · /blog/flight-itinerary-for-visa-application
* Schema: Article + FAQPage + BreadcrumbList

### /blog/return-flight-ticket-for-visa-application

* Keyword: `return flight ticket for visa application`
* Title: `Return Flight Ticket for a Visa (2026)`
* Meta: `Most visa applications ask for a return or onward flight, but almost none want you to buy one before approval. Here's what they really mean, and how to.`
* H1: `Return Flight Ticket for a Visa Application: What You Actually Need in 2026`
* Internal links: /blog/dummy-ticket-visa-application · /blog/flight-itinerary-for-visa-application · /blog/flight-reservation-schengen-visa
* Schema: Article + FAQPage + BreadcrumbList

