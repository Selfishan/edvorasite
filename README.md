# EDVORA Official Website

This folder is the complete static website package for EDVORA, including the uploaded Android APK.

## Folder structure

```text
edvora-official-site/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── edvora-logo.webp
    ├── edvora-banner.webp
    ├── ishan-shukla.webp
    └── edvora.apk
```

## Publish to your existing GitHub repository

1. Download and extract `edvora-official-site.zip`.
2. Open your repository: https://github.com/Selfishan/edvorasite
3. On the **Code** tab, remove the old website files if you are replacing the previous attempt. Keep any unrelated files you need.
4. Upload the *contents* of the extracted `edvora-official-site` folder into the repository root. Do not upload the outer folder as a nested directory.
5. Confirm `index.html` is visible directly on the repository's main Code page.
6. Commit the changes to the `main` branch.
7. Open Settings → Pages. Set Source to **Deploy from a branch**, Branch to **main**, Folder to **/(root)**, then Save.
8. Open Actions and wait for the Pages deployment to finish successfully.
9. Visit https://selfishan.github.io/edvorasite/

## APK download

Both download buttons link to `assets/edvora.apk`. Keep this exact path and filename when replacing the app in future releases.

The included APK is the file supplied for this website. The download link will work after the whole `assets` folder is uploaded to the repository.

## Notes

- This is a static website; GitHub Pages can host it without a backend.
- The APK file is included; no separate upload is required after extracting this package.
- Check that the APK is a tested release build before public distribution.
- Google Fonts are loaded from the internet; the page has system-font fallbacks.
- The supplied EDVORA logo, banner, and founder portrait are included in `assets/`.
- The founder message is editable in `index.html`.
- The feature and founder descriptions are editable in `index.html`.
- Styling is in `style.css`; mobile navigation is in `script.js`.
- The page does not claim a specific app version because version metadata was not confirmed from the supplied APK.
