# EDVORA Official Website

A responsive, single-page website for the EDVORA Android app. Built with plain HTML, CSS and JavaScript so it can be hosted free with GitHub Pages.

## Files

- `index.html` — page content and sections
- `style.css` — responsive visual design
- `script.js` — mobile navigation and current year
- `assets/edvora-mark.svg` — simple site/app mark
- `assets/edvora.apk` — **put your real Android APK here**

## Before publishing

1. Copy your final APK into the `assets` folder.
2. Rename it exactly to `edvora.apk` (lowercase), or change both download links in `index.html` to match your actual APK filename.
3. In `index.html`, update the version text near the download section (currently says `Update this after each release`).
4. Review the founder description and feature descriptions to ensure they accurately describe your current app version.
5. Test the download link locally by opening `index.html` in a browser.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new **public** repository, for example `edvora-website`.
2. Upload the contents of this folder to the repository root. The `index.html` file must be at the root, not inside another nested folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/edvora-website/`
7. Open the URL on a phone and test the APK download.

## Updating the APK later

Replace `assets/edvora.apk` with the newer APK using the same filename, commit the change, and GitHub Pages will serve the updated file. Consider changing the version label on the page each time.

## Important APK notes

- GitHub Pages can host static files, but it does not build or sign Android apps.
- Make sure the APK is your own release build and has been tested on a device before publishing.
- Keep the APK filename and the links in `index.html` in sync.
- Android may show a warning when installing an APK downloaded outside the Play Store. Tell users to install only if they trust the source.
- For a more polished release, publish a checksum and a changelog alongside the APK.

## Customising

Search in `index.html` for `Ishan Shukla`, feature names, mission text and version label to edit the copy. Colours and layout are in `style.css`.
