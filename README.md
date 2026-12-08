# The Truth Podcast
Static website, no build or dependencies. Open index.html locally to preview.

## GitHub Pages
1. Create a GitHub repository (e.g. truth-podcast).
2. Upload the contents of this folder (index.html must be at repository root).
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Open the published URL shown by GitHub.
5. For truth-podcast.com, configure the custom domain in Settings > Pages and update DNS using GitHub's official instructions: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site . Verify domain ownership and enable HTTPS. Do not remove existing Wix DNS records until ready to switch; preserve mail records.

## Content setup
Edit the episodes array in app.js to add official video URLs, titles and descriptions. Add real subscription/social links in index.html and migrate the article archive. No video URLs or subscriber service were provided; episode dialogs explicitly show this limitation. The supplied mockup was used to crop episode artwork, and the original logo is included. Replace cropped art with original thumbnails if available. The hero uses live HTML text and CSS rather than a flattened screenshot. No analytics or data collection is enabled.
