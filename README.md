# yoink-backup.github.io

## Overview

This repository publishes the website of [Yoink!](https://github.com/Yoink-Backup/yoink), <https://yoink-backup.github.io/>.
It holds no page. The site is the Markdown of `Yoink-Backup/yoink`: its workflow checks out `main` there, runs that
repository's `scripts/build_site.py` with its hash-locked generator, and publishes the result to GitHub Pages.

To change a page, change it in [Yoink-Backup/yoink](https://github.com/Yoink-Backup/yoink) (its `docs/releasing.md`,
"The website"). The site follows at once where that repository holds the token to ask for it, else within the
hour; run the workflow `pages` by hand to publish at once.

## Set up

Pages must deploy from GitHub Actions: Settings, Pages, Build and deployment, Source "GitHub Actions".
