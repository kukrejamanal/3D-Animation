# Ajmera Manhattan — Interactive 3D Tower-to-Flat Walkthrough

Client-ready 3D architectural sales gallery for **Ajmera Manhattan, i-Land, Wadala (E)** (Towers 4A & 4B, MahaRERA No. PR1180002500822). Works on desktop and mobile browsers with zero build step.

## Deploy to GitHub Pages (Free Client Link)
1. Create a new GitHub repository and upload `index.html` and the `assets/` folder at the repository root.
2. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. Share the generated `https://<your-username>.github.io/<repo-name>/` URL with clients.

## Deploy to Vercel (Fastest Global CDN)
1. Push this folder to GitHub (or drag-and-drop it into Vercel).
2. No build command is needed — it deploys as a static site immediately.

## Test Locally
Run a quick local server inside this folder so the browser loads the GLB furniture and HDRI assets:
```bash
npx serve .
# or
python3 -m http.server 8080
```
