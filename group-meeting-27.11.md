# We agreed about 
**classes:**

Parking Spot - owner , time of parking , price .

General user -  id , name , email , bank account 

**interfaces:**

Renter - get all parking spot available in a specific city , occupy a parking spot . 

Owner - methods like add parking spot, update parking spot , get my parking spots . 




* We decided that we will have a server that will held all the details like parking spots table, owners table , etc.
In addition, each owner will have a list of his parking spots and each renter will has same table for parking spots he his
renting at this moment.

* In order to make the search in the server more efficient we decided that the details in the sever will be separated by City attribute. Each city will have its own table with parking spots (occupied or not) in that city.

* We are creating general class for user in order to use it in our event organizing project

* We decided that we will not limit the user to be owner or renter . each user can be both of them . 

 Meeting Duration: 75 minutes.