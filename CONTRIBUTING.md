# Contributing to LifeBeam

Thank you for helping improve LifeBeam.

## Project principles

LifeBeam is deliberately small, private, and dependency-free. Contributions should preserve these constraints:

1. **Privacy first** — do not add accounts, analytics, advertising, tracking, or network calls that transmit user data.
2. **Single-file portability** — the complete app should remain usable as one self-contained HTML file.
3. **Data compatibility** — changes must not silently break existing local-storage data or JSON backups.
4. **No medical claims** — the reference endpoint is a user-selected visual scale, never a life-expectancy prediction or health recommendation.
5. **Accessible motion** — animation changes must respect reduced-motion settings.
6. **Mobile usability** — test narrow screens and touch targets, not only desktop layouts.

## Reporting bugs

Please include:

- Browser and operating system
- Screen size or device type
- Steps to reproduce
- Expected and actual behavior
- A screenshot when layout is involved

Do not include your real birth date or exported backup in a public issue. Use fictional test data.

## Pull requests

- Keep changes focused and explain the user-visible effect.
- Describe how date calculations, local storage, backup import/export, and poster generation were tested.
- Call out anything that could not be tested on a real device.
- Avoid adding dependencies or a build step unless the benefit clearly outweighs the loss of portability.
- Update `CHANGELOG.md` for user-visible changes.

## Local testing

No installation is required. Open `lifebeam-v3-0.html` in a browser or serve the repository directory with a static file server. Use fictional dates when testing or sharing screenshots.
