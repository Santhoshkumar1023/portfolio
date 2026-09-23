# Santhoshkumar M — Portfolio

Frontend Engineer & React.js Developer Portfolio website.

## 🚀 Live Demo
Deployable directly to [Netlify](https://www.netlify.com/).

## 🛠️ Tech Stack
- **HTML5 & CSS3** (Vanilla CSS with design tokens, glassmorphism, responsive grid & flexbox)
- **JavaScript (ES6+)** (Interactive cursor, scroll animations, IntersectionObserver)
- **Google Fonts** (Bebas Neue, DM Serif Display, DM Mono, Outfit)

## 📦 Deployment to Netlify

### Option 1: Netlify Git Integration (Recommended - Zero Configuration)
1. Go to [Netlify Dashboard](https://app.netlify.com/).
2. Click **Add new site** > **Import an existing project**.
3. Choose **GitHub** and select the `Santhoshkumar1023/portfolio` repository.
4. Netlify will automatically detect `netlify.toml`:
   - **Publish directory:** `.`
   - **Build command:** *(leave empty)*
5. Click **Deploy portfolio**. Any future `git push` to `main` will trigger automatic deployments!

### Option 2: GitHub Actions CI/CD
A GitHub Actions workflow is provided at `.github/workflows/netlify.yml`.
To use it:
1. In your GitHub repository, navigate to **Settings** > **Secrets and variables** > **Actions**.
2. Add the following repository secrets:
   - `NETLIFY_AUTH_TOKEN`: Your Netlify Personal Access Token (from User Settings > Applications > New access token).
   - `NETLIFY_SITE_ID`: Your Site API ID (from Site Configuration > General > Site details).
3. Pushes to `main` will automatically deploy via GitHub Actions.
