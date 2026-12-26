# favr-studio.github.io

The start of FAVR Studio's web address. The pages of the game disappear are in
[disappear-site](https://github.com/FAVR-Studio/disappear-site); this repository only holds what phones look for at the very
start of an address.

- `.well-known/apple-app-site-association` tells iPhones that links to `/disappear-site/d/#…` (friend duels) open the game.
  Apple reads it when the game is installed or updated, through its own copy, which can be a day old.
- `.well-known/assetlinks.json` will tell Android the same. It names the key Google Play signs the game with, so it comes
  once the game is in the Play Console (Test and release > App integrity > App signing).
- `.nojekyll` makes GitHub Pages publish the folder `.well-known`.
- `index.html` leads to the game's page.
