# Grandpa's Pyramid — Google Play Website

This package contains a static bilingual website with Home, Privacy Policy, Terms, and Support pages.

## Required edit before publishing
Search all files for `SUPPORT_EMAIL_REPLACE_ME` and replace it with the public support email used in Google Play Console.

## Privacy verification
The text assumes the current app does not require sign-in, primarily stores settings and progress locally, does not intentionally request sensitive personal data, and does not use analytics, crash-reporting, or advertising SDKs. Verify these points against the final AAB and dependencies before publishing.

## GitHub Pages deployment
1. Create a public repository such as `grandpas-pyramid-site`.
2. Upload all files to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch.
5. Select `main` and `/ (root)`.
6. Use the deployed HTTPS `privacy.html` URL in Google Play Console.

Package name: `com.wadecheng.games.grandpapyramid`
