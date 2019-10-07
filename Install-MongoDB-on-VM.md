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


 
* Once updated is complete, we will install MongoDB package using following command:

`sudo apt install -y mongodb`

**Note:** -y tag is for automatic yes to prompts

* Now let’s verify if the MongoDB service is working and we can access it:

`sudo systemctl status mongodb`
 
* Seems like the server is running now but what let’s run diagnostic command on it by connecting to the database
 
`mongo –eval 'db.runCommand({ connectionStatus: 1 })'`
 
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
* Let’s restart the MongoDB for the changes to take effect.
(Not Required – Currently Disabled)
**Note:** If you enable it please run sudo ufw allow ssh which will allow you to reconnect to the SSH using the port 22 (NOT RECOMMENDED)
in case you enabled the ufw run the following command to disabled it:
sudo ufw disable
Configure Port.
* Open the MongoDB config file to configure the Port to * and also comment bind_ip which restricts MongoDB connections to local
sudo nano /etc/mongodb.conf 
Note: * Represents the Forwarded Port provided by Seneca. (Check Backboard)
 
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
