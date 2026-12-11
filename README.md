# DTIZZ.github.io

Support files for DTIZZ Android apps:

- `.well-known/assetlinks.json` – verifies that `https://dtizz.github.io` links may open The Audiobook (`com.dtizz.theaudiobook`).
- `theaudiobook/pcloud-auth.html` – pCloud sign-in return page. When Android opens the app directly this page is never shown; otherwise it hands the sign-in result to the app. The result stays in the page (after `#`) and is never sent to this server.
