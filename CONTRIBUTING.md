# Contributing to ARA 2774 — Habitat Guardian · Horses

Thank you for helping improve this local-first, trilingual habitat guardian for horses.

## Principles
- **Local-first:** the page must work offline by opening `index.html`; do not add accounts, tracking, required servers or network dependencies.
- **i18n parity:** user-facing text must stay equivalent in English, Portuguese (pt-BR) and Spanish. Update all three languages in the same change.
- **Habitat and wildlife ethics:** never encourage approaching, feeding, chasing, capturing, driving or handling horses. Do not publish precise sensitive locations such as foaling, resting or vulnerable water sites.
- **Accessibility:** keep semantic HTML, visible focus, keyboard operation, sufficient contrast and useful labels.

## Development
Open `index.html` directly in a browser. Before committing, run:

```bash
node tests/run.mjs
```

Keep commits clear and focused, one logical change per commit, and update `CHANGELOG.md` for user-visible changes. Habitat examples should distinguish observation from inference and should direct urgent fence, pollution, injury or road hazards to responsible authorities.

## Português
Contribuições devem preservar o funcionamento local-first/offline, a paridade EN/PT/ES e a ética de habitat: nada de aproximar, alimentar, perseguir, capturar ou divulgar locais sensíveis precisos. Antes de commitar, execute `node tests/run.mjs`.

## Español
Las contribuciones deben preservar el funcionamiento local-first/sin conexión, la paridad EN/PT/ES y la ética de hábitat: nada de acercarse, alimentar, perseguir, capturar ni divulgar lugares sensibles precisos. Antes de confirmar, ejecuta `node tests/run.mjs`.
