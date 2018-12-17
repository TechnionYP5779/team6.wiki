# 1. Download the MySQL connector jar
Simply click [this link](https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-8.0.13.zip), the download should start automatically.

# 2. Add the jar to the project
Extract the file "mysql-connector-java-8.0.13.jar" from the zip you just downloaded, the rest of the files in there aren't needed.  
Right click the project (fluent.ly) in eclipse and choose properties.
Under "Java Build Path" click "add external jar" and select the extracted jar file.  
Yes this the same process as adding the json jar.  
You can now communicate with any MySQL database through java code.

# 3. Download MySQL (OPTIONAL)
This is needed to run a MySQL database locally, **don't do this part unless you really want to run it locally**.  
Download the community server [here](https://dev.mysql.com/downloads/) and install it.  

# 4. Verify it is working
Simply run DBMain.java from the database package in the project, it should be there once the pull request goes through. what it does is read from a table in a remote SQL database and print it, so doing step 3 isn't necessary for it to work.  
If you did it correctly you should see the output from the ParkingSpot table from a remote server (I also apologise for my lack of knowledge in the streets of Haifa and Tel Aviv and in general).  
If you want to experiment on the remote server just follow the examples in the DBMain class.