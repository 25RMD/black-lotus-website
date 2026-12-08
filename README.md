# Black Lotus — Software Agency Website

Marketing site and blog for **Black Lotus**, a software development agency. Built to feel premium and fast, with shader-driven visuals, smooth scrolling and a Markdown blog with solid SEO.

**Live site:** [blacklotusdev.org](https://blacklotusdev.org)

## Features

- **Animated hero and visuals.** WebGL gradient shaders (`@paper-design/shaders-react`, OGL), light rays and a Three.js scene.
- **Motion design.** GSAP and Framer Motion animations, SplitType text reveals, a custom cursor, magnetic buttons and Lenis smooth scroll.
- **Agency sections.** Services grid, process flow, project gallery and slider, tech stack, testimonials, FAQ and an expanding contact CTA.
- **Markdown blog.** Posts in `src/content/posts/` parsed with gray-matter and rendered with `react-markdown`, GFM, GitHub-style alerts and syntax-highlighted code blocks.
- **SEO.** Article JSON-LD structured data, sitemap, robots.txt and an `llms.txt` for AI crawlers.
- **Ambient audio** player with user control.

## Tech stack

- **React 19**, **TypeScript**, **React Router 7** (framework mode)
- **Vite**, **Tailwind CSS 4**, Radix UI primitives, class-variance-authority
- **Three.js**, OGL, Paper Design shaders
- **GSAP**, **Framer Motion**, Lenis, SplitType

## Project structure

```
src/
├── components/        # page sections (Hero, Services, Projects, FAQ…)
│   ├── blog/          # blog post header, author card, JSON-LD, share bar
│   └── ui/            # reusable primitives (button, toast, light rays…)
└── content/posts/     # Markdown blog posts
public/                # static assets, sitemap, robots.txt, llms.txt
```

## Running locally

```bash
npm install
npm run dev
npm run build
```

## Writing a blog post

Add a Markdown file to `src/content/posts/` with front matter (title, date, description and so on). It's picked up automatically at build time.
