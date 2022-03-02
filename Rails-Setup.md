## In this document, we will be looking at how to deploy your NodeJS app to Heroku.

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

"start": "node app.js" this line tells user the start of application

After the deployment, Heroku will run this command to start your application.

Add a file, app.js, and paste the below code. This will be the starting point of our app.

app.js-->

const http = require('http');

const port = process.env.PORT || 3000

const server = http.createServer((req, res) => {

  res.statusCode = 200;

  res.setHeader('Content-Type', 'text/html');

  res.end('Hello World');

});

server.listen(port,() => {

  console.log(`Server running at port `+port);

});


This code is basically opening a port on the local server and serving some HTML.

const port = process.env.PORT || 3000 this is the port where our application will be running


Save the file and run the below command in the command prompt window

node app.js

With this, Node will start the server and show the below message:

server running at port 3000

Now, if we open http://localhost:3000/ in the browser, we will see this:

Hello world

## **STEP 2: Push to GitHub**

Now want to upload our code to GitHub. This way, we will be able to edit our code from anywhere and also deploy the committed changes to the cloud instantly.

Let’s create a Repository on GitHub by clicking New Repository.

Give it a name, some description, and click Create repository:

GitHub will create a repository and give you some commands that you can run locally so that you can clone your local folder with your GitHub repository.



![image](https://user-images.githubusercontent.com/17265553/156368627-4d77c0e4-e463-4d68-adb4-f54b47ae08ad.png)

 
## **In the command prompt, run below commands in this sequence.**

1.Initialize the Git repository at the root level:

git init

2.Add all the files to your local Git (staging). Notice the last dot:

git add . 

3. Commit your changes to your local Git:

git commit -m “first commit”

4. Link to your GitHub repository. (Please change the URL to point to your repository.)

git remote add origin https://github.com/rramname/MyCoolNodeApp.git

5.And push your change:

git push — set-upstream origin master


Now you will see success message prompt.

Now if you open GitHub and refresh the repository, you should be able to see the code.

## **STEP 3: Deploy to Heroku**

If you don’t have an account with Heroku, you can open a free one.

Once you have your account ready, login with your credentials.

Click New on the top right corner and select “Create new app”.

Give your app a name (This will be included in the public URL for your application) and click Create app.

This step will take you to the dashboard of your app. Open Deploy tab and scroll to the “Deployment method” section.

Select GitHub as the method.

It will show a “Connect to GitHub” option where we can provide our GitHub repository. If you are doing it for the first time, Heroku will ask permission to access your GitHub account.

you can search for your GitHub repository and click connect.


If it’s able to find and connect to the GitHub repository, the Deployment section will show up where you can select if you want Automatic Deployment

Click Enable Automatic Deploys.You can also select the GitHub branch if you need to, but for this demo we will deploy from the master branch.

Now we need to tell Heroku that our app is a NodeJs app. For that, we will need the NodeJs build back.


Open the Settings tab and locate Buildpacks and click “Add buildpack”.


Select nodejs from the options and click Save changes.


Now, go back to the Deploy tab, and click Deploy Branch at the bottom.


Heroku will take the code and host it. Open the Activity tab and there you can see the progress:


Open the settings tab and scroll down to the Domains and certificates section. Here, you can see the URL of your app that was just deployed. Copy and paste that URL in the browser and see your code running.

