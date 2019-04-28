## Front-end: Angular.js
### Installing Node.js
````
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
````
The frontend component uses Node.js v12.0.0 and npm manager v6.9.0.

### Installing Angular
````
sudo npm install -g @angular/cli@7.3.8
````
The Angular of the frontend component is set to v7.3.8

### Initialise and start the frontend
````
cd frontend/
npm install
ng serve --host 0.0.0.0
````
The frontend component is bound to http://localhost:4200 and the default network adapter's IP address, e.g. 192.168.1.50:4200 (the address can be found using ipconfig [Windows] or ifconfig [Mac/Linux]). The instance can be accessed through the browser.

## Back-end: Java Spring
### Install JDK
````
sudo apt-get update && apt-get upgrade
sudo apt-get install default-jdk
````
Uses OpenJDK v11.0.2.

### Install Gradle
````
sudo apt-get install gradle
````
Uses Gradle v4.4.1.

### Install Docker
````
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce
````
### Initiate and start the database
````
cd backend/db
sudo make restart
````
Creates an SQL initialisation script by combining SQL query files and starts a Docker-based PostgreSQL container of v11.2, using the script. You can find instructions that are executed by the make command in the Makefile.

### Run backend
````
cd backend/
gradle bootRun
````
The backend component is bound to localhost:8080. All resources are served on http://localhost:8080/api/. The API can be tested by making a http://localhost:8080/api/ping request, which should return a JSON file with <kbd>id: #</kbd> and <kbd>content: "Pong!"</kbd>.