# audx

UI Sound Effects for React & Web Apps

- **Site:** [audx.site](https://audx.site/)
- **Topic:** [More products](../topics/more-products.md)
- **Ownership verified:** 2026-12-25

Open-source UI sound effects for React, Next.js and any web app. 43 semantic interaction sounds (click, toggle, success, error, notification) in 4 themes, synthesized with the Web Audio API and installed as code you own with one CLI command. No audio files.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Can I use audx in a project that does not use React?

Yes, audx is compatible with any web application. While it includes React-specific bindings, the core synthesis engine can be used independently to play sounds.

> Open-source UI sound effects for React, Next.js and any web app.

### How do I create my own custom sound effects?

You can define sounds as plain JavaScript objects using the synthesis engine. This allows you to customize parameters like frequency and envelope directly in your code.

> New synthesis engine: describe a sound as a plain object and play it with \`defineSound\`, no audio files

### Can I use AI to help design new UI sounds?

Yes, audx includes a skill for AI coding agents that can generate sound definitions. You can create new sounds by providing a text prompt or an existing audio file.

> create-sound agent skill: generate sound definitions from a prompt or an audio file

## What it does not do

- It doesn't support automatic upgrades from version 0.8.

  > Upgrading from 0.8: run npx &&#35;64;litlab/audx init and re-add the sounds you use.

- It doesn't function in environments that lack Web Audio API support.

  > Every sound is now a small object that the Web Audio API synthesizes when it plays

## Longer reads

- [How to add UI sound effects in React without audio files](https://answers.delivery/audx/how-to-add-ui-sound-effects-react)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/9d343dc9-2e19-4074-9239-a3377b1ad422)
