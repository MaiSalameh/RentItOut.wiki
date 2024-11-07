
## Signing up and Login

the user enters the system and can login or register as owner or customer. and an entry will be added to database if he chooses to register.however, if he login the system will check the database for valid entry then returns a jwt token for mantain state for him.

## Item Management And Listing
if the user was owner he is able to add his own items, delete them and update them. every item have a name and part of some category in the system.also, item has a price model (week , day , month) the customer can rent it daily,monthly,weekly.

but if the user was customer he can list all items in the system with specfications he wants. he can filter items due to prices, also by default the items will be listed due to owners who have more loyality (gold, bronze) in our system, can search on specfic item by its name and users can get all items near their adresses.

## Renting
while customer is listing the items he can choose any item avaliable and request a rent to it, then an email will be sending to owner of this item to answer this request by approving or rejecting. 

if the owner approves then a rent entry will be stored in the database with status active and start-date , end-date.

### Flexible Durations
if the duration of this rent has done, the customer can still have access to this item by requesting an extension to this duration. as same before the owner can approve or reject.

### Secuirity Deposit and Penalities
this system is safe, when rent occurs a deposit with some amount of money will be added to this rent entry, also. a rental fee will be added to handle cases which customer doesn't return the item with the period accepted before.

### Loyality
every rent done in this system the loyality of this owner will be increased by some factor and this will help the platform and help the owner too.

### Revenue 
every item rented in this system, the platform will take a commission from this process.


## Delivery And Map
this system supports an external api google map allowing users to choose their position using this map.

this system supports two ways of delivery:in-delivery and pickup

if the way was pickup,then the customer and owner must approve on some place on the map to connect.however, if the way was in-delivery the map will be open to customer with places near him and he chooses the place in 1000 meter.


## Inspection and Dispute
after the rent complete if the owner sees that his item was destroyed somehow by the customer, he can open an inspection request and our system will handle this.

this system supports special type of user named expert. a group of experts responsible for some cateogry. and expert is responsible for insepct items in his category if the dispute occurs.

so this system is reliable, if the dispute occurs it will choose an expert from the same item category to handle this inspeciton.

the expert will compare the states of item (before and after) and chooses if the customer will pay the secuirity deposit which is associated to the rent between them and an email will be sending to them too.


## Review
after the item returned and no inspections is still open in this item. the customer can review the item he rented by a rate out of 5.

### Rating
every owner in this system has rate and this rate computed from reviews made to him by taking average of all review rates, the items in system has rating too.
