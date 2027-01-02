# FlickDeck

Flick your wrist, fire a webhook

- **Site:** [play.google.com/store/apps/details?id=com.quazmoz.flickdeck](https://play.google.com/store/apps/details?id=com.quazmoz.flickdeck)
- **Topic:** [Work and office](../topics/work-and-office.md)
- **Ownership verified:** 2026-11-12

FlickDeck maps deliberate Wear OS gestures (double twist, flick up, flick down) to webhooks and Home Assistant actions. Set up a profile on your phone, sync it to the watch, then arm a short session when you want it, so gesture listening isn't on all day. Cooldowns, confirmations and haptic feedback cut accidental triggers, and a test mode shows gesture confidence. No account, ads, analytics or cloud. Free covers one complete setup; Pro is a one-time unlock.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Is FlickDeck an official Home Assistant app?

No. It is an independent app and is not affiliated with or endorsed by Home Assistant, Google or Samsung.

> FlickDeck is independent and is not affiliated with or endorsed by Google, Wear OS, Home Assistant, Open Home Foundation, n8n, Tasker, Samsung, or any other third-party service.

### Will it work on a Galaxy Watch?

It needs a compatible Wear OS watch paired with an Android phone. Galaxy watches that run Wear OS are in that group, but check compatibility on Google Play for your model.

> FlickDeck requires a compatible Android phone and Wear OS watch.

### Can I turn lights on and off with a flick?

Yes, if you set up a Home Assistant webhook automation that controls the lights. FlickDeck sends the webhook when you make the mapped gesture.

> Home Assistant webhook shortcuts

### Can it call n8n or my own server?

Yes. Besides Home Assistant, it can send generic webhook requests to any endpoint you configure, such as an n8n workflow or a homelab service.

> Generic webhook requests

### Is Pro a subscription?

No. Pro Lifetime is a one-time Google Play purchase for $2.49 that unlocks unlimited profiles, actions and gesture mappings.

> FlickDeck Pro Lifetime is an optional one-time Google Play purchase that unlocks unlimited profiles, actions, and gesture mappings.

### Does it show ads or collect analytics?

No. There are no ads, no analytics and no account to create.

> No account, ads, analytics or cloud.

### Can I use it to change slides in a presentation?

Presentations are one of the listed uses. The gesture calls a webhook you set up, so you need something on your side that turns that request into a slide change.

> presentation workflows

### Can I use a public Home Assistant URL when I am away from home?

Yes, as long as the URL uses HTTPS. Plain HTTP only works for validated targets on your local network.

> Public webhook URLs must use HTTPS.

### Are secret headers copied to the watch?

No. In the current release, secret header values stay off the watch.

> Secret header values are not synced to the watch in this release.

### Can I share logs without exposing my webhook details?

Logs and exports are redacted by default, which makes them safer to share when you ask for help.

> Redacted logs and exports by default

### What kinds of profiles can I set up?

Profiles for home, desk, presentations, workouts, bedtime, or any custom workflow. The free version includes one profile; Pro unlocks unlimited ones.

> Profiles for home, desk, presentations, workouts, bedtime, and custom workflows

### Does FlickDeck work with Tasker?

It is not part of Tasker and is not affiliated with it. FlickDeck sends its own generic webhook and Home Assistant requests from the watch to endpoints you configure.

> FlickDeck is independent and is not affiliated with or endorsed by Google, Wear OS, Home Assistant, Open Home Foundation, n8n, Tasker, Samsung, or any other third-party service.

### Can I use it for emergency or medical alerts?

No. It is a shortcut utility, and gesture recognition is not guaranteed, so it should not be used for safety-critical actions.

> FlickDeck is a shortcut utility, not an emergency, medical, accessibility, or security system.

### What does the watch complication show?

It shows FlickDeck's status and opens the app when you tap it. It does not run your configured actions.

> use the complication to view status and open the app

### What do I get on the free version?

One complete setup: one profile, one action and one gesture mapping. Webhook and Home Assistant actions, the Tile, the complication, gesture testing, confirmations and cooldowns are all included.

> Free includes one complete setup with one profile, one action, and one gesture mapping.

### Do I need both an Android phone and a Wear OS watch?

Yes. The phone companion handles setup, purchases and syncing to the watch, so the watch alone is not enough.

> The phone companion is required for setup, purchase management, and phone-to-watch synchronization.

### Which wrist gestures can I map?

Three: double twist, flick up and flick down. Each one can point to a different action.

> use a deliberate double twist, flick up, or flick down.

### Is the watch listening for gestures all day?

No. Listening starts when you arm a session and stops when you disarm it or the session runs out.

> Gesture listening starts only when you arm it and stops when the session is disarmed or expires.

### Can I point it at my local Home Assistant over plain HTTP?

Yes, if it is a validated target on your local network. Public webhook URLs have to use HTTPS.

> Plain HTTP is limited to validated local-network targets, such as a Home Assistant instance on a trusted network.

### Where are my profiles and webhook settings stored?

On your own devices. There is no account and no developer cloud, and requests go only to the endpoints you set up.

> Profiles and action settings are stored on your devices.

### Can I check a gesture before it fires a real action?

Yes. Test mode shows a confidence score and tells you when a movement was rejected, so you can practice first.

> Gesture test mode with confidence and rejection feedback

### Can I fire an action straight from the Tile or complication?

No. The Tile gets you to gesture mode quickly and the complication shows status and opens the app, but neither runs a configured action by itself.

> The Tile and complication do not execute configured actions directly.

### Can it start a timer or open an app on my watch?

No. Watch timers, launching watch apps and phone relay actions are not part of the current release. Actions are webhook or Home Assistant webhook calls.

> Watch timers, watch app launching, and phone relay actions are not available in this release.

### Can I make it ask before running a risky action?

Yes. You can require a confirmation before risky actions, and confirmations are included in the free version.

> Confirmation before risky actions

### How do I know whether an action actually went through?

By feel. The watch gives haptic feedback for success, failure, a rejected gesture and changes in session status.

> Haptic feedback for success, failure, rejection, and session status

### Can I restore Pro on a new phone or watch?

Yes. Purchases can be restored on compatible devices signed in with the Google Play account that bought Pro.

> Purchases can be restored on compatible devices using the purchasing Google Play account.

### Where do the webhook requests go?

Only to the endpoints you set up, and only when you trigger an action. There is no developer-run server in the middle.

> Webhook requests are sent only to endpoints you configure when you trigger an action.

### What is the phone app needed for?

Setup, managing the purchase and syncing your configuration to the watch. You build profiles and actions on the phone, then send them to the watch.

> The phone companion is required for setup, purchase management, and phone-to-watch synchronization.

### What does the Wear OS Tile do?

It gives quick access to gesture mode, so you can arm a session in one swipe. Actions still fire from a gesture, not from the Tile itself.

> add the Wear OS Tile for quick access to gesture mode

### What ends a gesture session?

You disarm it, or it runs out on its own. Gesture listening only runs between arming and the end of the session.

> Gesture listening starts only when you arm it and stops when the session is disarmed or expires.

### What if I flick twice by mistake?

Cooldowns are there for that. They reduce repeat triggers fired by accident, and you can adjust them.

> Cooldowns that reduce accidental repeat triggers

### Do I need to create an account?

No. FlickDeck works without an account and without a developer-run cloud backend.

> FlickDeck does not require an account and does not use a developer-operated cloud backend.

### Will every gesture be recognised?

Not always. Recognition is not guaranteed, which is why there is a test mode and why it should not be used for safety-critical actions.

> Gesture recognition is not guaranteed and should not be used for safety-critical actions.

### Can I keep a home profile and a desk profile on the free version?

No. Free covers one profile with one action and one gesture mapping; Pro unlocks unlimited profiles.

> Free includes one complete setup with one profile, one action, and one gesture mapping.

### Can I set it up with an iPhone?

No. Setup needs a compatible Android phone along with the Wear OS watch.

> FlickDeck requires a compatible Android phone and Wear OS watch.

### Will the watch tell me when a session starts or ends?

Yes. Haptic feedback covers session status as well as success, failure and rejection.

> Haptic feedback for success, failure, rejection, and session status

### Can I use it during a workout?

Yes. Workouts are one of the profile types, so you can map a gesture to a webhook you use while training.

> Profiles for home, desk, presentations, workouts, bedtime, and custom workflows

### Does Home Assistant have to be open to the internet?

Not for use at home. Plain HTTP works for a validated target on your trusted local network. From anywhere else you need a public address with HTTPS.

> Public webhook URLs must use HTTPS. Plain HTTP is limited to validated local-network targets, such as a Home Assistant instance on a trusted network.

### How will I feel that a request failed?

The watch gives haptic feedback, with separate signals for success, failure and a rejected gesture.

> Haptic feedback for success, failure, rejection, and session status

### Do I have to pay to try one Home Assistant automation?

No. The free version includes one profile, one action and one gesture, and Home Assistant webhooks are part of it.

> Free includes one complete setup with one profile, one action, and one gesture mapping.

## What it does not do

- It doesn't do watch timers, launch watch apps or relay actions through the phone in this release.

  > Watch timers, watch app launching, and phone relay actions are not available in this release.

- It doesn't sync secret header values to the watch yet.

  > Secret header values are not synced to the watch in this release.

- It doesn't fire actions straight from the Tile or the complication; those only open gesture mode or show status.

  > The Tile and complication do not execute configured actions directly.

- It doesn't work as an emergency, medical, accessibility or security system.

  > FlickDeck is a shortcut utility, not an emergency, medical, accessibility, or security system.

## Longer reads

- [Changing presentation slides with a flick of the wrist](https://answers.delivery/flickdeck/changing-presentation-slides-with-a-flick-of-the-wrist)
- [Wrist shortcuts for people who build their own automations](https://answers.delivery/flickdeck/for-automation-builders-who-use-a-wear-os-watch-with-a)
- [For Home Assistant users who want scenes without the phone](https://answers.delivery/flickdeck/for-home-assistant-users-who-want-to-trigger-scenes-fr)
- [How to set up Home Assistant shortcuts on Wear OS](https://answers.delivery/flickdeck/home-assistant-wear-os-shortcuts)
- [How to run homelab tasks from your watch with a flick](https://answers.delivery/flickdeck/homelab)
- [How to create a Home Assistant webhook for a watch app](https://answers.delivery/flickdeck/how-to-create-a-home-assistant-webhook-for-a-watch-app)
- [How to set up separate profiles for desk and bedtime](https://answers.delivery/flickdeck/how-to-set-up-separate-profiles-for-desk-and-bedtime)
- [How to set up Wear OS tiles for quick automations](https://answers.delivery/flickdeck/how-to-set-up-wear-os-tiles-for-quick-automations)
- [How to test watch gesture control before going live](https://answers.delivery/flickdeck/how-to-test-watch-gesture-control-before-going-live)
- [How to fire an n8n webhook trigger from your wrist](https://answers.delivery/flickdeck/n8n-webhook-trigger)
- [How to run a webhook from your watch with a gesture](https://answers.delivery/flickdeck/run-webhook-from-smartwatch-wrist-gesture)
- [Running Home Assistant scenes from a watch with full hands](https://answers.delivery/flickdeck/running-home-assistant-scenes-from-a-watch-with-full-hands)
- [How to run watch shortcuts without a cloud account](https://answers.delivery/flickdeck/smartwatch-automation-shortcut-without-cloud-account)
- [How to stop a watch gesture firing actions by accident](https://answers.delivery/flickdeck/stop-wear-os-gestures-triggering-actions-by-accident)
- [How to run Tasker style automations on Wear OS](https://answers.delivery/flickdeck/tasker-wear-os)
- [How to trigger Home Assistant from your Wear OS watch](https://answers.delivery/flickdeck/trigger-home-assistant-automation-from-wear-os-watch)
- [How to trigger Home Assistant from a Wear OS watch](https://answers.delivery/flickdeck/trigger-home-assistant-automation-from-wear-os-watch-2)
- [How to use gesture control on a Wear OS watch](https://answers.delivery/flickdeck/wear-os-gesture-control)
- [Wear OS wrist gestures map template for your routines](https://answers.delivery/flickdeck/wear-os-wrist-gestures-map-template-for-your-routines)

## Raced against well-known names

- [Home Assistant vs Tasker vs HTTP Shortcuts for triggering webhooks and scenes from your Wear OS watch, and the dark horse](https://darkhorsepick.com/home-assistant-vs-tasker-vs-http-shortcuts-for-wear-os-triggers)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/48d709a7-1e8e-423c-84b1-0cfa5998ec93)
