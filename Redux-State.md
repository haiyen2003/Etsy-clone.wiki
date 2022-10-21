``` 
  store = {
    session: {
         User: {
        firstName, 
        lastName,
        email,
        username, 
        password
      }

    },
    products:{
     allproducts:[{products}]

     productId :{
        productData, 
        Images:[],
        Reviews [{
             id , 
             review, 
             stars, 
             productId, 
             reviewImg, 
             userId, 
             createdAt, 
             updatedAt
       }]

    }
}
,
    Reviews: {
        Id: {
            id,
            userId,
            spotId,
            review,
            stars
        }
    }

   cart:{
     cartId:{
    
     id ,
     userId,
     productId, 
     quantity

    }

   }
 search: {
    productId:{
              id,
              name, 
              description, 
              price, 
              userId, 
              category, 
              highlight, 
              createdAt, 
              updateAt
  }
		
}  
}
```