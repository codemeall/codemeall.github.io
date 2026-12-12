# Abdul Aziz - Portfolio

Personal portfolio for [Abdul Aziz](https://codemeall.github.io), a Lead Software Engineer specializing in mobile products, full-stack platforms, backend APIs, and reusable SDK architecture.

The engineering blog is published at [iamabdulaziz.com/blog](https://iamabdulaziz.com/blog/). This repository keeps the portfolio and redirects old `/blog/` URLs there.

## About Me

I am a Lead Software Engineer with more than 10 years of experience delivering production software across mobile and web platforms. I lead products from architecture through release and build solutions for iOS, Android, Huawei, and the web.

My core areas of work include:

- Mobile applications with React Native, Flutter, Swift, and Kotlin
- Reusable native and cross-platform SDKs
- Frontend platforms with React, Vue, and Next.js
- Backend services and APIs with Node.js, Python, and PHP
- Engineering leadership, architecture, consulting, and application delivery

## About This Repository

This repository contains the source for my GitHub Pages portfolio. The site presents my background, skills, technology stack, services, résumé, and contact details.

Key features of the homepage:

- One scroll-driven story aimed at both hiring managers and clients: hero, manifesto, end-to-end ownership stack, AI team, services, "where to start" guide, experience, tech stack, engagement models and contact.
- Services that cover product engineering plus three AI offerings: hiring my hybrid (human + AI agent) team, building an AI team for your business, and mentoring/monitoring agents you already run.
- Interactive effects with no JS dependencies: particle-network hero, typed delivery console, scroll-scrubbed manifesto, pinned 3D layer stack, orbiting agent diagram, filterable bento grid, tabbed audience guide, scroll-drawn timeline, logo marquees, spotlight cards, magnetic buttons and a custom cursor.
- Respects `prefers-reduced-motion`, works without JavaScript, and is responsive down to small phones.
- Standalone profile page. Blog links and `/blog/` paths redirect to [iamabdulaziz.com/blog](https://iamabdulaziz.com/blog/).

## Built With

- HTML5 and CSS3
- JavaScript
- [Jekyll](https://jekyllrb.com/) and Kramdown
- [Bootstrap 5](https://getbootstrap.com/) and [GSAP](https://gsap.com/) (profile page)
- Font Awesome
- GitHub Pages

## Repository Structure

```text
.
|-- _config.yml          # Jekyll site configuration
|-- _layouts/            # Shared page layout
|-- _archived_posts/     # Former Jekyll posts, excluded from the build
|-- AGENTS.md            # Notes for AI agents working in this repo
|-- assets/              # Images, technology icons, and résumé
|-- blog/                # Static redirects to iamabdulaziz.com/blog
|-- index.html           # Main portfolio page
|-- site.css             # Homepage styling
|-- site.js              # Homepage animations and interactions
|-- profile.html         # Standalone profile page
|-- enhanced.css         # Profile styling
`-- enhanced.js          # Profile interactions
```

## Run Locally

Ruby and Jekyll are required to render the site locally.

```bash
gem install jekyll jekyll-seo-tag
jekyll serve
```

Open `http://localhost:4000` in a browser. Jekyll watches the project files and rebuilds the site as they change.

Changes pushed to `master` are published at [codemeall.github.io](https://codemeall.github.io).

## Contact

- GitHub: [@codemeall](https://github.com/codemeall)
- LinkedIn: [Abdul Aziz](https://in.linkedin.com/in/abdulaziz-codemeall)
- Email: [mdab.aziz01@gmail.com](mailto:mdab.aziz01@gmail.com)
