# This is the user guide for my project. A simple task management application.



Features: 
react-dom, react-router-dom(client side routing), 
react-bootstrap (navigation bar), 
body-parser (parse data from forms and parameters), 
axios (HTTP requests), 
mongoose (MongoDB database management), 
express (server management for updating, deleting and creating data),
cors (cross origin resource sharing),
react-calendar (simple calendar plugin).

The above plugins can be installed using "npm install" 


## Home page: 
This contains a welcome text as well as the current time, a description of the app and a small calendar that displays the current date.

## Tasks: 
This page contains a list of all the tasks stored in a MongoDB cluster. 
The data is retrieved using the Axios plugin and is displayed as cards. 
The cards contain the fields: Title, Description, Due date, Priority, Status and a Category. 
There is an edit and a delete button on each card to update / delete the data from the database. 

## New Task:
This page contains a form which allows the user to create a new task with the fields mentioned above. 
On form submit, the program will send the data to the MongoDB database using the express server and create a new document.

## Server:
The express server can create, update, delete and read data from the MongoDB server. It can be accessed by running the commands : 
cd BackEnd  
node server.js

## Components: 
* editTask.js
* mainContent.js
* newTask.js
* taskItem.js
* taskList.js
* tasks.js



 