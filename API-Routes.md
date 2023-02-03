## Addresses
### Create an Address
* Method: POST
* Route: /api/address

### Get All Addresses
* Method: GET
* Route: /api/address/

### Get an Address by id
* Method: GET
* Route: /api/address/:addressId

### Update an Address by id
* Method: PUT
* Route: /api/address/:addressId

### Delete an Address
* Method: DELETE
* Route: /api/address/:addressId


## Address Images
### Upload an Image
* Method: POST
* Route: /api/address/:addressId/image

### Delete an Image
* Method: DELETE
* Route: /api/address/:addressId/image/:imageId


## Inspections
### Create an Inspection
* Method: POST
* Route: /api/inspection/ 

### Get all Inspections
* Method: GET
* Route: /api/inspection/

### Get an Inspection by id
* Method: GET
* Route: /api/inspection/:inspectionId

### Update an Inspection by id
* Method: PUT
* Route: /api/inspection/:inspectionId

### Delete an Inspection
* Method: DELETE
* Route: /api/inspection/:inspectionId

### Update an Inspection Answer
* Method: PUT
* Route: /api/inspection/:inspectionId/answer 

### Upload a Photo for an Inspection Answer 
* Method: POST
* Route: /api/inspection/:inspectionId/answer/:inspectionAnswerId


## Inspection Types
### Get all Inspection Types
* Method: GET
* Route: /api/inspection-types/

### Get an Inspection Type by Id
* Method: GET
* Route: /api/inspection-types/:inspectionTypeId


## Users
### Create a User
* Method: POST
* Route: /api/auth/signup

### Login
* Method: POST
* Route: /api/auth/login 
 
### Logout
* Method: GET
* Route: /api/auth/logout

### Get All Users
* Method: GET
* Route: /api/users/

### Delete a User
* Method: DELETE
* Route: /api/users/:userId

### Authenticate a User
* Method: GET
* Route: /api/auth/




