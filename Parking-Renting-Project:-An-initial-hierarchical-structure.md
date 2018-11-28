# The initial class hierarchies
   * [ParkingRentalServer](#ParkingRentalServer)
   * [ParkingSpot](#ParkingSpot)
   * [Address](#Address)
   * [User](#User)


## ParkingRentalServer

### fields
```java
parkingSpotCollection
```
- **Description:** A Collection of all parking spots registered to the server.  
    For each parking spot we include: its owner, its price per hour (there may be expensive hours and cheap hours), the periods when it available for rent, the periods when it is booked and the user who rents it, etc.
- **Problems:** 
  - Need to decide what type of collection is most appropriate.


### methods

```java
void addParkingSpot(User user, 
                    Time rentalPeriodStart, 
                    Time rentalPeriodEnd, 
                    ParkingSpot parkingSpot)
```
- **Description:** Adds to server new parking spot `parkingSpot`, with owner `user`, and a rental period that starts at `rentalPeriodStart` and ends at `rentalPeriodEnd`.
- **Possible Errors:** 
  - The system already has a registration of the same parking spot which conflicts with the new application (different owners, different prices, etc.).
  - `rentalPeriodEnd` is earlier than `rentalPeriodStart`.

```java
ParkingSpot rentParkingSpot(User user, 
                            Time rentalPeriodStart, 
                            Time rentalPeriodEnd, 
                            Integer maxPrice, 
                            Address address, 
                            Integer maxDistance)
```
- **Description:** Returns parking spot available for rent from `rentalPeriodStart` to `rentalPeriodEnd`, with a maximum price of `maxPrice`, and at a maximum distance of `maxDistance` from the place described by `address`.
- **Possible Errors:** 
  - There is no available parking spot that meets all the required constraints.
- **Problems:** 
  - Need to decide how to use the parameter `maxDistance`.   
    Maybe instead of using the `address` and `maxDistance` parameters, we'll use `Address[]` - a collection of possible streets for the desired parking spot.

```java
void updateParkingSpotPrice(ParkingSpot parkingSpot, 
                            Integer newPricePerHour)
```
- **Description:** Updating the price of `parkingSpot` to `newPricePerHour`.
- **Problems:** 
  - Need to decide what to do when someone want to raise the price of a parking  spot that has already been ordered: Cancel the order? Update the new price only on future orders? 


## ParkingSpot

### fields
```java
Address address
```
- **Description:** Address of the parking spot.
```java
Integer pricePerHour
```
- **Description:** The hourly price of the parking spot.


## Address

### fields
```java
String city
```
- **Description:** City of the parking spot.
```java
String street
```
- **Description:** Street of the parking spot.
```java
String number
```
- **Description:** Number of the parking spot (with regard to the street).
```java
String parkingSpotNumber
```
- **Description:** Unique number of the parking spot (if the address given by `city`, `street` and `number` has more than one parking space, for example: parking of buildings).

## User

### fields
```java
Integer ID
```
- **Description:** Unique ID for each user.