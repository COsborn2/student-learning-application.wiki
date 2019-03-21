# Setup

This page is intended to provide enough detail to reproduce the production and development environments.

## Before Continuing

NOTE: The below instructions do not provide any access to accounts used in the development process. As of the time of writing, all of the used technologies can be obtained for free. For the purposes of this application it is unnecessary to use anything above the free tiers.

NOTE: The below steps assume that `nodemon` is provided as a global pacakage. If you do not have `nodemon` as a global installation you can install it globally using `npm install -g nodemon` or you can install it as a development dependency with `npm install nodemon --save-dev`

## Setup Process

At the root of the application you will find the servers package.json. In this json file you will find a scripts property with several defined scripts. For descriptions of each of this scripts and their use cases view the (Description of NPM Scripts) page.

To begin, clone this repository and cd into the cloned folder. Execute `npm run setup` to retreive the necessary dependencies for the server and client. If you have the necessary .env file at the root of the application you can now execture `npm run dev` and wait for the NodeJS and React development servers to initalize.

## Creating the necessary env file

If you do not have a .env at the root, then at this point if you attempt to execute `npm run dev` you will notice console errors. The server expects to be passed a command line value of `DATABASE_URL`. This is a connection string to a MongoDB server,and without it the server cannot run

We created a free account at <a href="https://mlab.com">mlab</a> and created a new MongoDB database. We added a new user with a new username and password using the "Users" tab, and inserted the username and pasword into the example MongoDB URI at the top of the page.
For example: The MongoDB URI would be `mongodb://<dbuser>:<dbpassword>@<mlab url>:<port>/><db-name>` with the correct paramaters inserted into the fields with `<>`
Once you have obtained this URI create a new .env file at the root and insert the following line (using the example MongoDB URI from above).
`DATABASE_URL=mongodb://<dbuser>:<dbpassword>@<mlab url>:<port>/><db-name>`
At startup, if `NODE_ENV` is not set to production then the .env file will be read from and the values will be used like command line arguments. 

## Development Process

We used the Standard JavaScript style, and would suggest enforcing it for future developers. `npm run dev` uses nodemon and react-scripts to relaunch on file changes. This means that once the `npm run dev` script is executed a developer does not need to rerun the command to see how those changes affect the app.

We would also strongly suggest <a href="https://www.getpostman.com">Postman</a> as a means of testing API endpoints. If desired unit tests can also be written allowing for fast and easy validation that API endpoints are working as designed, and within defined tolerances.

Unfortunately unit tests were stripped as functionality increased. I would suggest that unit tests be implemented in future development versions to allow a Continuous Integration tool, like TravisCI to ensure that code quality is being held to the desired standards. 