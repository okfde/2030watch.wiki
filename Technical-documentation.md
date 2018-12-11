# Local setup
You can follow the steps described in the [README](https://github.com/okfde/2030watch#2030watch) to get the code running locally. Since it's an npm project all used modules are listed in the `package.json`. The `nuxt.config.js` file contains configurations and modules (nuxt-matomo, @nuxtjs/sitemap) used to generate the website. 

# The project's architecture
* [www.2030-watch.de](https://www.2030-watch.de) is a static site built with [Nuxt.js](https://nuxtjs.org)/Vue.js.
* Nuxt is used to generate all files in advance.
* The website is served using GitHub pages with a custom URL.
* After pushing code/branches to the master branch [Travis CI](https://travis-ci.org/okfde/2030watch) builds and deploys the page automatically. Travis fetches and transforms the data (see below), generates the static files and pushes them to the gh-pages branch.

# Data sources and data transformation
* The data/content is stored in Google spreadsheets and transformed to JSON files.
* Travis fetches the current data after pushing/merging code to the master branch. If there are only changes regarding the data files you can trigger a new build manually.
* SDG and indicator data is mainly stored in the spreadsheets.
* Travis executes `node data/load-data.js` to fetch, transform and create the following files: `indiNav.json` (used to navigate over all indicators), `sdgs.json`, `indicators.json`. 

## Google spreadsheets as 'database'
The following sources are relevant:
* [Indicator catalogue](https://docs.google.com/spreadsheets/d/1vLld_aWeFLgKVVkcvkdWevu2N2qGS2GmV3xD-vK9DQY/edit#gid=0) (accessible with the corresponding rights) with sheet "2030watch_data_catalogue": Contains an overview with SDGs and the corresponsing indicators. All listed indicators reference the corresponding data sheets, see column 'url'.
* Indicators data sheets: Time series, comparison between countries, references, sources etc. are noted.
* [SDG content](https://docs.google.com/spreadsheets/d/1flPnzDVS-hiVINPcLeW0151_5nEDAi-taADjA2508PM/edit?ts=5b1fdda5#gid=0) (you need access rights) – basically slug, SDG color, label, description – is stored and configurable in this spreadsheet. 
