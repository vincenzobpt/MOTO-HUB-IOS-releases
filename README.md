# MOTO-HUB for iOS — releases

Pre-built IPAs and the AltStore source. **No source code here.**

MOTO-HUB turns your iPhone into the navigation and ride computer *for the screen
already built into your motorcycle*. The phone does the work — maps, routing,
sensors — and streams a dashboard to the bike's own display, over the
EasyConn/Carbit protocol its panel already speaks: CFMOTO, Voge, Zontes, KOVE,
Moto Morini, Benelli, QJ Motor, Morbidelli, Rieju.

No subscription and no ads. An account is only needed to publish a dashboard to
the community. Requires iOS 17 or later.

🌐 **[motohub.techub.eu](https://motohub.techub.eu)** — the MOTO-HUB website:
downloads for iPhone and Android, release notes, and the community dashboard
gallery.

## What it looks like

The motorcycle's screen, mid-ride — speed, the next turn, the route and trip
data, drawn by the phone and streamed to the dashboard:

![The ride dashboard on a motorcycle TFT](screenshots/tft-dashboard.png)

Or a dashboard of your own, designed on the phone:

![A dashboard made with the Dash editor on a motorcycle TFT](screenshots/tft-dash.png)

On the phone: the route choice, guidance, places on the map, the dashboard
themes, the garage and settings.

<p>
  <img src="screenshots/routes.png" width="32%" alt="Three routes to San Marino with their share of bends">
  <img src="screenshots/guidance.png" width="32%" alt="Turn-by-turn guidance on the phone">
  <img src="screenshots/places.png" width="32%" alt="Food places on the map with names and ratings">
</p>
<p>
  <img src="screenshots/dashboards.png" width="32%" alt="Themes for a new dashboard">
  <img src="screenshots/garage.png" width="32%" alt="The garage">
  <img src="screenshots/settings.png" width="32%" alt="Settings">
</p>

Taken in the iPhone simulator with a simulated ride.

Routes come in three flavours and the middle one is the point: **Piega**, Italian
for lean, is the way with the most bends that does not cost much more time.

## What it does

**On the motorcycle's screen**
- A ride dashboard drawn by the phone: speed, the next turn, the route, trip data
- Your own dashboards: start from a theme and edit it on the phone, or install one from the community
- Engine data from a Bluetooth LE OBD adapter or an OBDLink MX+
- The song playing in Apple Music, on dashboards with a music player
- Panels you choose and arrange — hide one and the map takes the space
- Screen margins you can calibrate, so nothing is lost behind the bezel
- Or mirror the phone itself, whole, when you want an app the dashboard has never heard of

**Navigation**
- Turn-by-turn with spoken guidance in your language
- Three routes to choose from, each with its share of bends
- Fuel, food, hotels and more on a full-screen map, with names; add a stop while you ride
- Search, GPX in and out, waypoints, and a route you can hand to a ride you already made

**What the map knows before you get there**
- Speed limits, refreshed as you ride
- Fuel prices along the route — national open data in Italy, Spain, Portugal and
  France, stations from OpenStreetMap everywhere else
- Speed camera alerts, where showing them is allowed: Germany, Switzerland, Austria, France
- Mountain passes, points of interest, weather along the way
- Maps that turn dark at sunset and light again in the morning

**Rides worth keeping**
- Records the track, and how it was ridden: lean, braking, corners
- Voice notes pinned to the spot where you said them
- Replay from above or from the saddle · export to Google Earth
- Named after the places they ran between · joined together across a fuel stop
- Ride any of them again as a route

**Practical**
- Fourteen languages: English, German, Dutch, French, Italian, Spanish, Portuguese, Korean,
  Czech, Polish, Russian, Turkish, Thai, Chinese
- Lock the phone, or dim its screen, while the dashboard keeps running
- A dashboard MOTO-HUB has never met can be named by you, and the app works out the rest
- A Support ID and a one-tap report when something goes wrong — see below

## Install

You need **AltStore Classic** or **SideStore** — not AltStore PAL. See the note
below if you already have PAL.

**1. Get AltStore Classic or SideStore.** Three ways, pick whichever suits you:

- **From AltStore PAL**, if you are in the EU, Japan or Brazil. PAL carries a
  notarized build of Classic that never expires, does not count against your
  three-app limit, and needs no computer to install or update. Get PAL at
  [altstore.io](https://altstore.io), then install AltStore Classic from inside it.
- **With AltServer** on a Mac or PC, which works anywhere. Download it from
  [altstore.io](https://altstore.io) and follow the setup guide for
  [macOS](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
  or [Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows).
- **With SideStore**, a fork of AltStore Classic that refreshes apps on the
  phone itself. It still needs a computer once, to create a pairing file; after
  that it renews MOTO-HUB over its own tunnel without one. Setup guide at
  [sidestore.io](https://sidestore.io). Everything below applies to SideStore
  exactly as it does to Classic — same source, same limits.

**2. Add this source** in AltStore Classic or SideStore, under Browse → Sources → `+`:

```
https://raw.githubusercontent.com/vincenzobpt/MOTO-HUB-IOS-releases/main/source.json
```

**3. Install MOTO-HUB** from the source and open it.

Or skip the stores entirely: download the IPA from [Releases](../../releases) and
sideload it with a tool of your choice, such as Sideloadly.

### "One or more apps are missing a marketplaceID"

If you add this source to **AltStore PAL** instead of Classic, PAL rejects it
with that message. Nothing is broken and there is nothing to fix in the source.

PAL is an Apple-sanctioned marketplace, so it installs only apps that Apple has
notarized, and notarization requires a paid Apple Developer account. These
builds are deliberately unsigned so that anyone can install them for free —
which is exactly what Classic is for. Add the source to AltStore Classic or
SideStore instead.

## What sideloading costs you

These builds are **unsigned**, and AltStore or SideStore re-signs them on your
device. That is how sideloading works on iOS, and it comes with three limits
that are Apple's, not this app's. Better to know them now than in a car park.

- **You sign in with your own Apple ID.** AltStore and SideStore use it to create
  a free developer certificate. Your credentials go to Apple, never to
  MOTO-HUB.
- **The app stops working after 7 days** unless it is refreshed. Refreshing takes
  seconds over Wi-Fi, but it has to happen. Refresh before a long trip.
- **A free Apple ID allows 3 sideloaded apps at a time**, across every app you
  have installed this way.

One thing that is easy to misread: the notarized AltStore Classic you can get
from PAL is itself exempt from the expiry and the three-app limit. Apps you
install *through* it are not. MOTO-HUB is still signed with your Apple ID, so
the 7 days and the limit apply to it.

A paid Apple Developer account (99 €/year) raises the 7 days to a year and the
limit to 100. Distributing through AltStore PAL would remove the Apple ID
requirement for you entirely — but it needs that same paid account on our side,
for Apple's notarization, so this app is not distributed that way today.

## One thing that will not work, and why

Joining the motorcycle's Wi-Fi automatically needs the Hotspot Configuration
entitlement, which a free Apple ID cannot carry. The app detects this, says so
once, and everything else works normally: join the motorcycle's network by hand
in Settings, then press Connect.

## While you ride

You can lock the phone and the dashboard keeps running. Allow location access
when the app asks: it keeps MOTO-HUB going while the phone is in your pocket.

The Dim button is still there if you would rather keep the app in front with the
screen dark.

## Maps and routing

Maps, routing, places and weather come from Apple, Google and free public
services — OpenFreeMap, Valhalla, Photon, Open-Meteo, OpenStreetMap — and need no
account. If you
navigate often you can add your own Stadia Maps key in Settings; leaving it
empty keeps the public server.

The motorcycle's Wi-Fi has no internet of its own, so map data travels over
mobile data.

## When something goes wrong

Open **Settings ▸ 5. Privacy and diagnostics**. There is a **Support ID** there — tap to
copy it — and a **Send a report** button that packages everything needed to
understand a fault: which phone, which dashboard, which versions, and the app's
own log. *What gets sent* lists it before you decide, nothing leaves until you
ask, and [what happens to it](PRIVACY.md) is written down.

Quote your Support ID on Discord and your case can be found in seconds.

**Come and break it with us:** MOTO-HUB for iOS is built in the open, with
riders. Most of what is in the current release started as somebody's message.

**https://discord.gg/FzhXZtPhC8**

And now on Facebook: like and follow **https://www.facebook.com/motohub.techub.eu/**, and share your own MOTO-HUB experiences there.

News and release notes for every MOTO-HUB app are also on
**[motohub.techub.eu](https://motohub.techub.eu)**.

A personal, non-commercial project. Not affiliated with CFMOTO or any motorcycle manufacturer.
