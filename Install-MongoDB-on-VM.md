### Setup on VM using Console
Please follow the following steps to setup:
* Login into VM Console using Putty SSH

  HostName: myvmlab.senecacollege.ca 

  Port: (Check Backboard)

  Username: (You know 😊)

  Password: (Check Backboard)

* After getting connected to run the following command as sudo:

`sudo apt update `

This will get latest version of the server package list 

![Image1](https://user-images.githubusercontent.com/28571973/66283384-5c6c1580-e891-11e9-97d8-a365fe9cea1a.jpg)
 
* Once updated is complete, we will install MongoDB package using following command:

`sudo apt install -y mongodb`

**Note:** -y tag is for automatic yes to prompts

![Image1](https://user-images.githubusercontent.com/28571973/66283413-7d346b00-e891-11e9-8370-065d5f42aef3.jpg)

* Now let’s verify if the MongoDB service is working and we can access it:

`sudo systemctl status mongodb`

![Image1](https://user-images.githubusercontent.com/28571973/66283458-96d5b280-e891-11e9-966a-2c71962dd890.jpg)
 
* Seems like the server is running now but what let’s run diagnostic command on it by connecting to the database
 
`mongo –eval 'db.runCommand({ connectionStatus: 1 })'`
 
![Image1](https://user-images.githubusercontent.com/28571973/66283486-b1a82700-e891-11e9-92f5-7f5714c41e8c.jpg)

The value “ok” : 1 shows that server is running precisely
MongoDB is now fully installed as a systemd Service which can be managed by using the system commands.

Following are the few commands which we can use to test/start/stop the MongoDB service:
* To check status of MongoDB service
 `sudo systemctl status mongodb`
* To stop MongoDB database service
 `sudo systemctl stop mongodb`
* To start the MongoDB service
 `sudo systemctl start mongodb`
* To Disable MongoDB service
`sudo systemctl disable mongodb`
* To Enable MongoDB service
`sudo systemctl enable mongodb`



### Firewall Configuration Ubuntu - (Follow at your own risk) (Can be skipped)
* Now let’s configure the firewall on the VM. So, we can communicate with our database
sudo ufw allow *
Note: * Represents the Forwarded Port provided by Seneca. (Check Backboard) 

![Image1](https://user-images.githubusercontent.com/28571973/66283535-d69c9a00-e891-11e9-8a6d-1bf72633b7c4.jpg)

* Let’s restart the MongoDB for the changes to take effect.
(Not Required – Currently Disabled)
**Note:** If you enable it please run sudo ufw allow ssh which will allow you to reconnect to the SSH using the port 22 (NOT RECOMMENDED)
in case you enabled the ufw run the following command to disabled it:
sudo ufw disable
### Configure Port
* Open the MongoDB config file to configure the Port to * and also comment bind_ip which restricts MongoDB connections to local

`sudo nano /etc/mongodb.conf `

Note: * Represents the Forwarded Port provided by Seneca. (Check Backboard)
 
![Image1](https://user-images.githubusercontent.com/28571973/66283573-f6cc5900-e891-11e9-8303-9e6ee48989bd.jpg)

**Note:** In Bind_IP state the server IP and localhostIP
You can find the server IP using ip addr command

### Test MogoDB Connection:
Follow the following steps to create a DB tester:
Open Visual Studio Code and create a index.js file with following code:

```javascript
•	// Retrieve
•	var MongoClient = require('mongodb').MongoClient;
•	
•	// Connect to the db
•	MongoClient.connect('mongodb://*', function(err, db) {
•	  if(!err) {
•	    console.log("We are connected");
•	  }else{
•	      console.log("Connection failed !!",err)
•	  }
•	});

```

**Note:** * Represents your link for the MongoDB 

Run following commands in Visual Studio cmd:

npm init
npm install mongodb 

Run the app by typing node index.js

If the connection is successful/unsuccessful you will see message in console 
