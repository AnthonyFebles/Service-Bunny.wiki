# Run The App Locally  

## Back-End

* ENV set-up 
   * Before starting, be sure to make a .env file using the .env.example as a guide, you can run this command : 
      * cp .env.example .env (You will need to fill in the ENV values including your own google maps API key)

* On the Root directory run these commands to set up the right Python3 environment for the backend :
   * pipenv install -r requirements.txt
   * flask db upgrade && flask db seed all

* Start the backend by using the command : 
   * "flask run" or "run flask run" if you're not currently in the python environment made earlier
<br >

## Front-End

* Install all necessary packages 
   * Run this command inside of the /react-app directory : 
      * npm install 
* Start the front-end 
    * Run this command inside of the /react-app directory : 
      * npm start
