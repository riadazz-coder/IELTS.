# IELTS Master

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository. For a public Pages site on a free GitHub account, choose **Public**.
2. Upload the contents of this folder to the repository's top level. The repository root should contain `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.svg`, and `icon-512.svg`.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to finish publishing. The site URL appears on that Pages settings screen. Open it over HTTPS on your phone.
5. Install it from the browser:
   - **Android / Chrome:** open the site, tap ⋮, then **Install app** or **Add to Home screen**.
   - **iPhone / Safari:** open the site, tap **Share**, then **Add to Home Screen**.

Keep the five app files together at the repository root. GitHub Pages publishes updates after each commit. App data is saved locally in the browser on each device; it does not sync between your phone and computer. Use **Settings → Download backup** to keep a copy of your progress.

This is a static single-user app. It needs no build step, server, secret key, or GitHub Action. Do not publish a backup JSON file to a public repository because it can contain your personal study records.
