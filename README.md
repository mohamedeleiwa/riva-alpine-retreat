# Riva Alpine Retreat


[![Quality checks](https://github.com/mohamedeleiwa/riva-alpine-retreat/actions/workflows/quality.yml/badge.svg)](https://github.com/mohamedeleiwa/riva-alpine-retreat/actions/workflows/quality.yml)

![Riva Alpine Retreat](assets/images/riva.webp)

**Hotel booking and transparent pricing experience** by [Mohamed Eleiwa](https://github.com/mohamedeleiwa).

[Live demo](https://mohamedeleiwa.github.io/riva-alpine-retreat/) · [Portfolio](https://mohamedeleiwa.github.io/portfolio/)

Date logic, room-capacity rules, validation and a live itemised price calculation.

> Concept project with a fictional brand and sample data. The interface and interaction logic are fully testable in the browser; no real order, booking or payment is processed.

## Features

- Arrival and departure date logic
- Guest count and room-capacity validation
- Only suitable rooms can be selected
- Transparent nightly, dinner and total pricing
- Booking review before simulated confirmation
- Responsive, keyboard-visible and reduced-motion-aware UI

## Decision log

- **Problem:** Hotel prices often feel like a black box.
- **Decision:** Every price component is calculated and shown immediately.
- **Detail:** Capacity is checked before a room becomes selectable.

## Stack

HTML · CSS · JavaScript · Responsive Design · Local Storage where relevant

## Run locally

```bash
npm start
```

Then open the local address shown in the terminal. A static server is recommended so fonts and assets load consistently.

## Quality checks

```bash
npm test
```

The check validates JavaScript syntax, required document structure and local asset references. GitHub Actions runs it on every push and pull request.

## Project structure

```text
assets/css/      Typography, shared experience and project styles
assets/js/       Shared interaction helpers and project logic
assets/images/   Project imagery and mark
assets/fonts/    Bundled web fonts
scripts/         Dependency-free quality checks
docs/            Font licence texts
```

## Licence

MIT for the project code. Bundled fonts and third-party assets retain their own licences.
