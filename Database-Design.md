![Database Design](https://github.com/mukithalalim/E-commerce-based-Product-Recommendation-System/blob/main/Database%20Design.png)

`Table ‘Users’ is the description of user information, including user ID, user name, password, registration time, etc. `

`Table ‘UserSimilar’ is the description of the user similarity information, including the user similarity ID, user ID, similar neighbour user ID, and the value of the similarity.` 

`Table ‘Score’ is the description of users’ rating information on the product, which is the direct information source of the collaborative filtering algorithm. It includes the score ID, the user's ID who gives the score, and the value of the score, the content of comments.` 

`Table 'Product' is the product information description, including the product ID, product name, URL, etc.` 

`Table ‘ProductType’ is the description of type information of the products, including the ID of products’ type, product name, and type ID.` 

`Table ‘ProductSimilar’ is the description of the product similarity information, including the product similarity ID, product ID, the ID of highly similar neighbour, the value of similarity.` 

`Both the table UserSimilar and table ProductSimilar are the basis of the recommendation algorithm and system.`