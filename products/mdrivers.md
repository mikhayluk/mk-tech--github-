# MDrivers — digital waybill and delivery control

> **The waybill and every delivery — on the driver's phone and the dispatcher's screen**

MDrivers guides the driver from the vehicle QR code to the end of the shift: a route by retail chain and receiving window, check-ins at every stop, short deliveries with a photo of the report. In the evening, a waybill for each vehicle lands in your accounting system on its own.

**[Product page](https://mk-tech.space/products/mdrivers/en/)** · [Book a 30-minute demo](https://mk-tech.space/book/?p=general) · [Products catalogue](https://mk-tech.space/products/)

- Works offline
- Waybills go to accounting automatically
- Android and iOS

## The problem

**Once the truck leaves, the company knows only what the driver tells it by evening**

Each delivery looks fine on its own. The losses show up when you add up a month of trips.

- **Paper waybills** — The driver fills in a form, the dispatcher retypes it into the accounting system. Odometer and mileage errors surface during the fuel reconciliation, not on the day of the trip.
- **Delivering in the dark** — The dispatcher learns where the truck is and what happened at a stop from a phone call. The customer asks about the order before the company knows anything.
- **Short deliveries without proof** — The short-delivery or return report stays in the cab. A week later the chain disputes it and there is nothing to back it up.
- **Nobody measures idle time** — Nobody knows how long the truck waits to unload at each chain. So routes are planned by guesswork.

## Modules

Four steps every shift goes through.

### 1. Start the shift with the vehicle QR

The driver scans the vehicle's QR code. MDrivers loads the route, the shipping manifest, the vehicle's documents and service status, and records the odometer. The shift starts only after the server confirms it.

- Vehicle by QR, no picking from a list
- Documents and service checked before departure
- The dispatcher sees the start that same minute

### 2. Route and stops by retail chain

Stops are grouped by chain, with weight, number of pieces and receiving window. The driver taps “Arrived” and “Delivered”, and MDrivers counts the time at every stop.

- Receiving windows and stop order
- Route map inside the app
- Idle time at each stop counted automatically

### 3. Short delivery, return, refusal

If something goes wrong at a stop, the driver picks the reason, enters the number of pieces and photographs the report. The dispatcher is notified at once, and the report is stored with the delivery.

- Report photo is mandatory
- Dispatcher alert in the same minute
- Proof for disputes with the chain

### 4. Close the shift and the waybill

The driver enters the odometer on return. MDrivers checks that the server has every check-in and creates a waybill for each vehicle. The waybill goes to your accounting system on its own.

- A waybill per vehicle, even after a swap
- Odometer checked against the GPS tracker
- The shift closes once the data is on the server

## Works where there is no signal

Drivers travel highways and pull into warehouse basements. MDrivers was built for that from day one.

- **Phone first, network second** — Every check-in is saved on the phone in milliseconds. The app never waits for the network, and the driver never loses an action.
- **Sync on its own** — As soon as there is a connection, data goes to the server and the driver gets route changes. Report photos upload first.
- **Nothing gets lost at closing** — The shift closes only when the server holds exactly the same data as the phone. A new shift cannot start before that.

## Who it is for

- **Driver** — Route, stops and reports in one app. No paper forms and no calls to the dispatcher to double-check an address.
- **Dispatcher** — Sees every truck and every stop the moment it is checked in. Learns about a short delivery or a breakdown at once, with a photo.
- **Head of logistics and finance** — Waybills are already in accounting. Mileage, idle time per chain, on-time deliveries and returns in Power BI every day.

## Integration

**MDrivers runs on top of your systems, not instead of them.** Routes, vehicles and accounting stay in your systems. MDrivers takes data from them and returns the result of every shift.

- **MDrivers takes from your systems:** Routes, Shipping manifest, Drivers, Vehicles, Documents and service, Customers and receiving windows, GPS tracker data
- **MDrivers returns:** Waybills, Delivery statuses, Reports with photos, Idle time at stops, Mileage and odometer, Dispatcher alerts, Data for Power BI
- **Your systems:** ERP / 1C / BAS, TMS, GPS trackers

## Before and after

| Question | Without MDrivers | With MDrivers |
|---|---|---|
| Waybill | Paper form, typed into accounting by hand | Created automatically and sent to accounting |
| Where the truck is | Call the driver | Stop check-ins in real time |
| Short delivery and return | Report in the cab until evening | Report photo at the moment it happens |
| Idle time at stops | Nobody knows | Minutes per stop and per chain |
| Vehicle swap on the road | One waybill and confused mileage | A separate waybill for each vehicle |
| No signal | The driver writes on paper | Everything works, syncs later |

## What we measure

Only what shows up in delivery cost and in the dispatch office's work.

1. **On-time deliveries** — The share of stops that received goods within the receiving window.
2. **Idle time per stop** — How many minutes the truck waits to unload at each chain.
3. **Time on waybills** — How many hours a month drivers, dispatchers and accounting spend on paper.
4. **Returns with proof** — The share of short deliveries and returns that have a report photo.

## Pilot

**Four weeks, part of the fleet, a fair comparison.** You see the difference between trucks with MDrivers and without it on your own routes.

- **Week 1 — Data and integration.** We connect routes, the shipping manifest, the vehicle register and accounting. We choose the trucks for the pilot.
- **Weeks 2–3 — Drivers work with MDrivers.** Part of the fleet runs with MDrivers, the rest as before. The dispatcher sees both groups.
- **Week 4 — The numbers on the table.** We compare on-time deliveries, idle time, waybill time and returns. You decide whether to roll out to the whole fleet.

- **Rollout to the whole fleet only after the numbers.** If trucks with MDrivers perform the same, you will see it and you won't pay for the rollout.
- **Only 2 pilots a month.** Each pilot is run personally by an MK-Tech architect, from integration to the management report.

## Pricing

**We quote the price after the demo.** MDrivers pricing depends on three things. In the demo we look at your delivery process and quote a fixed pilot price.

- **Number of vehicles** — How many trucks and drivers use MDrivers.
- **Modules** — Waybills, delivery control, dispatcher dashboard, Power BI reports.
- **Integrations** — Your accounting system, TMS and GPS trackers: 1C, BAS or others.

## FAQ

**What happens if there is no signal on the road?**

MDrivers works offline. Every check-in is saved on the phone and goes to the server as soon as there is a connection. At the start and end of the shift the app waits for server confirmation, so no data is lost.

**Does the waybill reach accounting on its own?**

Yes. After the shift closes, MDrivers creates a waybill for each vehicle and sends it to your accounting system. The dispatcher doesn't retype anything.

**What if the driver switches to another truck mid-shift?**

The driver scans the new vehicle's QR and enters the odometer. MDrivers creates a separate waybill for each vehicle and notifies the dispatcher about the swap.

**We use 1C / BAS and our own GPS tracker. Will it work?**

Yes. MK-Tech does the integration: we take routes, vehicles and documents from your systems and return waybills and delivery statuses to them. Mileage is checked against tracker data.

**Can MDrivers be styled for our company?**

Yes. MDrivers is an MK-Tech app for Android and iOS. We add your logo and style the interface in your company’s corporate colours.

**Which phones does it run on?**

Android and iOS. Drivers use MDrivers on a company or personal smartphone.

**How does the driver log in?**

With a phone number and an SMS code. No password to remember.

**How long until the first result?**

The pilot takes about 4 weeks: a week for integration, then part of the fleet works with the app and is compared with the rest.

**How much does MDrivers cost?**

It depends on the number of vehicles, modules and integrations. We quote the pilot price after the demo, once we understand your delivery process.

## The product page in 13 languages

[English](https://mk-tech.space/products/mdrivers/en/) · [Українська](https://mk-tech.space/products/mdrivers/uk/) · [Русский](https://mk-tech.space/products/mdrivers/ru/) · [Polski](https://mk-tech.space/products/mdrivers/pl/) · [Deutsch](https://mk-tech.space/products/mdrivers/de/) · [Français](https://mk-tech.space/products/mdrivers/fr/) · [Español](https://mk-tech.space/products/mdrivers/es/) · [Nederlands](https://mk-tech.space/products/mdrivers/nl/) · [Português](https://mk-tech.space/products/mdrivers/pt/) · [Italiano](https://mk-tech.space/products/mdrivers/it/) · [Türkçe](https://mk-tech.space/products/mdrivers/tr/) · [Română](https://mk-tech.space/products/mdrivers/ro/) · [עברית](https://mk-tech.space/products/mdrivers/he/)

[Book a 30-minute demo](https://mk-tech.space/book/?p=general) · MDrivers is an MK-Tech product. Plate numbers, addresses and chain names on the screens are fictional.

[← All products](../PRODUCTS.md)
