As it stands now, GitHub Actions have been added to this repo for testing and building the frontend and backend of the app.

## What do they do?

GitHub Actions run scripts to test and build the application on GitHub servers. They are in place as a final check before things are committed to `main`, and as a way of automating the building of the application into a `.zip` file when changes are pushed to `release`.

## When do they run?

[Node Test](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-test.yml) and [PHP Test](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/php-test.yml) will run when there is a PR or push to `main` and will run tests for the two environments.

[Node Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-build.yml) will run when there is a PR or push to `release`; it runs tests for the frontend and it produces a build artifact of the frontend with `npm run build`.

[PHP Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/php-build.yml) triggers upon successful completion of [Node Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-build.yml); it runs tests for the backend and it produces a build artifact that contains the backend and the frontend in a single folder titled "LJEP".

## Where are they?

The workflow scripts are in [`.github/workflows`](https://github.com/UPEI-Android/library-journal-entitlements-project/tree/main/.github/workflows). You can view all GitHub Action workflow jobs (currently running and completed) on [the repo Actions page](https://github.com/UPEI-Android/library-journal-entitlements-project/actions).

## Maintenance

These GitHub Actions don't require much maintenance.

They would have to be edited if we want to:
* Change the Node.js version
* Change the naming scheme of the build artifacts
* Change the toolchain in use
* Change the testing framework in use
