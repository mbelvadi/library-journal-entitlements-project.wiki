# Overview

[PHPUnit](https://phpunit.de/) was used to set up testing on the backend.

The backend test files can be found in `/server/tests` and the testing config file is located at `/server/phpunit.xml` 

# Coverage

The backend tests cover almost all of the API endpoints with the exception of `/fetch-crkn-files` (due to how long this endpoint takes). This includes extensive testing of the core search endpoint with different filters and queries in order to test for result correctness and proper input handling.

# Running tests

Before you run the tests it's important to understand that the tests will **wipe the database** and **modify the config file**. If your okay with that then you can proceed with the following steps:

Prerequisite: Composer must be installed. [More info on composer can be found here.](wiki/Developer-Setup#composer)

1. Ensure `adminSetup` is set to false in the `config.json` file.
    - The tests create a new admin so if this value is set to `true` then these tests will fail
2. Navigate to the `server` directory.
3. Run `composer test`

# Adding new tests

