# LifeBeam

**See your life. Feel your time.**

LifeBeam is a privacy-first, single-file web app that turns a person's life timeline into a beam of light. It visualizes elapsed and remaining reference time, marks meaningful life moments along the beam, and generates shareable 1080 × 1920 posters — without accounts, tracking, a backend, or external runtime dependencies.

**Live demo:** https://keten52511.github.io/lifebeam/lifebeam-v3-0.html

![LifeBeam preview](docs/assets/lifebeam-preview.png)

## Why LifeBeam?

Most time tools count down to a deadline. LifeBeam takes a quieter approach: it makes the shape of a lifetime visible. A user chooses a birth date and a reference endpoint (80 years by default), and LifeBeam renders the journey as one continuous beam — the part already lived, the present moment, and the time still ahead.

The reference endpoint is only a visual scale chosen by the user. It is **not** a life-expectancy prediction and does not provide medical or health advice.

## Features

- **Life-progress visualization** — elapsed time, remaining reference time, today's progress, and the current year's progress, updated in real time.
- **Moments on the beam** — add meaningful past or future dates and see them positioned proportionally along the life timeline; nearby moments aggregate into readable badges.
- **Poster studio** — three distinct 1080 × 1920 poster styles (COSMIC, MINIMAL, and GOLDEN HOUR) with editable title, motto, and optional data fields.
- **QR sharing** — posters include a QR code that returns viewers to the live LifeBeam page.
- **Local backup and restore** — export or import a JSON backup containing the profile, moments, and preferences.
- **Reduced-motion support** — decorative animation can be disabled while keeping the visualization precise.
- **Mobile-friendly layout** — designed for phones first, while remaining usable on desktop browsers.

## Privacy by design

LifeBeam is intentionally built so personal data does not need to leave the device:

- No account or registration.
- No backend, analytics, advertising, or tracking.
- Birth information and life moments are stored in the browser's local storage.
- No external fonts, scripts, or runtime API calls.
- Backup files are created and imported locally by the user.

Because data is stored locally, clearing browser site data removes it unless the user has exported a backup.

## Technology

LifeBeam is a self-contained HTML application using:

- Semantic HTML and modern CSS
- Vanilla JavaScript
- Canvas for the life beam and poster rendering
- Browser local storage for persistence
- An inlined QR-code implementation
- GitHub Pages for static hosting

There is no build step and no package installation required.

## Run locally

Clone the repository and open the app file in a browser:

```bash
git clone https://github.com/Keten52511/lifebeam.git
cd lifebeam
```

Then open `lifebeam-v3-0.html` directly, or serve the directory with any static file server:

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000/lifebeam-v3-0.html`.

## Project structure

```text
.
├── lifebeam-v3-0.html      # Complete self-contained application
├── README.md               # Project overview
├── CHANGELOG.md            # Release history
├── CONTRIBUTING.md         # Contribution guide
├── SECURITY.md             # Security and privacy reporting
├── LICENSE                 # MIT License
└── docs/
    └── assets/             # Repository preview assets
```

## Current release

The current public release is **v3.2**, published on GitHub Pages on 6 December 2026. It introduced redesigned poster templates, aggregation for nearby life moments, and a 1.3-second first-lighting transition while preserving the core calculation, local-data format, backup compatibility, and QR destination.

See [CHANGELOG.md](CHANGELOG.md) for the release history.

## Roadmap

- Improve poster saving and sharing in mobile in-app browsers.
- Continue accessibility and small-screen layout refinement.
- Add automated regression checks for date calculations and backup compatibility.
- Evaluate additional language support without compromising the zero-dependency design.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing, especially the privacy and compatibility constraints that define the project.

## License

LifeBeam is available under the [MIT License](LICENSE).

---

## 中文简介

**看见生命，感受时间。**

LifeBeam 是一个注重隐私的单文件网页应用。它把人生时间线呈现为一道光束，展示已经走过的时间、剩余参考时间、今日与本年度进度；用户还可以把重要人生时刻标记在光束上，并生成 1080 × 1920 的生命海报。

LifeBeam 不需要注册账号，没有后端、统计、广告或追踪。出生信息与人生时刻只保存在当前设备的浏览器中，页面不加载外部字体或脚本。预设寿命只是用户自行选择的时间参考终点，不是寿命预测，也不构成健康建议。

在线体验：https://keten52511.github.io/lifebeam/lifebeam-v3-0.html
