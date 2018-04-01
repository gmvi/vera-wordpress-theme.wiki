# About
This wiki houses documentation for the website of The Vera Project. The website is implemented as a Wordpress theme (based on [Understrap](https://github.com/understrap/understrap)) and a collection of plugins.

# Contributing
## Install locally
1. Install a server stack to support Wordpress
   For example: MAMP, WAMPserver
2. Install [Wordpress](https://wordpress.org/download/)
3. Install [Node.js](https://nodejs.org/)
3. Clone [this repo](https://github.com/gmvi/vera-wordpress)
4. Link the `theme/` directory into `wp-content/themes/` and the `plugins/` directory into `wp-content/plugins/`
   (Command line examples coming soon)
5. In the `theme/` directory, install Javascript dependencies with `npm install` and `npm install -g gulp`

## Getting Started
1. Run the watcher script to automatically compile your SASS files into CSS: Inside the `theme/` directory, run `gulp watch`

(This document is a work in progress; more content to come)
