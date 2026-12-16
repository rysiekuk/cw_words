CW words trainer - PWA
1. Upload ALL files in this folder to the root of a GitHub repository.
2. Settings > Pages > Deploy from a branch > main / root.
3. Open https://USER.github.io/REPO/ in Chrome on Android and choose menu > Install app.

Word lists (optional but recommended): put words_pl.txt and words_en.txt in the same repository root.
The app loads them by itself on first use. Make them in the app: load the Tatoeba .bz2 once with the file button,
then press 'Save words_xx.txt'. These files are small (well under 1 MB).
(Uploading the .bz2 itself also works, but GitHub's web upload only accepts files up to 25 MB.)

When you change index.html later, also bump CACHE='cw-words-v2' in sw.js to v3, v4, ...
