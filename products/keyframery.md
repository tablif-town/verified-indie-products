# Keyframery

Free animated components for UI SDK, built for agents

- **Site:** [keyframery.com](https://keyframery.com/)
- **Topic:** [Marketing and sales](../topics/marketing-and-sales.md)
- **Ownership verified:** 2026-12-10

99 free, MIT-licensed components for Vercel's UI SDK in React, Vue and Svelte. Pick plain CSS motion or Motion, with the same springs either way. Agent view shows what an AI agent reads. Add any part with the shadcn CLI, plus three free templates.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Which frameworks and libraries are compatible with Keyframery?

Keyframery supports React, Vue, and Svelte. You can install it using the shadcn CLI for frameworks like Next.js, Vite, Nuxt, and SvelteKit.

> Installed with the shadcn CLI (shadcn-vue for Vue, shadcn-svelte for Svelte) in React (Next.js, Vite, TanStack Start, React Router, Astro and Laravel), Vue (Vite and Nuxt) and Svelte (SvelteKit).

### Does it require Framer Motion or other animation libraries?

No, you do not need to install external animation libraries. The components use plain CSS for all motion and spring effects.

> Springs are written as CSS easings, so there is no animation library to install.

### How does the library handle accessibility and reduced motion?

The library is built for accessibility. It includes support for screen readers, keyboard navigation, and respects user settings for reduced motion.

> Every one animates in plain CSS by default (or with Motion, if your app already uses it), respects reduced motion, and is keyboard and screen-reader accessible.

## What it does not do

- It doesn't function independently of Vercel's UI SDK.

  > Every component uses UI SDK components or a definition built with its core. UI SDK supplies the behaviours; Keyframery adds the finished look and the motion.

- It doesn't include a dedicated table library for its data table component.

  > The full list screen on top of Table, with no table library: give it data and columns and it owns the search

- It doesn't provide a backend or API for the included templates.

  > To use it for your own shop, replace the sample data and connect the actions in store.tsx to your API.

## Longer reads

- [How to inspect what AI agents read in your web UI](https://answers.delivery/keyframery/how-to-make-ui-readable-for-ai-agents)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/2091ff19-144b-4d9a-ae2f-c7467d9e16dc)
