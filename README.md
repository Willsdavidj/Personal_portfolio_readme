<div align="center">

<img src="public/og-image.png" alt="David Willson John Britto: Release & Cloud Engineer. Azure DevOps, Docker, Kubernetes." width="720" />

# Personal Portfolio

**The portfolio site of David Willson John Britto, a DevOps, Release and Cloud Engineer.**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-manifest-326CE5?logo=kubernetes&logoColor=white)

**Live site:** https://portfolio-dun-ten-85.vercel.app

</div>

---

## Table of contents
1. [Overview](#overview)
2. [Features](#features)
3. [Tech stack](#tech-stack)
4. [Project structure](#project-structure)
5. [Getting started](#getting-started)
6. [Editing the content](#editing-the-content)
7. [Docker](#docker)
8. [Kubernetes](#kubernetes)
9. [Deployment](#deployment)
10. [Design, accessibility and performance](#design-accessibility-and-performance)
11. [Known limitations and next steps](#known-limitations-and-next-steps)
12. [License](#license)

---

## Overview
A single-page portfolio that presents my experience, projects, skills and certifications to recruiters and hiring managers. It is also a working example of the delivery workflow I describe on it: the same app is containerized with Docker, deployed to Kubernetes with a declarative manifest, and hosted on Vercel.

The goals were:
- **Make the first ten seconds count.** The hero states who I am, what I do and how to reach me.
- **Let visitors explore instead of scroll.** A built-in search window, a command palette and quick navigation.
- **Stay honest and consistent with my resume.** All content comes from one data file, so the site, the search results and the resume do not drift apart.

## Features
- **Interactive search window.** A browser-style search in the hero. Visitors can type a question or use quick-search buttons (Certifications, Achievements, Projects, Experience, Skills, About, Education, Contact) and get result cards built from the portfolio's own content.
- **Command palette.** Press `Ctrl` + `K` (or `Cmd` + `K`) to jump to any section, download the resume or copy the email address.
- **Project case studies.** Three projects with graphics, tech stacks and an architecture diagram drawn as inline SVG.
- **Skills grouped by depth.** Strong, Working knowledge and Learning, so nothing is overstated.
- **Certification badges** with verified status, and an "in progress" state for exams still being prepared.
- **Resume download** that always saves under the file's own name, with redirects from older resume URLs.
- **Back-to-top button** with a scroll-progress ring, a fast ease-out scroll and instant stop when the visitor scrolls.
- **Polished motion.** Scroll reveals, a count-up metrics bar and floating skill tags, all disabled for visitors who prefer reduced motion.
- **Responsive layout** from 320 px phones to wide desktops, with safe-area support for notched phones.
- **SEO and sharing.** Page title and description, Open Graph and Twitter cards, and a generated 1200 x 630 social preview image.

## Tech stack
| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, `tw-animate-css`, custom CSS tokens (OKLCH colours) |
| UI primitives | Radix UI, `cmdk` (command palette), `lucide-react` icons |
| Fonts | Geist and Geist Mono via `next/font` |
| Analytics | `@vercel/analytics` |
| Packaging | Docker (Node 20 Alpine), Next.js `standalone` output |
| Orchestration | Kubernetes Deployment and NodePort Service (`k8s.yaml`) |
| Hosting | Vercel |
| Package manager | pnpm (a `bun.lock` is also present) |

## Project structure
```
.
├── app/                    # Next.js App Router: layout, page, global styles, error boundary
├── components/             # Page sections and UI building blocks
│   ├── hero.tsx            #   hero, tech ticker
│   ├── hero-search.tsx     #   interactive search window
│   ├── command-palette.tsx #   Ctrl/Cmd + K navigation
│   ├── stats.tsx           #   count-up metrics bar
│   ├── about.tsx, projects.tsx, experience.tsx, certifications.tsx,
│   │   skills.tsx, education.tsx, ai-tools.tsx, contact.tsx, footer.tsx
│   ├── pipeline-diagram.tsx#   architecture diagram (inline SVG)
│   ├── back-to-top.tsx, reveal.tsx, section-heading.tsx, tool-logo.tsx
│   └── ui/                 #   shared primitives (shadcn/ui style)
├── lib/
│   ├── profile.ts          # Single source of truth: contact details, skills, certifications
│   ├── search-index.ts     # Content and ranking for the search window
│   ├── tool-logos.ts       # Maps tool names to official logo files
│   └── utils.ts
├── public/                 # Resume PDF, favicons, social image, badges, logos, project graphics
├── Dockerfile              # Container image
├── k8s.yaml                # Kubernetes Deployment and Service
├── next.config.mjs         # Standalone output, resume headers and redirects
└── package.json
```

## Getting started

### Prerequisites
- Node.js 20 or later
- pnpm (`npm install -g pnpm`)

### Run locally
```bash
git clone <repository-url>
cd personal-portfolio
pnpm install
pnpm dev
```
Open http://localhost:3000. The page reloads as you edit.

### Production build
```bash
pnpm build
pnpm start
```

### Scripts
| Command | What it does |
|---|---|
| `pnpm dev` | Start the development server |
| `pnpm build` | Create an optimized production build |
| `pnpm start` | Serve the production build |

## Editing the content
Most changes need only two files:

| To change | Edit |
|---|---|
| Name, email, location, LinkedIn link, resume file name | `lib/profile.ts` |
| Skills (grouped by depth) | `skillCategories` in `lib/profile.ts` |
| Certifications, verification links, AZ-104 exam date | `certifications` in `lib/profile.ts` |
| "Results" tiles (releases, pipeline time, rollback time) | `results` in `lib/profile.ts` (tiles with no value are not shown) |
| What the search window can answer | `lib/search-index.ts` |
| Project text and tags | `components/projects.tsx` |
| Experience | `components/experience.tsx` |
| Resume PDF | Replace the file in `public/` and update `resume` and `resumeFile` in `lib/profile.ts` |
| Tool or skill logos | Add the file to `public/logos/tools/` and a rule in `lib/tool-logos.ts` |

Search results, the hero and the footer read from the same data, so a change in `lib/profile.ts` shows up everywhere.

## Docker
The image builds the app and serves it on port 3000.

```bash
# build
docker build -t portfolio:local .

# run
docker run --rm -p 3000:3000 portfolio:local
```
Open http://localhost:3000.

Publishing to a registry (replace the placeholders):
```bash
docker tag portfolio:local <registry-user>/portfolio:<version>
docker push <registry-user>/portfolio:<version>
```
Use a new version tag for every build. Re-using a tag leaves running pods on the old image.

## Kubernetes
`k8s.yaml` defines:
- a **Deployment** named `portfolio` with 2 replicas, listening on container port 3000
- a **Service** of type `NodePort` that exposes it on node port `30080`

Deploy to a local cluster such as Docker Desktop:
```bash
kubectl apply -f k8s.yaml
kubectl rollout status deployment/portfolio
kubectl get pods -l app=portfolio
```
Open http://localhost:30080, or use a port-forward if the NodePort is not reachable from your machine:
```bash
kubectl port-forward svc/portfolio 3000:3000
```

Ship a new version with a rolling update, and roll back if it fails:
```bash
kubectl set image deployment/portfolio portfolio=<registry-user>/portfolio:<new-version>
kubectl rollout status deployment/portfolio
kubectl rollout undo deployment/portfolio
```

Troubleshooting a pod that will not start:
```bash
kubectl describe pod <pod-name>   # read the Events section
kubectl logs <pod-name>
```
A pod stuck on `ErrImageNeverPull` means the image is not available to the cluster and the image pull policy forbids pulling it. Push the image to a registry and use `imagePullPolicy: IfNotPresent` or `Always`.

## Deployment
- **Vercel (live site):** the repository is connected to Vercel through its Git integration, which builds and deploys from `main` and creates preview deployments for other branches. Check the Vercel project settings for the exact production branch.
- **Container:** build the image, push it to a registry, then update the Deployment as shown above.

## Design, accessibility and performance
- **Design.** A dark, cloud-and-infrastructure theme with translucent panels, restrained motion and consistent spacing.
- **Accessibility.** Semantic landmarks, a skip-to-content link, visible focus rings, descriptive alt text, keyboard-operable search and command palette, and `prefers-reduced-motion`, `prefers-reduced-transparency` and `prefers-contrast` support. Automated WCAG 2.1 A/AA checks (axe) report no violations on the current build.
- **Mobile.** 16 px inputs (no zoom on focus), tap-friendly targets, hover styles limited to devices that can hover, and safe-area padding.
- **Performance.** Compressed WebP and PNG assets, all logos and photos served from the project itself (no third-party image requests), and animations limited to `transform` and `opacity`. Next.js image optimization is switched off (`images.unoptimized`), so images are served exactly as stored. Check the result yourself with Lighthouse in Chrome DevTools.

## Known limitations and next steps
Listed openly so the next change starts from the facts:
- **`typescript.ignoreBuildErrors` is `true`.** `pnpm build` skips type checking, and `components/ui/chart.tsx` (an unused generated file) has type errors. Remove that file or fix it, then turn type checking back on.
- **No `lint` setup.** The `lint` script exists but ESLint is not installed.
- **Dockerfile is single-stage.** It copies the whole folder before installing, has no `.dockerignore`, and runs `npm`, while the repository uses pnpm. A multi-stage build using Next.js standalone output would be smaller and faster to build.
- **Kubernetes manifest is minimal.** It has no CPU and memory requests or limits, and no readiness or liveness probes. Adding them is the next improvement.
- **Placeholders waiting for real values.** Certification verification links, the AZ-104 exam date and the "Results" metrics are scaffolded in `lib/profile.ts` and stay hidden until filled in.
- **Unused leftovers.** `components/case-studies.tsx` and `components/theme-provider.tsx` are not used by any page, and `next.config.mjs` still allows a remote image host that nothing loads from. They can be deleted.

## License
Copyright (c) David Willson John Britto. All rights reserved.

This is a personal portfolio. The source code, text, graphics and design are not licensed for reuse, copying or redistribution without written permission.
