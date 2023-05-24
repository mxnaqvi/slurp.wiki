```js
{{
  entities: {
    users: {
      1: {
        id: 1,
        username:"llamamama",
        email:"lm@gmail.com",
        reviews:["12"],
        reviewsBusinesses:["17"],
      },
      2: {
        id: 2,
        username:"smarthart",
        email:"falllin@love.com",
        reviews:["21"],
        reviewsBusinesses:["38"],
      },
      
    },
    business: {
      17: {
        id: 11,
        name: "Tacos Lopez",
        city:"New York City",
        state:"New York",
        zip_code:"11011",
        phone_number:"123-456-7890",
        price_range:"$$",
        category:"thai",
        reviews:["21","29"],
        reviewers:["1","2"],
        review_rating:5,
        owner_id:1

      },
      38: {
        id:25,
        name: "Bk Jani",
        city:"Queens",
        state:"New York",
        zip_code:"11333",
        phone_number:"917-456-7890",
        price_range:"$",
        category:"Pakistani",
        reviews:["21","22"],
        reviewers:["1","2"],
        review_rating:4.5
      },
   
    reviews: {
        7: {
           id: 7, 
           body: "so yum! ....",
           rating:"5",
           business_id:"38",
           user_id:"1"
        },
          21: {
           id: 21, 
           body: "they were so mean ....",
           rating:"1",
           business_id:"17",
           user_id:"2"
        },
        
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 38 }
}
```