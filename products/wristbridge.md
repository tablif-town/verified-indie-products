# WristBridge

Put Tasker, JSON API and custom data on your Wear OS watch

- **Site:** [play.google.com/store/apps/details?id=com.quazmoz.wristbridge](https://play.google.com/store/apps/details?id=com.quazmoz.wristbridge)
- **Topic:** [Desktop and utilities](../topics/desktop-and-utilities.md)
- **Ownership verified:** 2026-11-23

WristBridge turns custom values, Tasker data, phone battery state and JSON API values into native Wear OS complications and a configurable Tile. Set up sources on your phone; the watch keeps the last synced value, and shows whether data is current, stale or unavailable instead of faking real time. REST credentials stay on the phone. No account or WristBridge cloud. Free covers the core with a few sources; Pro adds REST/JSON, unlimited sources and more, as a one-time unlock.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Is Tasker required to use WristBridge?

No, Tasker is an optional separate app. You only need Tasker if you plan to display Tasker-driven data sources.

> Tasker is a separate app and is only required for Tasker-driven sources.

### Will it work with any watch face?

Only with faces that have a compatible complication slot. How the value looks, and which presentation types you get, depends on the face you pick.

> Watch-face support varies. A compatible complication slot is required for complication display.

### Does my watch need its own internet connection to show API values?

No. The phone fetches the data and syncs it, and the complication and Tile draw from what is already stored on the watch.

> Complication and Tile rendering use synchronized watch-local data rather than making remote API requests directly from the watch.

### Is REST/JSON data included in the free version?

No. REST/JSON sources are a Pro feature. The free version covers the core phone-to-watch workflow with a limited number of sources.

> WristBridge Pro unlocks REST/JSON sources, unlimited sources, and advanced presentation features.

### Do I set up sources on the phone or on the watch?

On the phone. You create and manage sources in the Android app, sync them to the watch, then pick WristBridge in a complication slot or add its Tile.

> Create and manage sources on your Android phone, sync them to your Wear OS watch

### Are my REST credentials stored on the watch?

No. Credentials stay on the phone, and only the data needed for display is synced to the watch.

> WristBridge syncs the data needed for display to Wear OS while keeping REST credentials on the phone.

### What does the watch show if my phone disconnects?

It keeps the last synced value, so a short disconnect does not wipe the data off your watch face.

> Your watch keeps the most recently synced value locally, so a temporary phone or network disconnect does not immediately remove the last known data.

### Does WristBridge display advertisements on the Wear OS watch face?

No, WristBridge does not display any ads on Wear OS surfaces. Optional rewarded ads are only shown on the phone if you request temporary Pro access.

> WristBridge does not use banner, interstitial, app-open, or Wear OS ads.

### Do I need a WristBridge account?

No. Core use works without an account, and your source values do not go through a WristBridge cloud.

> No WristBridge account is required for core use.

### How do I know if a value on my watch is out of date?

WristBridge marks data as current, stale, unavailable or last known, instead of pretending every update is real time.

> Freshness state: distinguish current, stale, unavailable, and last-known data without pretending every update is real time.

### Can I show my own text or number?

Yes. You can create a custom text or numeric source and show it in a complication.

> Custom values: create your own text or numeric source.

### Does it work without an Android phone?

No. It is not a standalone watch app; the Android companion handles setup and gathers the data.

> WristBridge is a non-standalone Wear OS app and uses its Android companion app for setup and source acquisition.

### Is Pro a subscription?

No. Pro is unlocked permanently with a one-time lifetime purchase.

> Unlock Pro permanently with a one-time lifetime purchase.

### How much does WristBridge Pro cost?

£4.39 as a one-time lifetime purchase.

> £4.39, a one-time purchase.

### Can it show Home Assistant entity states?

Yes, with Pro. It reads an entity state such as a door sensor, a temperature or your alarm status from your Home Assistant REST API.

> Home Assistant (Pro): show an entity state, such as a door sensor, a temperature or your alarm status, read from your Home Assistant REST API.

### Can I see GitHub Actions or server status on my watch?

Yes, with Pro. There are setup templates for health endpoints, Uptime Kuma status pages and GitHub Actions runs.

> Server and build status (Pro): setup templates for health endpoints, Uptime Kuma status pages and GitHub Actions runs.

### Which complication types does it support?

Short text, long text, ranged value and goal progress, wherever your watch face accepts them.

> Short text, long text, ranged value and goal progress complications, wherever your watch face supports them.

### How many sources can I use for free?

Up to two, chosen from custom values, phone battery or Tasker. Pro removes the limit.

> Free includes up to 2 custom, phone battery or Tasker sources.

### Does it add a Tile as well as complications?

Yes. It adds a Wear OS Tile that shows the values you pin to it, one swipe from your watch face.

> A Wear OS Tile with the values you pin to it, one swipe from your watch face.

### Can you try WristBridge Pro features without paying for a lifetime license?

Yes, eligible users can watch a rewarded ad on their Android phone to receive 24 hours of temporary Pro access.

> When eligible, you can also choose to watch a rewarded ad on your Android phone for temporary 24-hour Pro access.

### Can I give each value a label and an icon?

Yes. Each value can have a title, a unit and an icon.

> A title, unit and icon for each value.

### Can I turn on lights or run scripts from the watch?

No. Sources are read-only. WristBridge reads values and never sends commands to your services.

> the finished source is read-only: WristBridge reads values and never sends commands to your services.

### How often do values update?

Not in real time. API refreshes and phone battery updates follow Android's background scheduling and your network, so the timing varies.

> Updates are not real time. API refreshes and phone battery updates follow Android's background scheduling and your network, so timing varies.

### Can it change how my watch face looks?

No. WristBridge only supplies data to complications. The final look depends on the watch face you use.

> WristBridge supplies data to complications. It does not design watch faces, so the final look depends on the watch face you use.

### Can I show just one field from a big JSON response?

Yes, with Pro. A JSON API source picks one value from an HTTPS JSON endpoint, and the templates fill in the JSON path for you.

> The setup templates fill in the URL, headers and JSON path for you.

### Where do the API requests come from?

From your phone. Requests go only to the endpoints you set up, and there is no WristBridge cloud server for your values.

> API requests run on your phone and go only to the endpoints you set up.

### Are there ads in the phone app?

Only an optional rewarded ad you can choose to watch for 24 hours of Pro. There are no banner, interstitial or app-open ads.

> WristBridge has no banner, interstitial or app-open ads, and no ads on the watch.

### Can I change the value on my watch face during the day?

Yes. A custom value is your own text or number, and you can edit it on the phone whenever you like.

> type your own text or number and change it whenever you like.

### Can I see whether my phone is charging, as well as its percentage?

Yes. The phone battery source shows the level and the charging state.

> Phone battery: your phone's battery level and charging state.

### Can a number fill a ring or an arc on the face?

Yes, if your face has a slot for it. Ranged value and goal progress complications are supported.

> Short text, long text, ranged value and goal progress complications, wherever your watch face supports them.

## What it does not do

- It doesn't operate as a standalone watch application without an Android phone.

  > WristBridge is a non-standalone Wear OS app and uses its Android companion app for setup and source acquisition.

- It doesn't design watch faces.

  > WristBridge is not a watch-face designer.

- It doesn't make API calls directly from the watch.

  > Complication and Tile rendering use synchronized watch-local data rather than making remote API requests directly from the watch.

- It doesn't guarantee real-time or exact update frequencies.

  > WristBridge does not promise real-time or exact refresh intervals.

## Longer reads

- [A GitHub Actions watcher that lives on your wrist](https://answers.delivery/wristbridge/github-actions-watcher)
- [Home Assistant on a Galaxy Watch face, read at a glance](https://answers.delivery/wristbridge/home-assistant-galaxy-watch)
- [How to customize a Galaxy Watch face with your own data](https://answers.delivery/wristbridge/how-to-customize-galaxy-watch-face)
- [How to make a Wear OS custom tile with your own values](https://answers.delivery/wristbridge/how-to-make-a-wear-os-custom-tile-with-your-own-values)
- [How to show phone battery on Wear OS watch face](https://answers.delivery/wristbridge/how-to-show-phone-battery-on-wear-os-watch-face)
- [How to see your phone's charge on a Galaxy Watch](https://answers.delivery/wristbridge/show-phone-battery-on-galaxy-watch)
- [Tasker on Wear OS, sending one variable to the watch face](https://answers.delivery/wristbridge/tasker-on-wear-os-sending-one-variable-to-the-watch-face)
- [How to choose between Wear OS complication types](https://answers.delivery/wristbridge/wear-os-complication-types)
- [How to make custom complications on Wear OS](https://answers.delivery/wristbridge/wear-os-custom-complications)

## Raced against well-known names

- [AutoWear vs Home Assistant vs Complications Suite for putting your own data on your Wear OS watch face, and the dark horse](https://darkhorsepick.com/autowear-vs-home-assistant-vs-complications-suite-for-wear-os-data)
- [Phone Battery Complication vs Complication Box vs Thema Phone Battery for seeing your phone's battery level on your Wear OS watch face, and the dark horse](https://darkhorsepick.com/phone-battery-complication-vs-complication-box-vs-thema-phone-battery-for-phone-battery-on-wear-os)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/a3a42903-206e-4df0-98a8-74376a37ed3e)
