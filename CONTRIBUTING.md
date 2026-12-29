# Contributing to Astralis

Thanks for helping. Small pull requests are the easiest to review and the quickest to merge.

## Set up

You need Node 20 or newer.

```bash
git clone https://github.com/rojenwai/astralis-universe.git
cd astralis-universe
npm install
npm run dev        # http://localhost:3000
```

## Before you open a pull request

```bash
npm run build
```

The same checks run on every pull request.

## Finding your way around

- `src/lib/sources/`: one file per observatory feed
- `src/components/scene/events/`: how each phenomenon looks
- `src/audio/engine.ts`: how it sounds

To see an event without waiting for one, open `http://localhost:3000/?debug` and press **1** (neutrino),
**2** (gamma-ray burst), **3** (gravitational wave) or **0** (solar mood).

One rule matters most: everything in the artwork comes from a real observation. Please don't add
invented events.

## Reporting a problem

Open an issue with what you did, what you expected and what happened. For anything visual, a screenshot
and your browser name help a lot.

By contributing, you agree that your work is released under the [Apache License 2.0](LICENSE).
