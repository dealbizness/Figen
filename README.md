# Fi-Gen — Immersive Trade & Growth Website

A complete React + JavaScript website starter for Fi-Gen, built with Vite, React Router, Three.js and GSAP. The visual direction is an original interpretation of premium 3D studio websites: it does **not** copy Bonanza Studios' source code, assets or exact creative work.

## Included

- Immersive procedural Three.js hero scene (wireframe globe, orbit paths, shipment markers, pointer parallax).
- GSAP entrance/reveal animations, scroll progress and CSS motion details.
- Responsive layout, keyboard focus states and reduced-motion support.
- Both business divisions: Global Trade & Logistics and B2B Growth & Digital Marketing.
- Home, About, Services, Contact and nine service detail routes.
- Contact form with a Cloudflare Pages Function using Resend for email delivery.
- SEO basics: titles/description, canonical, Open Graph metadata, robots.txt, sitemap.xml and favicon.
- Vite production build and Cloudflare Pages deployment configuration.

## Requirements

- Node.js 20 LTS or newer (Node 22 LTS recommended).
- npm.
- A GitHub repository and Cloudflare account for deployment.

## 1. Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## 2. Test the production build

```bash
npm run build
npm run preview
```

The static build is written to `dist/`. The Cloudflare Pages contact function is in `functions/api/contact.js` and runs on Cloudflare Pages; the standard Vite preview server does not run Pages Functions.

## 3. Configure contact email delivery

The form POSTs to `/api/contact`. It will show a clear setup message until the server-side environment variables are configured. Email delivery uses Resend; no API secret is exposed to the browser.

1. Create/verify a sending domain in [Resend](https://resend.com/).
2. Create a Resend API key.
3. Copy `.dev.vars.example` to `.dev.vars` for local Pages Functions testing, then set:
   - `RESEND_API_KEY`: your Resend API key.
   - `CONTACT_TO`: the inbox that should receive enquiries.
   - `CONTACT_FROM`: a sender address on the domain verified with Resend, e.g. `Fi-Gen Website <website@your-verified-domain.com>`.
4. In Cloudflare Pages, open **Settings → Variables and Secrets** and add the same values. Mark `RESEND_API_KEY` as a secret.
5. If you need cross-origin requests from another host, configure `ALLOWED_ORIGIN` as comma-separated exact origins. For the same-origin production site it can be omitted.

Do not commit `.dev.vars` or API keys. If the email integration is not configured, the form will not claim that a message was sent.

To run the Pages Function locally, install Wrangler if needed and use:

```bash
npx wrangler pages dev dist
```

For local function testing, build first and keep `.dev.vars` in the project root. Depending on your Wrangler setup, run the Vite development server for UI work and `wrangler pages dev dist` when testing the API route.

## 4. Push to GitHub

Create an empty repository, then run from this project folder:

```bash
git init
git add .
git commit -m "Build Fi-Gen immersive website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/fi-gen-immersive-website.git
git push -u origin main
```

Replace the remote URL with your repository URL. If Git is already initialised, skip `git init` and check `git remote -v` before adding a remote.

## 5. Deploy to GitHub Pages (repository URL: `/Figen/`)

This repository includes `.github/workflows/deploy.yml` and a Vite base path for `https://dealbizness.github.io/Figen/`.

1. Upload **all extracted project files and folders** to the repository root. Do not upload only the ZIP file.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. Push the project files to the `main` branch, or run the workflow from **Actions → Deploy Fi-Gen to GitHub Pages → Run workflow**.
5. Wait for the workflow to complete, then open `https://dealbizness.github.io/Figen/`.
6. Direct links to service pages use a GitHub Pages `404.html` fallback. GitHub Pages is static hosting, so the `/api/contact` Cloudflare Pages Function will not run there. To enable email delivery, deploy the same repository to Cloudflare Pages and configure the Resend environment variables.

## 6. Deploy with Cloudflare Pages

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Select your GitHub repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Build output directory: `dist`.
6. Use Node.js 20+ in the build environment.
7. Deploy, then add the contact environment variables described above.
8. Add your custom domain `fi-gen.com` in the Pages custom domains area and follow Cloudflare's DNS instructions.
9. Once the final production domain is confirmed, ensure the canonical URL, Open Graph URL and sitemap all match the preferred host (`https://fi-gen.com` or `https://www.fi-gen.com`).

The included `public/_redirects` enables SPA route fallback for client-side routes. The `functions/` folder is automatically detected by Cloudflare Pages.

## 7. Project map

```text
fi-gen-immersive-website/
├── functions/api/contact.js        # Cloudflare Pages contact endpoint
├── public/                         # favicon, robots, sitemap, SPA redirects
├── src/
│   ├── components/                 # navbar, footer, contact form, 3D scene
│   ├── data/services.js            # service content and route slugs
│   ├── hooks/                      # reduced-motion and GSAP reveal hooks
│   ├── pages/                      # Home, About, Services, Contact, service details
│   ├── sections/                   # homepage sections
│   ├── styles/                     # global, component and animation styles
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
└── wrangler.toml
```

## 8. Pages and services

- `/` — cinematic homepage and both service divisions
- `/about` — approach and principles
- `/services` — all service groups
- `/uk-customs`
- `/singapore-customs`
- `/importer-of-record`
- `/freight-logistics`
- `/trade-consultancy`
- `/b2b-lead-generation`
- `/digital-marketing`
- `/website-development`
- `/market-expansion`
- `/contact`

## 9. Before launch

- Confirm `hello@fi-gen.com` is a working inbox or replace it with your real contact address.
- Add your approved logo and brand assets if available.
- Confirm service scope, legal entity details, privacy policy, cookie/analytics requirements and applicable jurisdictional terms with a qualified adviser.
- Add a privacy notice explaining the enquiry data collected and how it is handled.
- Test the contact endpoint on the deployed Pages domain.
- Run `npm run build` before pushing changes.
- Test on current Chrome, Safari, Firefox, iOS Safari and Android Chrome; test keyboard navigation and reduced-motion settings.
- Review page titles, metadata, sitemap and all links before indexing.

## Service scope note

The copy is intentionally careful: customs, Importer of Record, freight and compliance services depend on shipment details, product eligibility, jurisdiction, partner availability and the agreed scope. Avoid publishing guarantees about clearance, approval, delivery timing, leads or revenue unless substantiated and contractually appropriate.
