## **In this document, we will be looking at how to deploy your NodeJS app to Heroku. **

In this document, we will have a basic "Hello World" app running on a public domain that can be accessed by anyone.

I assume that you have Node installed on your machine. If not, you can download from the Nodejs.org website. The steps are simple and can be found online easily.

You will also need a GitHub account to host our code online. If you don’t have an account, you can create one for free on Github.com.

We will be using the Git version control system to push our changes to Github

## **STEP 1: Create the App**

Create a folder on your local machine and give it a name (of your choice), say MyCoolApp.

Enter command npm init, a package.json file will be generated like below

Package.Json 

{

  "name": "MyCoolApp",

  "version": "1.0.0",

  "description": "node app ",

  "main": "app.js",

  "scripts": {

  "start": "node app.js"

},

  "repository": {

  "type": "git",

  "url": ""

},

  "author": "",

  "license": "ISC",

  "bugs": {

  "url": ""

},

  "homepage": ""

}
