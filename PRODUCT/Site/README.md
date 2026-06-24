# LoK8 — landing page

Single-file, static landing page for LoK8. Just open `index.html` in any browser.

## Deploy to GitHub Pages (5 minutes, free, gives you a public link)

1. **Create the repo on GitHub.** Sign in at <https://github.com>, click *New repository*. Name it `lok8-site` (or anything). Make it **Public**. Don't tick any of the "Initialise with..." boxes. Click *Create repository*.

2. **Push this folder to it.** In Terminal:

   ```bash
   cd "path/to/your/LoK8/site"
   git init
   git add index.html README.md
   git commit -m "Initial landing page"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/lok8-site.git
   git push -u origin main
   ```

   Replace `<your-github-username>` with your actual handle.

3. **Turn on GitHub Pages.** In the repo on github.com, go to **Settings → Pages**. Under *Source*, choose **Deploy from a branch**. Under *Branch*, choose **main** and folder **/ (root)**. Click *Save*.

4. **Wait ~60 seconds.** Refresh the Pages settings panel. GitHub will show your public URL — it'll be of the form `https://<your-github-username>.github.io/lok8-site/`. Share that.

## Updating the page later

Edit `index.html`, then in the same folder:

```bash
git add index.html
git commit -m "Update copy"
git push
```

GitHub Pages will redeploy automatically in under a minute.

## Custom domain (optional)

If you own `lok8.au` (or similar), in **Settings → Pages → Custom domain**, enter the domain and follow GitHub's DNS instructions. Add an `A` or `CNAME` record at your registrar pointing to GitHub. SSL is auto-issued.

## Other hosts (if you prefer)

- **Netlify Drop**: drag the `site/` folder onto <https://app.netlify.com/drop>. Instant URL.
- **Vercel**: `npx vercel` inside this folder. Instant URL.
- **Cloudflare Pages**: connect the GitHub repo at <https://pages.cloudflare.com>.

All three are free for a static site of this size and give you HTTPS by default.
