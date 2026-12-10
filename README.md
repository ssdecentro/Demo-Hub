# Decentro Demo Hub

One launcher for all 21 Decentro product demos. Static HTML — no build step, no
dependencies. Open `index.html` to run it locally, or host the folder as-is.

## Structure

```
index.html      the hub shell (homescreen + viewer)
*.html          the 21 prototypes, each self-contained
anim/           shared Lottie/WebP assets used by a few flows
.nojekyll       so GitHub Pages serves every file untouched
```

The bundle ships **flat** — every demo sits beside `index.html`. A nested `demos/`
layout also works: the hub probes the flat path first and falls back, and a flow that
lands on a 404 retries the other path once.

Every flow has its own link, e.g. `…/#lrs-checkout`.

## The control bar

Every flow opens full screen with one dark control bar **across the top**:

| Control | What it does |
|---|---|
| **All demos** | back to the homescreen (also `Esc`) |
| **Demo fill** | fills every empty field on the current screen; it lights up and breathes only while there is something to fill |
| **Desktop / Tablet / Mobile** | wraps the same flow in a real logical-size device — iPad 834 × 1112, iPhone 393 × 852 — scaled to fit and never upscaled |
| **Previous / Next flow** | step through the registry without going home |
| **Restart** | reload the flow from its first screen |
| **Dev console** | the API calls behind each screen, request and response, as the flow advances |

The device switch only appears where it means something. A flow that already draws its
own device inside it — the presenter shells, the builder — shows **Draws its own
device** instead, because framing it again would nest two phones. On a real phone or
tablet the switch is hidden altogether: the device *is* the frame.

A flow that carries its own top bar (Face Forensics, Verification SDK, Onboarding +
Account Verification, Penny Pull, and others) hands those controls up to the hub and
hides its own, so a presenter has one controller on screen rather than two. They appear
as a second row in the bar — Mode, Platform, Surface, Inspector, and so on.

On a phone the bar stays one slim row and the chevron opens the rest **in place**: the
bar grows and the flow below shrinks to suit. Nothing floats over the flow's own
buttons.

Keyboard: `/` search · `Esc` back to the homescreen.

## Hosting on GitHub Pages

1. Push this folder to a repository — `index.html` must sit at the repo root.
2. Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: `main`,
   folder: `/ (root)` → **Save**.
3. The site goes live at `https://<user-or-org>.github.io/<repo>/` in a minute or two.

> These are internal product demos. A public repo makes them public — use a private
> repo if that matters (Pages on private repos needs a paid GitHub plan).

## Adding a demo

Drop the file in beside `index.html`, then add one entry to the `DEMOS` array:

```js
{slug:'my-flow', group:'payments', tag:'Product', surface:'Web',
 name:'My Flow', meta:'4 screens · detail',
 desc:'One line on what it shows.',
 file:'my-flow.html', dev:'any'}
```

- `group` — `identity`, `risk`, `payments`, `crossborder` or `platform`.
- `dev` — `any` (responsive, all three device views apply), `mobile` (a phone journey;
  opens in the Mobile frame) or `desktop` (draws its own device, so the switch is hidden).
- Optionally add a `TRACES['my-flow']` entry to give the flow a Dev console trace, keyed
  either by screen id (`screens:{…}`) or as a flat sequence (`seq:[…]`).

Then paste the two blocks every demo carries — the responsive baseline `<style>` and
the Demo Hub `<script>` bridge, both tagged `data-dcn-layer` — before `</body>`. Copy
them from any existing demo. To relay the flow's own chrome into the hub bar, declare
`window.__decentroControls` above the bridge; see `verification-sdk.html`.

## What changed on 10 Dec 2026

- Five flows added: **Penny Pull (RPD)**, **Mutual Fund SIP**, **Onboarding + Account
  Verification**, **Decentro Signup**, **Payment Notification Emails**.
- **Checkout Builder** and **Verification SDK** replaced with their latest versions.
- The control bar moved from the bottom of the viewer to the **top**, and the phone
  menu now reflows in place instead of floating over the flow.
- The device switch is now labelled **Desktop / Tablet / Mobile** and is hidden on
  flows where it does not apply.
- Relayed flow controls were wired end to end. The `.xctl` row and the
  `window.__decentroControls` declarations existed but nothing connected them; the
  bridge now publishes and applies them.
- The startup path probe no longer leaves a 404 in the console on the flat layout.

## Earlier notes kept

- **lrs-checkout.html** — embed/SDK mode keys off `?embed=1` only, not "am I in an
  iframe", which used to hide the standalone journey inside the hub.
- **netbanking-connect.html** — `<!DOCTYPE html>` and `<meta charset="utf-8">` added;
  without them a browser serves it in quirks mode.
