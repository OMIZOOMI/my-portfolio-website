# Om Sawkare · Interactive Portfolio

**Explore my work by opening a laptop in your browser.**

This portfolio doubles as a project. Pull up case studies in Finder, type `projects` in Terminal, or step into a 3D workspace and keep the same apps open as you switch views.

[**Open the live portfolio →**](https://omsawkare-portfolio.vercel.app/) · [Go straight to projects](https://omsawkare-portfolio.vercel.app/?view=reading#reading-projects)

[![Laptop view of the portfolio with Finder open to the Projects folder against the Beach workspace](docs/assets/portfolio-laptop.jpg)](https://omsawkare-portfolio.vercel.app/)

## How to explore

- **Finder** — Open **Projects** to explore the work, or **Documents** for my résumé and certificates.
- **Terminal** — Try `help`, `projects`, `project veyra`, or `skills`.
- **Workspace** — Switch between the full-page desktop and the 3D laptop. In Laptop view, you can change the scenery or pause it.
- **Camera and Heat Sink** — Try on-device gesture effects in Camera, or find the Heat Sink arcade game under **Finder → Apps**. Camera access requires permission and camera data stays on the device.

On a phone or tablet, the site starts with a reading view that puts the work first. Select **Open interactive desktop** there to try the touch-friendly desktop.

## Selected work

| Project | What I built |
| --- | --- |
| [Veyra](https://omsawkare-portfolio.vercel.app/projects/veyra) | A website QA tool that shows the page and evidence behind each finding. |
| [Adobe Brand Audit](https://omsawkare-portfolio.vercel.app/projects/adobe-brand-audit) | A hackathon tool that checks a brand website from four angles and combines the results in one report. |
| [White Box Detection](https://omsawkare-portfolio.vercel.app/projects/white-box) | A computer vision project to spot a small white paper box among similar-looking objects. |

## Under the surface

**One desktop, two views.** The 3D laptop displays the same live React desktop used in Screen view. Moving the desktop between views preserves open windows and in-progress work. Zustand manages the desktop, window state, and display preferences.

**Load the 3D scene on demand.** The reading route renders independently, and Screen view defers the laptop model and scenery until Laptop view is requested. The laptop waits for the model, lighting, and desktop before revealing the scene. If 3D startup fails, visitors can retry or continue in Screen view.

**Share a project directly.** The same project catalogue powers Finder, Terminal, and the public case-study routes. Those routes can be opened directly without starting the desktop.

Built with **Next.js App Router**, **React**, **TypeScript**, **Three.js / React Three Fiber**, **Zustand**, and **MediaPipe Tasks Vision**. Hosted on Vercel.

## Run locally

Use Node.js 24 and npm.

```sh
git clone https://github.com/OMIZOOMI/my-portfolio-website.git
cd my-portfolio-website
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). For a production preview, run `npm run build` followed by `npm start`.

```sh
npm run lint
npm exec -- tsc --noEmit
node --test
npm run build
```

The build checks the bundled MediaPipe model and WebAssembly files before compiling. For deployments on a different domain, set `PORTFOLIO_PUBLIC_ORIGIN` to its public HTTPS origin before building.

## Asset credits

See the [laptop model license](public/macbook.glb/license.txt), [workspace media provenance](public/workspaces/provenance.json), [music credits](docs/music-provenance.md), and [keyboard sound license](public/sounds/keyboard/LICENSE.txt).

---

Made by **Om Sawkare** · [GitHub](https://github.com/OMIZOOMI) · [LinkedIn](https://www.linkedin.com/in/om-sawkare)
