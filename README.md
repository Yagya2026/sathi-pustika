# साथी पुस्तिका: flipbook

A page-turning e-book of the handbook. Everything it needs is in this folder (no outside services except the Google font).

## Put it on GitHub Pages (free)
1. Sign in to github.com and create a new **public** repository named `sathi-pustika`.
2. Click **Add file → Upload files**. Drag in *everything inside this folder* (index.html, page-flip.browser.js, share.jpg, sathi-pustika.pdf and the `pages` folder). Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After 1-2 minutes the book is live at: https://yagya2026.github.io/sathi-pustika/

If you use a different account or repository name, open index.html and change the two addresses in the `og:url` and `og:image` lines, so the Facebook preview shows the right picture.

## Facebook
- Paste the link in your post. The preview shows share.jpg (the cover).
- If the preview is old or blank, paste the link into https://developers.facebook.com/tools/debug/ and click **Scrape Again**.

Page-turn effect: StPageFlip (MIT licence, see LICENSE-page-flip.txt).
