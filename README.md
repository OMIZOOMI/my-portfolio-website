# Om Sawkare · Interactive Portfolio

**Hi, I’m Om. I build tools that help people see what happened and figure out what to do next.**

This is my portfolio, built as a desktop you can explore in your browser. Open a project in Finder, type a command in Terminal, or jump straight to the case studies.

[**Try the desktop →**](https://omsawkare-portfolio.vercel.app/?view=desktop) · [Browse the projects](https://omsawkare-portfolio.vercel.app/?view=reading#reading-projects)

## Why I built a desktop

A conventional portfolio would have been a clean page with a grid of projects. I wanted to make something more personal, something that felt like the place where I actually do the work. My Mac is my everyday desktop. I move between Finder, Terminal, and a handful of open windows all day, and I wanted you to get a little of that experience when you visit.

That’s why the windows behave like windows. You can open a project, leave it where it is, try another app, and come back to it. I also added a few things I’d enjoy on my own desktop. The Workspace menu lets you trade the beach for a forest, and there’s a little arcade game tucked away in Finder. You can spend a minute playing around or go straight to the work.

[![Looping demo of the live portfolio showing Finder, Screen view, Terminal, Heat Sink, and the forest workspace](docs/assets/portfolio-demo.gif)](https://omsawkare-portfolio.vercel.app/?view=desktop)

[View a still preview](docs/assets/portfolio-laptop.jpg)

## Start with a project

| Project | The idea |
| --- | --- |
| [Veyra](https://omsawkare-portfolio.vercel.app/projects/veyra) | A website checker that shows what broke, where it happened, and the evidence behind it. |
| [Adobe Brand Audit](https://omsawkare-portfolio.vercel.app/projects/adobe-brand-audit) | A hackathon project that checks how well people and AI assistants can find, read, and use a brand website. |
| [White Box Detection](https://omsawkare-portfolio.vercel.app/projects/white-box) | A model that spots a small white box among lookalikes in a camera feed. |

## Take a look around

Open **Finder → Documents** for my résumé and certificates, or try `projects` in **Terminal**. The **Workspace** menu lets you zoom out to the 3D laptop without losing your place.

If you have a minute, **Finder → Apps → Heat Sink** is a small arcade game I built. **Camera** also reacts to hand gestures when you turn it on. Camera data stays on your device.

Browsing on a phone? The portfolio opens as a page by default. You can still try the interactive desktop whenever you like.

<details>
<summary><strong>How the desktop works</strong></summary>

**One desktop, two views.** The 3D laptop displays the same live React desktop used in Screen view. Moving the desktop between views preserves open windows and in-progress work. Zustand manages the desktop, window state, and display preferences.

**Load the 3D scene on demand.** The reading route renders independently, and Screen view defers the laptop model and scenery until Laptop view is requested. The laptop waits for the model, lighting, and desktop before revealing the scene. If 3D startup fails, visitors can retry or continue in Screen view.

**Share a project directly.** The same project catalogue powers Finder, Terminal, and the public case-study routes. Those routes can be opened directly without starting the desktop.

Built with **Next.js App Router**, **React**, **TypeScript**, **Three.js / React Three Fiber**, **Zustand**, and **MediaPipe Tasks Vision**. Hosted on Vercel.

</details>

<details>
<summary><strong>Run it locally</strong></summary>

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

</details>

## Asset credits

See the [laptop model license](public/macbook.glb/license.txt), [workspace media provenance](public/workspaces/provenance.json), [music credits](docs/music-provenance.md), and [keyboard sound license](public/sounds/keyboard/LICENSE.txt).

---

Made by **Om Sawkare** · [GitHub](https://github.com/OMIZOOMI) · [LinkedIn](https://www.linkedin.com/in/om-sawkare)
