This page is intended to provide a description of all of the directories and files that make up the structure of the application

Headings are directories and subheadings are files.

This information pertains only to the backend implementation and is intended only to provide a quick summary of individual files. For more information about the file in question view the source code or documentation HTML files.

* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#AlphaEd">/AlphaEd</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#staticAssignments.js">staticAssignments.js</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#client">/client</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#db">/db</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#mongoose.js">mongoose.js</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#docs">/docs</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#middleware">/middleware</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#authenticate.js">authenticate.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#message.js">message.js</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#models">/Models</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#assignment.js">assignment.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#classroom.js">classroom.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#instructor.js">instructor.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#student.js">student.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#token.js">token.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#word.js">word.js</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#routes">/routes</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#tesseract">/tesseract</a>
        * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#tesseractRoute.js">tesseractRoute.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#assignmentsRoute.js">assignmentsRoute.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#classroomsRoute.js">classroomsRoute.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#studentsRoute.js">studentsRoute.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#instructorsRoute.js">instructorsRoute.js</a>
    * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#server.tests">/server.tests</a>
        * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#models.tests">/models.tests</a>
            * <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#instructor.model.test.js">instructor.model.test.js</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#.travis.yml">.travis.yml</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#package.json">package.json</a>
* <a href="https://github.com/COsborn2/student-learning-application/wiki/AppStructure#server.js">server.js</a>


# AlphaEd

AlphaEd is the name of the program that this application is intended to replace.

## staticAssignments.js

This contains a object array that details all of the "assignments" that the student is expected to complete as part of the AlphaEd program. This file is read when new classrooms are created to ensure that all of the "assignments" are properly inputted into the database.

# client

This is where all of the frontend files are located. This folder contains its own package.json that details the required dependencies for the frontend as well as some additional scripts related to frontend operation.

# db

This folder contains the necessary files to initiate and configure connection to the our mongoDB database.

## mongoose.js

This file uses the `DATABASE_URL` command line argument to initiate a connection to our MongoDB database. It also specifies small configuration changes to our connection.

# docs

This folder contains the generated HTML code from `apidoc`. This is not intended to be read by developers. Instead visit the wiki homepage or our readme to find a link to the hosted versions of these files.

# middleware

This folder contains the middleware used by Express, and other helper files we use in the backend.

## authenticate.js

This is the express middleware used to handle the authentication of our JWT (Json Web Tokens). The name middleware comes from the fact that it is called before the specified route to perform operations on the data before the main route is called. For example if `authenticateStudent` is specified on the route `getAssigments`. Then the middleware will be called, and if `authenticateStudents` successfully completes then the `next()` method will be called when is the `getAssignments` route. If the authentication does not complete successfully then the `getAssignments` route will never be called.

## message.js

This is very simple helper class that changes the color of the console output and prefixes a simple message. I.E: `Warning: <message>`. This makes it easier to view the log at a glance and get an idea of whether the log messages are considered fatal, warning, or simply informational. This could be expanded on to change logging methods in a development or production environment, but the current implementation does not.

# Models

This folder contains our Mongoose Models and Schemas. 

## assignment.js

This is a model. It is used to store information about the "assignments" the student is expected to perform. They are generated inside the classroomsRoute seedDatabase method, and are specified inside of `AlphaEd/staticAssignments.js`.

## classroom.js

This is a model. It is used to store information about whats students are currently enrolled, what "assignments" make up this course, and what instructor teaches it.

## instructor.js

This is a model. It is used to store information about a instructor. Name, emails, passwords, and what courses they are currently enrolled as an instructor.

## student.js

This is a model. It is used to store information about a student and the relation they have to a classroom. In the current implementation a student is tightly coupled with a classroom. Meaning that a student can only have one classroom. If a student wants to enroll in another classroom, they will create an additional account with the new respective classcode.

## token.js

This is a schema. It is used to store information about our JWT (Json Web Token). Each student and instructor has a single subschema of type token. This subschema is read from `middleware/authenticate` and checked against a passed in raw token to determine validity.

## word.js

This is a model. It is used to store the text of a word as well as the URL to a picture of that item that students will attempt to spell.

# routes

This folder contains the methods that are called when an API route is requested. They are split up into four main "designations". Assignments, Classrooms, Students, Instructors. There is a subdirectory named "tesseract" that contains an additional API endpoint for OCR (Optical Character Recognition). Brief descriptions are provided here, for detailed explanations of API routes visit our readme for a link to the full API Documentation.

# tesseract

Tesseract is what we use for OCR (Optical Character Recognition). This folder contains the API endpoint for handling Tesseract operations.

## tesseractRoute.js

This route handles decoding a BASE64 encoded image and reading the handwritten characters from the student.

## assignmentsRoute.js

These routes handle operations for creating/getting assignments.

## classroomsRoute.js

These routes handle operations for creating/getting classrooms. There are also helper methods in here that provide database sanity checks to ensure the database is in a valid state before attempting classroom creation.

## studentsRoute.js

These routes allow for the full CRUD (Create/Read/Update/Delete) operations on Students.

## instructorsRoute.js

These routes allow for creating/getting instructors.

# server.tests

This folder contains all of the unit tests for the backend implementation.

# models.tests

This folder contains all of the unit tests for our models.

## instructor.model.test.js

This file provides validation testing for the Instructor model. These tests ensure that the model is in the correct valid or invalid state with different values for the properties, or missing values entirely.

## .travis.yml

This file is used to specify our Continuous Integration and Continuous Deployment environments. We have our Heroku and Slack connection strings encrypted. With this file TravisCI will check all of our branches and pull requests for standard code convention and run our unit tests. When branches are pulled into master deployment kicks off and our application is deployed to our production environment.

## package.json

This specifies the dependencies and npm scripts used for our backend.

## server.js

This is the "main" for the backend implementation. It is where our API endpoints are registered. All other files in the projects are imported directly in here, or are required further down the chain.