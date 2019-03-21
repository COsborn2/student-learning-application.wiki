# NPM Scripts

Subheadings indicate the name of the npm script.

## client

Starts the ReactJS frontend

## dev

Starts the backend and the frontend at the same time. This process uses `nodemon` and the ReactJS scripts. This means that once the script is executed it will watch the files for changes and rerun automatically to reflect those changes.

## dev:server

Starts the backend using `nodemon`. Nodemon will automatically rerun when file changes are detected.

## start

Starts the backend normally. Does not watch for file changes.

## test

Executes the `test-all-standard` and `test-server` scripts. 

## test-client

Executes the `test-client-standard` and runs the ReactJS Jest test suite. NOTE: At the time of writing the Jest test suite is disabled due to CI being unable to execute our test suite.

## test-server

Executes the `test-server-standard` and runs mocha tests. The mocha test script glob pattern is `./server.tests/*.tests/*.test.js`. This pattern will match all subdirectories under `server.tests` that end with `.tests`. Test names must follow the pattern `<testName>.test.js`.

## heroku-postbuild

This script is executed automatically through the Heroku Continuous Deployment pipeline. It allows Heroku to retrieve the necessary packages for the production environment and creates a minimized version of the ReactJS frontend.

## setup

Runs `npm install` on the root directory and the client directory. This retrieves all the packages specified in the root (server) package.json and the client/ package.json (frontend).

## test-server-standard

Runs `standard` on all of the files related to the server. For more on standard visit <a href="https://standardjs.com">here</a>

## fix-server-standard

Runs `standard --fix` on all of the files related to the server. This is able to repair spacing problems that are in violation of the standard. For more on standard visit <a href="https://standardjs.com">here</a>.

## test-client-standard

Runs `standard` on all of the files related to the frontend. For more on standard visit <a href="https://standardjs.com">here</a>.

## fix-client-standard

Runs `standard --fix` on all of the files related to the frontend. This is able to repair spacing problems that are in violation of the standard. For more on standard visit <a href="https://standardjs.com">here</a>.

## test-all-standard

Executes the `test-server-standard` and the `test-client-standard` scripts.

## fix-all-standard

Executes the `fix-server-standard` and `fix-client-standard` scripts.

## doc

Generates server api documentation from the routes/ directory based off the XML documentation on the routes. Visit the Home page or our Readme for a link to the deployed documentation.