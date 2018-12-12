# Interfaces
### Buyer
Contains all method declarations relevant to buying a renting spot.  
Currently includes methods for:
* Renting a slot from a seller
* Stop renting a slot 
* Getting available slots.
### Seller
Contains all method declarations relevant to selling a renting spot.  
Currently includes methods for:
* Adding a parking spot and adding slots to it.
* Removing parking slots and spots.
* Getting all owned slots and spots.
### Server
Contains all method declarations needed for server communication. It's methods are decided according to the needs of the classes communicating with the server, and it's implementation is decided by server architecture.

# Classes
### User
Implements both Seller and Buyer interfaces as we decided that a user should be able to both rent to other users and rent from them, hence it's both a buyer and a seller.
### ParkingSpot
Class representing the physical location of a parking spot. This class should contain all attributes relevant to the spot itself, for example it's location, size and owner. An instance of this class is related to multiple rent slots.
### RentSlot
This class should manage everything related to the renting itself. It includes attributes such as price, time of the week it is being rented and who it's being rented to. It should always belong to a single ParkingSpot instance.  
The slot itself is a range of hours during a day of the week, representing a weekly renting of the spot during those hours in that day, this period of time is managed by the class Time.
### Time
This class represents a period during the week for a rent slot. It includes the day of the week and a range of time during that day in hours and minutes. For example: Tuesday 8:30-16:00.
### Address
This class represents a parking spot's location. Currently it's implementation is just strings for city, street and number. This implementation is currently temporary.