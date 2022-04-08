# Overview

Once you have the site up and running you are going to want to configure it for your specific school/organization.

In order to support customization there is a `config.json` file located in the root of the project. It looks something like this:

```json

{
  "school": "Univ. of Prince Edward Island",
  "crknURL": "https://www.crkn-rcdr.ca/en/perpetual-access-rights-reports-storage",
  "adminSetup": false,
  "adminPassword": "",
  "style": {
    "pageTitle": "UPEI PAR",
    "favicon": "https://files.upei.ca/misc/icons/upeifavicon.ico",
    "logo": "https://pbs.twimg.com/profile_images/878250120587997184/siODyNVB_400x400.jpg",
    "color": "#5c8827"
  },
  "includeNoRightsInSearchResults": false
}

```

When you are setting up the server you can directly modify this file to configure the site how you like. Alternatively, in order to make configuring the site more accessible an admin console that you can access with an admin account through the website was created. Read on to learn how you can set up an admin account and to learn about all the configuration options.

# Setting up an Admin Account

## Initial Setup

1. Navigate to the deployed website.
2. Click on the `admin` button in the top right of the page.
3. Create a password
    - Passwords must be 6 or more digits
4. Confirm password

## Login
1. Enter your password

## Resetting password
If you forget your password you will need to get access to the server and modify the `config.json` file so that `"adminSetup": false`. Once this value is set to false you should then be able to navigate back to the admin section of the site and be greeted with the setup form.

## Security
When you navigate to `https://yourWebsiteAddress/admin`, an API call is made that checks whether an admin account has been set up. It does this by checking the `adminSetup` value in the `config.json` file. If an admin account has been set up then the website presents the login screen. Otherwise, it presents the setup screen.

Now when you set up an admin account the passwords (password and the confirmed password) are sent to the backend. These passwords are then checked to ensure they match and are 6 or more digits long. The password is then hashed using PHP's built-in [password_hash](https://www.php.net/manual/en/function.password-hash.php) and then stored in the `config.json` file. Since the password is being passed from the frontend to the backend we recommend you set the site up using HTTPS rather than just HTTP. Read more about HTTPS vs HTTP [here](https://www.cloudflare.com/en-ca/learning/ssl/why-is-http-not-secure/#:~:text=HTTPS%20is%20HTTP%20with%20encryption,uses%20HTTPS%20has%20https%3A%2F%2F.).

When you go to log in to the website the password is sent to the backend and then PHP's built in [password_verify](https://www.php.net/manual/en/function.password-verify.php) function is used to check whether the entered password matches the stored hashed password.

If the passwords do match then a token is created and stored in the `admin.db` database (note admin tokens automatically expire in 8 hours, or when you logout). The token is passed back to the frontend and is stored in the browser's session storage. The session storage is only valid for a specific tab, so if you open another tab you will have to log in to the admin page again.

All other admin endpoints (apart from `/create` and `/login`) require a valid admin token to be passed via the request parameters. If no token or an incorrect/expired token is passed to these endpoints then a response with a 401 (unauthorized) status code will be sent.

## Admin Console

Once in the admin console you will easily be able to change the configuration options and manage the files stored in the database.

## Configuration Options

The following configuration options are provided:

- School
- CRKN URL (this is the URL that the system fetches the CRKN files from)
- Whether or not N* rights should be included in search results (defaults to false)
- Style
   - Sites primary color
   - Site page title
   - Site logo
   - Site favicon (small logo located in the browser tab)

## Managing files

The following file options are provided:

### Refresh CRKN Data

This process fetches the CRKN spreadsheets from the configured URL, downloads them to the server, and then ingests their data into the database. When inserting data into the database only new records are entered. If the record already exists then it is ignored. 

Note this process can take a long time.

### Upload Spreadsheet

This process allows you to select a spreadsheet on your local machine and upload it to the server. Ensure the spreadsheet you select is a `.xlsx` file and is [properly formatted](Spreadsheet-Formatting).

### Delete Files

Allows you to select files on the server and delete them. Their data is also removed from the database.

### Wipe database

Deletes all files from the server and wipes all data from the database.

### Upload Errors

Allows you to download the latest `upload-errors.tsv` file. This file contains 3 columns: `filename`, `row`, and `error` and tracks the rows that were not valid in the last file upload/CRKN file refresh. Possible reasons a row is invalid include:
  - invalid year
  - missing title and/or year and/or rights
  - invalid rights value

Note this file gets overwritten every time a file is uploaded or the CRKN files are refreshed.

## Locking database

All database "write" operations lock the database. So for instance when the CRKN files are refreshing you or another admin can't wipe the database or perform another admin operation that requires changing the database. If you do attempt to perform another operation you will receive an error message notifying you that the database is locked.

When the database is locked read operations are still permitted. So when you are uploading/deleting files users can still utilize the search functionality of the site.

In order to keep track of when the database is locked a separate database stored in `lock.db` was created. Everytime a "write" operation is requested it first checks if there are any current locks in this table. If there aren't it creates a lock and places it in `lock.db`. When the process finishes it then deletes the lock.

In the case of a potentially unhandled error occurring during a "write" operation, locks automatically expire in 2 hours.