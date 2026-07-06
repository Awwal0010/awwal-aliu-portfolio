# Awwal Aliu — Portfolio Website

A clean, minimal portfolio website built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com). Designed for speed, clarity, and a bold newsletter call-to-action.

All content is **placeholder** and clearly marked for easy replacement.

---

## Tech Stack

- **Framework:** Astro 7 (static site generation)
- **Styling:** Tailwind CSS
- **Fonts:** [Khand](https://www.fontshare.com/fonts/khand) & [Switzer](https://www.fontshare.com/fonts/switzer) via Fontshare
- **Hosting target:** Cloudflare Pages (Free Plan)

---

## Getting Started

### Prerequisites

- Node.js 22.12.0 or later
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

### Build

```bash
npm run build
```

Output is generated in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

---

## Deployment to Cloudflare Pages

### Option 1: Connect via Git (Recommended)

1. Push this project to a GitHub or GitLab repository.
2. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com).
3. Go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
4. Select your repository.
5. Configure the build settings:

| Setting | Value |
|---------|-------|
| **Framework preset** | Astro |
| **Build command** | `npm run build` |
| **Build output directory** | `dist` |
| **Node.js version** | `22` (set via environment variable `NODE_VERSION=22`) |

6. Click **Save and Deploy**.

### Option 2: Direct Upload (Wrangler CLI)

```bash
npm install -g wrangler
npm run build
npx wrangler pages deploy dist --project-name=awwal-aliu-portfolio
```

### Custom Domain

After deployment, go to your Cloudflare Pages project → **Custom domains** → add your domain (e.g. `awwalaliu.com`).

Update the `site` URL in `astro.config.mjs` to match your production domain:

```js
export default defineConfig({
  site: 'https://your-domain.com',
  // ...
});
```

---

## Project Structure

```
awwal-aliu-portfolio/
├── public/
│   ├── favicon.svg          # Site favicon (placeholder)
│   ├── robots.txt           # Search engine directives
│   └── images/
│       ├── og-placeholder.svg
│       └── project-*.svg    # Placeholder project images
├── src/
│   ├── components/
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── NewsletterForm.astro
│   │   └── ProjectCard.astro
│   ├── layouts/
│   │   └── Layout.astro     # Base layout with SEO & fonts
│   ├── pages/
│   │   ├── index.astro      # Home
│   │   ├── about.astro      # About
│   │   └── projects.astro   # Projects
│   └── styles/
│       └── globals.css      # Tailwind + custom utilities
├── astro.config.mjs         # Astro + Tailwind v4 + sitemap config
└── package.json
```

---

## Replacing Placeholder Content

All placeholder text is prefixed with `[PLACEHOLDER]` for easy searching.

### Global Search

Search the project for `[PLACEHOLDER]` to find every item that needs replacing.

### Key Files to Update

| Content | File(s) |
|---------|---------|
| Site URL & SEO | `astro.config.mjs`, `public/robots.txt` |
| Home hero & intro | `src/pages/index.astro` |
| About sections | `src/pages/about.astro` |
| Project listings | `src/pages/projects.astro` |
| Newsletter copy | `src/components/NewsletterForm.astro` |
| Images | `public/images/` |
| Favicon | `public/favicon.svg` |
| Open Graph image | `public/images/og-placeholder.svg` |

### Project Cards

Edit the `projects` array in `src/pages/projects.astro`:

```astro
const projects = [
  {
    title: 'Your Project Name',
    description: 'Your project description.',
    image: '/images/your-screenshot.jpg',
    imageAlt: 'Screenshot of Your Project',
    link: 'https://your-project-url.com',
    linkLabel: 'View Project',
  },
  // ...
];
```

---

## Connecting the Newsletter Form

The newsletter form in `src/components/NewsletterForm.astro` is a frontend-only placeholder. To connect it to a provider:

### ConvertKit

```html
<form action="https://app.convertkit.com/forms/YOUR_FORM_ID/subscriptions" method="post">
  <input type="email" name="email_address" required />
  <button type="submit">Subscribe</button>
</form>
```

### Beehiiv

Use Beehiiv's embed code or API endpoint as the form `action`.

### MailerLite

```html
<form action="https://assets.mailerlite.com/json/YOUR_FORM_ID/subscribe" method="post">
  <input type="email" name="fields[email]" required />
  <button type="submit">Subscribe</button>
</form>
```

### General Steps

1. Open `src/components/NewsletterForm.astro`.
2. Replace `action="#"` with your provider's form endpoint.
3. Update input `name` attributes to match your provider's requirements.
4. Add any hidden fields your provider requires (e.g. form ID, tags).
5. Remove the placeholder notice at the bottom of the form.
6. Test the form in production (some providers block localhost submissions).

---

## Design System

| Token | Value |
|-------|-------|
| White | `#FFFFFF` |
| Black | `#000000` |
| Accent (Violent Red) | `#E10600` |
| Heading font | Khand 700 |
| Body font | Switzer 400 |
| Max content width | 960px |

---

## Performance & SEO

- Static HTML generation (minimal JavaScript)
- Lazy-loaded images on project cards
- Semantic HTML with proper heading hierarchy
- Accessible form labels and skip navigation link
- Auto-generated sitemap via `@astrojs/sitemap`
- Open Graph and Twitter Card meta tags
- `robots.txt` included

---

## License

Private portfolio project for Awwal Aliu.
