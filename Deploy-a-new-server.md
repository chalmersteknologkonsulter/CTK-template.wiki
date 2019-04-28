### Installing Node.js
````
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
````

### Installing Angular
````
sudo npm install -g @angular/cli@7.3.8
````

### Initialize and start Frontend
````
cd frontend
npm install
ng serve --host 0.0.0.0
````
The frontend component is bound to localhost:4200 and the default network adapter's IP address, e.g. 192.168.1.50:4200 (the address can be found using ipconfig [Windows] or ifconfig [Mac/Linux]). The instance can be accessed through the browser.
