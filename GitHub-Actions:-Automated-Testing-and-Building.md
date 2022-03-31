As it stands now, GitHub Actions have been added to this repo for testing and building the app.

## What do they do?

GitHub Actions run 'workflow' scripts to test and build the application on GitHub servers. They are in place as a final check before things are committed to `main` and `release`, and as a way of automating the building of the application into a `.zip` file when changes are pushed to `release`.

## When do they run?

[Test](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/test.yml) will run when there is a PR or push to `main` or `release` and will run tests for both the frontend and backend.

[Build](https://github.com/UPEI-Android/library-journal-entitlements-project/blob/main/.github/workflows/build.yml) will run when there is a PR or push to `release`. It does not run tests itself, only builds the frontend and backend into a single `.zip`.

## Where are they?

The workflow scripts are in [`.github/workflows`](https://github.com/UPEI-Android/library-journal-entitlements-project/tree/main/.github/workflows). You can view all GitHub Actions workflow jobs (currently running and completed) on [the repo Actions page](https://github.com/UPEI-Android/library-journal-entitlements-project/actions).

## Downloading the latest build of the application

### NOTE: Regular users should not follow these steps, only project contributors
#### Regular users can find the latest released build on [the Releases page](https://github.com/UPEI-Android/library-journal-entitlements-project/releases)

**Visit [the Build workflow tab on the repo Actions page](https://github.com/UPEI-Android/library-journal-entitlements-project/actions/workflows/build.yml),**

**Click on the latest workflow run,**

![ga-1](https://user-images.githubusercontent.com/29820235/161167218-21fd3c35-da0b-4283-8c6e-2717205d0557.png)


**And click on the build artifact to download**

![ga-2](https://user-images.githubusercontent.com/29820235/161167230-ffdd024f-7f94-4840-b96e-c3cc84ab42d2.png)


## Maintenance

These GitHub Actions don't require much maintenance.

They would have to be edited if we want to:
* Change the Node.js version
* Change the naming scheme of the build artifacts
* Update the version of the GitHub Action dependencies in use
* Change the toolchain in use
* Change the testing framework in use

The GitHub Action dependencies currently in use are:
* [actions/checkout@v2](https://github.com/actions/checkout) (Test, Build)
* [actions/setup-node@v2](https://github.com/actions/setup-node); node version 16.x (Test, Build)
* [actions/cache@v2](https://github.com/actions/cache) (Test, Build)
* [actions/upload-artifact@v3](https://github.com/actions/upload-artifact) (Build)
* [actions/download-artifact@v3](https://github.com/actions/download-artifact) (Build)

*The only Action that is "unofficial" (made by an independent dev and not GitHub)