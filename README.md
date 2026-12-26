# rutilium.github.io

This repository serves the Rutilium project page at <https://rutilium.github.io/>.

It holds no page of its own. The sources are in the [`site/`](https://github.com/rutilium/oxyde/tree/main/site)
folder of the main repository; the workflow in `.github/workflows/publish.yml` checks that repository
out, runs `site/build.sh` and deploys the result to GitHub Pages.

To change the page, open a pull request on [rutilium/oxyde](https://github.com/rutilium/oxyde).

The page is published again every night. To publish it right away: **Actions**, **Publish the
project page**, **Run workflow**.
