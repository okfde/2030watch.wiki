# Local setup
You can follow the steps described in the [README](https://github.com/okfde/2030watch#2030watch) to get the code running locally. Since it's a npm project all used modules are listed in the `package.json`. The `nuxt.config.js` file contains configurations and modules (nuxt-matomo, @nuxtjs/sitemap) used to generate the website. 

# The project's architecture
* [www.2030-watch.de](https://www.2030-watch.de) is a static site built with [Nuxt.js](https://nuxtjs.org)/Vue.js.
* Nuxt is used to generate all files in advance.
* The website is served using GitHub pages with a custom URL.
* After pushing code/branches to the master branch [Travis CI](https://travis-ci.org/okfde/2030watch) builds and deploys the page automatically. Travis fetches and transforms the data (see below), generates the static files and pushes them to the gh-pages branch.

# Data sources and data transformation
* The data/content is stored in Google spreadsheets and transformed to JSON files.
* Travis fetches the current data after pushing/merging code to the master branch. If there are only changes regarding the data files you can trigger a new build manually.
* SDG and indicator data is mainly stored in the spreadsheets.
* Travis executes `node data/load-data.js` to fetch, transform and create the following files: `indiNav.json`, `sdgs.json`, `indicators.json`.
