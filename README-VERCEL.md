# Constellink — Vercel deployment

## Deploy

1. Extract this project folder and push its contents to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the project root as the repository root (the folder containing `package.json`).
4. Vercel uses the included `vercel.json` settings:
   - Install command: `npm ci`
   - Build command: `npm run build`
   - Output directory: `dist`
   - Framework: Vite
5. Click **Deploy**.

## Local verification

Requires Node.js 20.19+ or 22.12+.

```bash
npm ci
npm run build
npm run preview
```

The Vercel rewrite sends client-side routes (such as `/play`, `/explore`, and `/game/answer`)
back to `index.html`, so refreshing a nested route will not produce a 404.

Do not set the Vercel output directory to `public` or the repository root. It must be `dist`.
