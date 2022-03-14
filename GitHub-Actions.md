As it stands now, GitHub Actions have been added to this repo for testing and building the frontend and backend of the app.

"Node Test" and "PHP Test" will run when there is a PR or push to `main` and will run tests for the two environments.

"Node Build" will run when there is a PR or push to `release`; it runs tests for the frontend and it produces a build artifact of the frontend `npm run build`.

"PHP Build" triggers upon successful completion of "Node Build"; it runs tests for the backend and it produces a build artifact that contains the backend and the frontend build artifact in a single folder, "LJEP".

These GitHub Actions don't require much maintenance.
They would have to be edited if we want to:
* Change the Node.js version
* Change the naming scheme of the build artifacts
* Change the toolchain in use
* Change the testing framework in use
