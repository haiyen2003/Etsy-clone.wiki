# Backend API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication(401Backend API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Authentication(401): All endpoints that require a current user to be logged in.
``` 
   {
  "message": "Authentication required",
  "statusCode": 401
   }
 ``` 

## Authorization(403): Require authentication and the current user does not have the correct role(s) or permission(s).
```
{
  "message": "Forbidden",
  "statusCode": 403
}
```


# Users


## Log In a User  POST /api/users/login
```
Successful Response
Status Code: 200
Body: {
“Email”: “[REEEEEE@user.io]",
“Password”: “password”
}
```
```
Error Response: Username/Email does not match with password
Status Code: 401
Body: {
“Message”: “username/email does not match with password”,
statusCode: 401
}
```
```
Error Response: Validation Errors
Status Code: 400
{
“Message”: “Validation error”,
“statusCode”: 400,
“Errors”: {
“Credential”: “Email or username is required”,
“Password”: “Password is required”
}
```

## Sign Up a User POST /api/users/signup
```
Successful Response
Status Code: 200
Body: {
firstName: “Bob”,
email:  "bob@user.io",
password: “password”
}
```
```
Error Response: Email already exists
Status Code: 403
Body: {
Message:  “Email already exists”,
statusCode: 403
}
```
```
Error Response: Username already exists
Status Code: 403
Body: {
“Message”: “Username already exists”,
statusCode: 403
}
```
```
Error Response: Validation Errors
Status Code: 400
Body: {
“Message”: “validation error”, 
“statusCode”: 400,
“Errors”: {
“Email”: “Email is required”,
“Username”: “Username is required and must be minimum 3 characters long”,
“firstName”: “First name is required”,
“lastName”: “Last name is required”,
“Password”: “Password is required”
}
```

## Log Out a User DELETE /api/users/logout
```
Status Code: 200
Body: {
“Message”: Successfully logged out”,
“statusCode”: 200
}
```

# Product Listings

## Read all Product Listings GET /api/products
```	
	Return all the products.

Require Authentication: false
Successful Response
Status Code: 200
Body
{
  "Products":[
    {
      "id": 1,
      "ownerId": 1,
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror 
      and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }
  ]
}
```

## Read all Products owned by the Current User GET /api/products/current
```	
	Returns all the products owned (created) by the current user.
	
Require Authentication: true
	
	Status Code: 200
 
Body
{
  "Products":[
    {
      "id": 1,
      "ownerId": 1,
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror and 
      mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }
  ]
}
```
	

## Read a Product Listing Detail GET /api/products/:id
```
	Return the details of a product specified by its id.

	Require Authentication: false

Successful Response
Status Code: 200
Body
 
  
    {
      "id": 1,
      "ownerId": 1,
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror
      and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg",
      "reviews": [ALL REVIEWS FOR THIS PRODUCT]
      "avgstars": 4.5,
      "userId": 1,
      "firstName": "John",
      "lastName": "Smith"
  }
    }

Error Response: Couldn't find a Product with the specified id
Status Code: 404
Body:
{
  "message": "Product couldn't be found",
  "statusCode": 404
}
```
 
 
## Create a Product Listing POST /api/products
```	
	Creates and returns a new product listing.

	Require Authentication: true

Request:
Body:
	{
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror
       and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }

Successful Response
	Status Code: 200
Body
{
      "id": 1,
      "ownerId": 1,
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror
       and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }

Error Response: Body validation error
Status Code: 400
Body
	{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Name is required",
    "about": "About is required",
    "description": "Description is required",
    "price": "Price is required",
    "category": "Category is not valid",
    "highlight": "Highlight is not valid",
    "previewImage": "PreviewImage is required"
  }
}
```


## Update a Product Listing PUT /api/products/:id
```
	Require Authentication: true
	Require Authorization: Product must belong to the current user

	Request:
Body:
	{
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror
       and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }

Successful Response
	Status Code: 200
Body
{
      "id": 1,
      "ownerId": 1,
      "name": "Black Large Wall Clock, Real Mirror Clock ,Black colored",
      "about": "Black Large Wall Clock, Real Mirror Clock ,Black colored numerals on a Silver colored mirror",
      "description": "Our products are produced from real mirror.You should not choose models made with plexi mirror
       and mirror effect.Pay attention to this detail before ordering.",
      "price": 120,
      "category": "Home Decor",
      "highlight": “Handmade”,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "https://i.etsystatic.com/25075715/r/il/bac101/3141997968/il_794xN.3141997968_2chr.jpg"
    }

Error Response: Body validation error
Status Code: 400
Body
	{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "name": "Name is required",
    "about": "About is required",
    "description": "Description is required",
    "price": "Price is required",
    "category": "Category is not valid",
    "highlight": "Highlight is not valid",
    "previewImage": "PreviewImage is required"
  }
}
 
	
## Delete a Product Listing DELETE /api/products/:id
```
Require Authentication: true
	Require Authorization: Product must belong to the current user

	Successful Response
Status Code: 200
Body:
{
  "message": "Successfully deleted",
  "statusCode": 200
}
```

# Cart

## Get current user products in cart
```
 Get all products by current user /api/cartItems/current
Require Authentication:True
Request
Method: Get 
URL :/api/cartItems/current
Body: none 
Successful Response 
Status Code:201
Headers:
  Content-Type:application/json
Body:
json
{ data.product
  }



Error Message
couldn’t find a cart with the specified id 
Status Code: 404
Headers:
Content-type:application/json
Body:
  json
{ “message”: “Cart couldn’t be found”,
  “statusCode”: 404
  }
```

## Add a product with productId to cart
``` 
POST a product with productId to cart /api/products/:id/cart
Require Authentication : true 
Request 
  *Method: POST 
  * URL : /api/products/:id/cart
  *Headers:
     * Content-Type: application/json
  * Body:
  json
{ data.product
  }
   	         
Successful Response
Status Code:201
Headers:
  Content-Type:application/json
Body:
 json
{ data.product
  }

     
Error response: couldn’t find a product with the specified id 
Status Code: 404
Headers:
Content-type:application/json
Body:
  json
{ “message”: “Product couldn’t be found”,
  “statusCode”: 404
  }
```

## Update a Product in Shopping Cart PUT /api/cartItems/:id
```
Update and return an existing cart
Require Authentication: True
Require proper authorization: Cart must belong to the current user
Request
Method: PUT 
URL : /api/cartItems/:id
Headers:
Content-Type:application/json
Body:
json{products data }

Successful Response
Status code : 200
Headers:
Content-Type:application/json
Body
json{products data }

Error Response: Body validation error
Status code:400
Headers: 
Content-Type: application/json
Body:
json{“message: “Validation Error”
           “statusCode”:400,
           “Error” :{validation message}
  }
```




## Delete  each item in cart
```
Delete single item in cart /api/cartItems/:id
Require Authentication:  True
Require proper authorization: Cart must belong to the current user
Request
Method: Delete
URL: /api/cartItems/:id
Body: none	
Successful Response 
Status Code:200
Headers:
  Content-Type:application/json
Body:
 json
{ “message” : “Successfully deleted”,
  “statusCode”: 200
  }
          
Error response: "Unauthorized
Status Code: 403
Headers:
Content-Type: application/json
Body:
  json
{ “message”: “Unauthorized”,
  “statusCode”: 403
  }

## Delete  entire cart /api/cartItems/current
```
Delete all items in cart /api/cartItems/current
Require Authentication:  True
Require proper authorization: Cart must belong to the current user
Request
Method: Delete
URL: /api/cartItems/:id
Body: none	
Successful Response 
Status Code:200
Headers:
  Content-Type:application/json
Body:
 json
{ “message” : “Successfully deleted”,
  “statusCode”: 200
  }
```


 


# Reviews

## Read all Reviews of a Product by Product Id GET /api/products/:id/reviews
```
Request: Authentication NOT required
Error response: if product :id not found
	Statuscode: 404
	Message: ‘Product not found’

Successful response:
Status code: 200
Body: [ res.json(reviews) ] + product Id (name, id, about)
```
## Read all Reviews of the Current User GET /api/users/current/reviews
```
Request: Authentication required
Error response: Authentication required
Status code: 403
Message: ‘Authentication required’
Successful response: 
Status code: 200
Body: res.json(review(id)) + current user (name, id)
```	
## Create a Review for a Product based on the Product’s Id Post /api/products/:id/reviews
```
Request: Authentication required and validation required.
Error response: Authentication error
Status code: 403
Message: ‘Authentication required’
Error response:Validation error
Status code: 400
Message: ‘Validation error’
Error response: product :id not found
Status code: 404
Message: ‘Product not found’
Successful response: 
Status code: 200
Body: res.json(review(id)) + product info (name, id, about)
```
## Update a Review for a Product based on the Product’s Id Put /api/products/:id/reviews
```
Request: Authentication required currentUser is the review Owner + Validation required.
Error response: Authentication error
Status code: 403
Message: ‘Authentication required’
Error response:Validation error
Status code: 400
Message: ‘Validation error’
Error response: product :id not found
Status code: 404
Message: ‘Product not found’
Successful response: 
Status code: 200
Body: res.json(review(id)) + product info (name, id, about)
```
## Delete a Review Delete /api/reviews/:id
```
Request: Authentication required AND currentUser is the review Owner.
Error response: Authentication error
Status code: 403
Message: ‘Authentication required’
Error response: product :id not found
Status code: 404
Message: ‘Product not found’
Successful response: 
Status code: 200
Body: “successfully deleted review”
```
# Search

## Read all Products by Filtering Typed Keyword /api/search
```
Request: Authentication NOT required
Error response: product :name not found
Status code: 404
Message: ‘Product not found’
Successful response: 
Status code: 200
Body: (res.json(products))
  "message": "Authentication required",
  "statusCode": 401
}
```