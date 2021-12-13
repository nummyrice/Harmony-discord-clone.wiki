# Harmony
[Harmony](https://harmony-io.herokuapp.com/) is a Discord clone developed by a small group of App Academy students. 

## Getting started

1. Clone this repository (only this branch)

   ```bash
   https://github.com/nummyrice/Harmony-discord-clone.git
   ```

2. Install dependencies

      ```bash
      pipenv install --dev -r dev-requirements.txt && pipenv install -r requirements.txt
      ```

3. Create a **.env** file based on the example with proper settings for your
   development environment
4. Setup your PostgreSQL user, password and database and make sure it matches your **.env** file

5. Get into your pipenv, migrate your database, seed your database, and run your flask app

   ```bash
   pipenv shell
   ```

   ```bash
   flask db upgrade
   ```

   ```bash
   flask seed all
   ```

   ```bash
   flask run
   ```

6. Now let's get your front end up and running; you will need a separate terminal to run the frontend react-redux web app
   ```bash
   cd ./react-app
   ```
   ```bash
   npm install
   ```
7. Once dependancies are installed, run the app
   ```bash
   npm start
   ```
8. navigate to localhost in your web browser to start using Harmony-io

## Using the App

* From the landing page you can create an account or simply use our "Demo User" feature to login instantly

* Once logged in you can create a new Server using the plus button to the left

* With your own server created, you can now add channels using the second column from the left

* To invite other logged in users to your server, use the options...

* Select a channel to begin messaging.

## Tech Stack 


* Javascript

* React JS

* Redux

* Python

* SQL Alchemy

* Alembic

* Faker API

* SocketIO

* BOTO3/Core AWS upload

