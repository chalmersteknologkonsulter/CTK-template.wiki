## Front-end: 
### Installing 
````
First stack
````

### Installing Angular
````
Second stack
````

### Initialise and start the frontend
````
e.g
cd frontend/
npm install
ng serve --host 0.0.0.0
````
The frontend component is bound to http://localhost:4200 and the default network adapter's IP address, e.g. xxx.xxx.xxx.xx:4200 (the address can be found using ipconfig [Windows] or ifconfig [Mac/Linux]). The instance can be accessed through the browser.

## Back-end:
### Install 
````
First stack
````


### Install Gradle
````
Second stack
````

### Initiate and start the database
````
e.g
cd backend/db
sudo make restart
````
Creates an SQL initialisation script by combining SQL query files and starts a Docker-based PostgreSQL container of v11.2, using the script. You can find instructions that are executed by the make command in the Makefile.

### Run backend
````
e.g
cd backend/
gradle bootRun
````