# Anmol | Portfolio

Personal portfolio website of **Anmol**, a Computer Science undergraduate (B.Tech, graduating 2027) who builds cloud-hosted, API-driven and AI-integrated applications.

**Live site:** [anmolghill.me](https://anmolghill.me)

## What's on the site

- **About:** a short introduction and what I'm looking for (internships and entry-level software engineering roles in Bengaluru)
- **Projects:** [SafeTour](https://github.com/AnmolGhill/SafeTourAI) and [HALO](https://github.com/AnmolGhill/HALO), with what I built and the technologies used
- **Skills:** languages, core CS, web and backend, databases, cloud and DevOps, AI / LLM
- **Achievements:** Smart India Hackathon 2025 National Finalist, Techackthon finalist, 300+ coding problems solved
- **Education and certifications**
- **Contact:** email and social links

## Features

- Single-page layout with a fixed identity panel and a section menu that highlights the section you are reading
- Responsive design that works on phones, tablets and desktops
- Automatic light and dark mode that follows the visitor's system setting
- Keyboard-friendly navigation with visible focus outlines
- Respects the "reduce motion" setting
- No frameworks or build step: plain HTML, CSS and a small amount of JavaScript

## Tech stack

| Part | Choice |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Behaviour | Vanilla JavaScript (IntersectionObserver for the active menu item) |
| Fonts | Bricolage Grotesque and IBM Plex Sans via Google Fonts |

## Project structure

```
.
├── index.html   # the whole site: markup, styles and script
└── README.md
```

## Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/AnmolGhill/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` in your browser, or serve the folder:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the repository to GitHub with `index.html` in the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save.
4. For a custom domain such as `anmolghill.me`, add it under **Custom domain** and set the DNS records your domain provider asks for.

## Customise it

- **Content:** edit the text inside each `<section>` in `index.html`.
- **Colours:** change the variables at the top of the `<style>` block (`--accent`, `--bg`, `--ink` and the dark-mode set).
- **Fonts:** update the Google Fonts link in `<head>` and the `--display` and `--text` variables.

## Contact

- Email: [er.anmolghill@gmail.com](mailto:er.anmolghill@gmail.com)
- LinkedIn: [linkedin.com/in/AnmolGhill](https://www.linkedin.com/in/AnmolGhill)
- GitHub: [github.com/AnmolGhill](https://github.com/AnmolGhill)
- LeetCode: [leetcode.com/u/anmolghill](https://leetcode.com/u/anmolghill)

## License

© 2026 Anmol. All rights reserved. Please don't copy the personal content (text, project descriptions) without permission. Feel free to take inspiration from the layout.
