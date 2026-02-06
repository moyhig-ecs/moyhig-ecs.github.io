This folder contains a tiny static site you can use for the Visual Studio Marketplace publisher page.

How to publish via GitHub Pages (quick):

1. Create a new repository named `<your-github-username>.github.io` on GitHub.
2. From this workspace, push the `gh-pages` folder to that repository and set it as the default branch, or copy files into the new repo.

Example commands (replace `youruser`):

```bash
cd gh-pages
git init
git add .
git commit -m "Initial Pages site"
git remote add origin git@github.com:youruser/youruser.github.io.git
git branch -M main
git push -u origin main
```

Once pushed, your site will be available at `https://youruser.github.io/`.

Alternative: Deploy via Netlify / Vercel by connecting this folder to a new site — they will provide a temporary domain like `your-site.netlify.app`.

Using a custom domain (e.g. `higashida.net`):
- Configure DNS to point to the host (GitHub Pages, Netlify, or Vercel instructions differ).
- If using GitHub Pages, add a `CNAME` file with `higashida.net` and configure DNS accordingly.

Security note: Marketplace publisher verification sometimes examines the publisher website; GitHub Pages or a Netlify site is usually acceptable.
