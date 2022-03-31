As it stands now, GitHub Actions have been added to this repo for testing and building the frontend and backend of the app.

## What do they do?

GitHub Actions run scripts to test and build the application on GitHub servers. They are in place as a final check before things are committed to `main`, and as a way of automating the building of the application into a `.zip` file when changes are pushed to `release`.

## When do they run?

[Node Test](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-test.yml) and [PHP Test](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/php-test.yml) will run when there is a PR or push to `main` and will run tests for the two environments.

[Node Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-build.yml) will run when there is a PR or push to `release`; it runs tests for the frontend and it produces a build artifact of the frontend with `npm run build`.

[PHP Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/php-build.yml) triggers upon successful completion of [Node Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/node.js-build.yml); it runs tests for the backend and it produces a build artifact that contains the backend and the frontend in a single folder titled "LJEP".

## Where are they?

The workflow scripts are in [`.github/workflows`](https://github.com/UPEI-Android/library-journal-entitlements-project/tree/main/.github/workflows). You can view all GitHub Actions workflow jobs (currently running and completed) on [the repo Actions page](https://github.com/UPEI-Android/library-journal-entitlements-project/actions).

## Downloading the latest build of the application

### NOTE: Regular users should not follow these steps, only project contributors
#### Regular users can find the latest released build on [the Releases page](https://github.com/UPEI-Android/library-journal-entitlements-project/releases)

**Visit [the repo Actions page](https://github.com/UPEI-Android/library-journal-entitlements-project/actions),**

**Click on PHP Build,** 

![image](https://user-images.githubusercontent.com/29820235/158861030-86cbe24b-c26b-4385-819e-a221725e1ee3.png)

**Click on the latest workflow run for PHP Build,**

![image](https://user-images.githubusercontent.com/29820235/158861228-2b1c2225-1a4d-4589-983a-4dcb85048e9d.png)

**And click on the build artifact to download**

![image](https://user-images.githubusercontent.com/29820235/158861606-0cb63686-3e97-44bf-ac61-45b1e1049162.png)


## Maintenance

These GitHub Actions don't require much maintenance.

They would have to be edited if we want to:
* Change the Node.js version
* Change the naming scheme of the build artifacts
* Update the version of the GitHub Action dependencies in use
* Change the toolchain in use
* Change the testing framework in use

The GitHub Action dependencies currently in use are:
* [actions/checkout@v2](https://github.com/actions/checkout) (Node Test, Node Build, PHP Test, PHP Build)
* [actions/setup-node@v2](https://github.com/actions/setup-node); node version 16.x (Node Test, Node Build)
* [actions/upload-artifact@v3](https://github.com/actions/upload-artifact) (Node Build, PHP Build)
* [actions/cache@v2](https://github.com/actions/cache) (PHP Test, PHP Build)
* [dawidd6/action-download-artifact@v2.17.0](https://github.com/dawidd6/action-download-artifact) (PHP Build)*

*The only Action that is "unofficial" (made by an independent dev and not GitHub)