# About
This wiki houses documentation for the website of The Vera Project. The website is implemented as a Wordpress theme (based on [Understrap](https://github.com/understrap/understrap)) and a collection of plugins.

# Installing
1. Install a server stack to support Wordpress, such as [MAMP](https://www.mamp.info/en/downloads/)
2. Open the [MAMP server index page](https://localhost/) and check the "document root" directory
3. Install [Wordpress](https://wordpress.org/download/). Just unzip `wordpress.zip` into the directory noted above. This should produce a `wordpress/` directory within the document root. Rename this directory to `vera/`. Verify that wordpress is installed correctly by visiting [http://localhost/vera/](http://localhost/vera/)
4. Set up a database and credentials for wordpress with [phpMyAdmin](http://localhost/MAMP/index.php?page=phpmyadmin). Open the "User accounts" tab and create a new user, `wordpress`, and be sure to check "Create database with same name and grant all privileges"
5. Go back to [http://localhost/vera/](http://localhost/vera/) to complete the setup.
3. Install [Node.js](https://nodejs.org/)
3. Clone [this repo](https://github.com/gmvi/vera-wordpress) into `vera/wp-content/themes`
4. Link the `theme/` directory into `wp-content/themes/` and the `plugins/` directory into `wp-content/plugins/`
   (Command line examples coming soon)
5. Open a command line shell. Move into the `theme/` directory and install Javascript dependencies with `npm install` and `npm install -g gulp`. Run `gulp watch` to start the SASS compiler.

# Syncing with the staging server
