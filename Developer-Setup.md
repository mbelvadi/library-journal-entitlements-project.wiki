# Overview

Before hoping into the developer setup make sure you have a solid understanding of the technical aspects of the project by checking out [this page](Application-Technical-Overview).

We recommend [VSCode](https://code.visualstudio.com/download) as your editor for this project.

It's important to note that these instructions will explain how to set up the client and server on two separate ports. This makes it easier to develop the website and make changes. When the website is in production both the server and the client will run on the same port.

The core requirements of the project include:
- npm
- Apache
- PHP
- Composer

How you go about installing these depends on your operating system. Below we will highlight how to do this for both Windows and Ubuntu/Debian

# Dev Setup Instructions

## Backend Windows

The following steps outline how to set up the PHP server on windows using XAMPP (tested on windows 10 and 11).

1. Download [XAMPP](https://www.apachefriends.org/index.html)

   - In order to run the PHP server locally, you will need apache and PHP. Downloading XAMPP provides you with both although there other options out there if you prefer.

2. Configure php.ini file

    - Some dependencies may depend on certain PHP extensions such as the gd PHP extension.
    - In XAMPP you can enable these extensions by navigating to your `php.ini` file ().
     ![image](https://user-images.githubusercontent.com/29820235/161195917-27c76ebf-1e81-4d48-97a8-404c80904933.png)
    - You will want to enable `;extension=gd` and `;extension=sqlite3` by removing the colons.
    - You will also want to:
       - Set `max_execution_time` to 0 (fetching CRKN files or uploading large files can cause a long execution time)
       - Set `max_input_time` to -1
       - Set `post_max_size` and `upload_max_filesize` to 0 (allows for large spreadsheets to be uploaded)
       - `memory_limit` is another option you may need to play around with depending on the file sizes you develop with.

3. Start Apache Server

   - Once you have XAMPP downloaded you are going to want to open it up and start the APACHE server.
    ![image](https://user-images.githubusercontent.com/29820235/161195887-f4a777f8-c731-4172-bc69-d029818629d7.png)
      
4. Clone Repo into htdocs folder

   - the htdocs folder will can be found in `~/xampp/htdocs`. You can get to this by clicking on the explorer button within XAMPP.
    ![image](https://user-images.githubusercontent.com/29820235/161195872-93797e0e-d8a1-4749-bc5a-590f02ba45d2.png)

5. Once you clone the repository you should be able to navigate to `http://localhost/library-journal-entitlements-project/` and you will see a screen like this:

    ![image](https://user-images.githubusercontent.com/29820235/161195844-fa76115f-b32a-4dd1-afd1-495336236c49.png)
    - Congrats! You now have the backend up and running.

6. [Install Composer](#Composer) and run `composer install` in the project [`server`](../blob/main/server) directory

**NOTE:** If the URL to the backend is not `http://localhost/library-journal-entitlements-project/` then you will have to make a change to the `app.jsx` file and point the dev endpoint to whatever URL you have.


## Alternative Backend Install (Ubuntu/Debian)

1. Install all packages required

`sudo apt update && sudo apt install apache2 php7.4 php7.4-sqlite3 php7.4-zip php7.4-curl php7.4-xml php7.4-mbstring`

2. Enable apache2 service (will start on boot)

`sudo systemctl enable apache2.service`

3. Enable apache2 modules

`sudo a2enmod headers rewrite`

4. Edit default configuration. Replace `nano` with your preferred editor

`sudo nano /etc/apache2/apache2.conf`

Find this portion of the file

```
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```

Change `AllowOverride None` to `AllowOverride All`

5. Remove default webpage

`sudo rm /var/www/html/*`

6. Create symlink to your repository in `/var/www/html`. Replace `path-to-your-repository/` with the path to your repository

`sudo ln -s path-to-your-repository/library-journal-entitlements-project/ /var/www/html/library-journal-entitlements-project`

7. Configure php.ini file:

Edit `/etc/php/7.4/apache2/php.ini`:
* set max_execution_time to 0
* set post_max_size and upload_max_filesize to 0
* and enable the sqlite3 and gd2 extensions by removing the colons at `;extension=sqlite3` and `;extension=gd`
* `memory_limit` is another option you may need to play around with depending on the file sizes you develop with.

8. Ensure file permissions are 766. Replace `path-to-your-repository/` with the path to your repository

`sudo chmod -R 766 /var/www/html/ && sudo chmod -R 766 path-to-your-repository/library-journal-entitlements-project/`

9. Restart apache2

`sudo systemctl restart apache2.service`

10. [Install Composer](#Composer) and run `composer install` in the project [`server`](../blob/main/server) directory

## Frontend system

The frontend setup will be the same for all environments. The steps are as follows:

1. Install Node.js
    You can choose to install it using a [prebuilt installer](https://nodejs.org/en/download/), or [using a package manager (https://nodejs.org/en/download/package-manager), or [nvm (Linux and macOS)](https://github.com/nvm-sh/nvm#installing-and-updating)

2. Run `npm install` in your project [`client`](../blob/main/client) directory

3. Run `npm start` in your project [`client`](../blob/main/client) directory. A browser window pointing and the frontend of the project should open at `http://localhost:3000`. Changes you make to the client directory will automatically show up in the browser without a need to reload.


# Frontend Available Scripts

In the project [`client`](../blob/main/client) directory, you can run:

#### `npm install`

This will create a `node_modules` directory in your `client` directory and install all of the dependencies for building and testing the frontend application.

#### `npm start`

Runs the app in the development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes. You may also see any lint errors in the console.

#### `npm test`

This will start Jest in interactive mode. It will run all tests in [`client/src/tests`](../blob/main/client/src/tests).

#### `npm run build`

Builds the app for production to the `build` folder. It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.

# Useful VSCode Extensions

## Prettier

Prettier is a code formatter that works with most frontend languages. It is used to keep the look of code consistent across multiple developers. To install prettier and get it working in your local environment see the following steps (assuming you are using VSCode):

1. Install [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) from the VSCode extensions marketplace.

2. Add the following to your VSCode settings file:

   ```json
   "editor.defaultFormatter": "esbenp.prettier-vscode",
   "prettier.requireConfig": true,
   ```

3. Optionally add the following to your VSCode settings file if you prefer to only format on save:
   ```json
     "editor.formatOnSave": true,
   ```

Prettier should now be formatting your code! Note in the root of the project your will find a `.prettierrc` file. This is the config file prettier will use to style the code in this project.

## ES7+ React/Redux/React-Native Snippets

This [extension](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) provides some helpful snippets for react apps.

## SQLITE 

This VSCode [extension](https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite) allows you to easily open and interact with the SQLite databases within VSCode.

# Composer

Composer is a dependency management tool for PHP. [Instructions to download Composer](https://getcomposer.org/doc/00-intro.md#introduction).

The actual dependencies are not committed to the repo so to download them you will need to run `composer install` in the project [`server`](../blob/main/server) directory.
