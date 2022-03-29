# Frontend

## Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

### Available Scripts

In the project directory, you can run:

#### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

#### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

## Useful VSCode Extensions

### Prettier

Prettier is a code formatter that works with most frontend languages. It is used to keep the look of code consistent across multiple developers. To install prettier and get it working in your local environment see the following steps (assuming your using VSCode):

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

### ES7+ React/Redux/React-Native Snippets

This [extension](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets) provides some helpful snippets for react apps.

# Server

## XAMPP

The following steps outline how to set up the PHP server on windows using XAMPP (tested on windows 11, should be identical for windows 10).

1. Download [XAMPP](https://www.apachefriends.org/index.html)

   In order to run the PHP server locally you will need apache and php. Downloading XAMPP provides you with both although there other option out there if you prefer.

2. Start Apache Server

   Once you have XAMPP downloaded you are going to want to open it up and start the APACHE server.

   ![Start Apache XAMPP](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/server/assets/xampp-start-apache.png?raw=true)

3. Clone Repo into htdocs folder

   the htdocs folder will can be found in `~/xampp/htdocs`. You can get to this by clicking on the explorer button within XAMPP.

   ![XAMPP explorer button](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/server/assets/xampp-explorer.png?raw=true)

4. Once you clone the repository you should be able to to navigate to `localhost/{project-folder-name}` (replace project-folder-name) with whatever you call the folder the proejct lives in) and you will see a screen like this:

   ![Localhost server directory](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/server/assets/apache-server.png?raw=true)

Congrats! You have now set up the PHP server in your dev environment. Read on as there are a few more things to do in order to get everything working.

## Composer

Composer is a dependency management tool for PHP. [Instructions](https://getcomposer.org/doc/00-intro.md#introduction) to download Composer.

The actual dependencies are not committed to the repo so to download them you will need to run the following command `composer install` in the server directory.

Some dependencies may depend on certain PHP extensions such as the gd PHP extension. In XAMPP you can enable these extensions by navigating to your php.ini file.

![XAMPP PHP ini](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/server/assets/xampp-php-ini.png?raw=true)

Once in the `php.ini` file you are going to want to find the line containing the
gd extension `;extension=gd` and remove the colon. You can then save the file
and restart your apache server to enable the changes.

## SQLite

The server uses SQLite to store the PAR data to make searching easier. Setting
up SQLite is simple with PHP, all you need to do is enable the `sqlite3`
extension. To do this simply navigate to the `php.ini` file (see above) and find
the line that reads `;extension=sqlite3`. Remove the colon, save the file, and
thenrestart your apache server to enable the changes.

When working with SQLite a helpful VSCode extension is the
[SQLite](https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite)
extension which makes it easy to view the databse and query it.

# Branch naming

When branching off use the following format to name your branch: `FIRST_NAME_INTIAL/branch-task`. So if I (Cal) was working on adding a search endpoint, I would create a branch called `C/search-endpoint`