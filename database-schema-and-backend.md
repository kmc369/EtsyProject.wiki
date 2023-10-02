## [Users]
1. GET /api/users/

### Returns the information for all users
1. GET /api/users/:id

### Returns the information for one user
[Sessions](https://github.com/chrisoney/mercenary-review/wiki/Database-Schema-and-Backend-Routes#sessions)
1. GET /api/auth/

### Returns the information for the logged in user
1. POST /api/auth/signup

### Signs a new user up
1. POST /api/auth/login

### Logs in a user
1. DELETE /api/auth/

### Logs out a user
1. GET /api/systems/


### Returns the information for all products
1. POST /api/products/

### Creates a new product
1. GET /api/characters/:id

### Returns the information for one product
1. PUT /api/character/:id

### Edits the information for one product
1. DELETE /api/products/:id

### Deletes a product
1. POST /api/products/:id/comments/

### Creates a new review for a specific post

1. PUT /api/review/:id

### Edits a review
1. DELETE /api/review/:id

Deletes a review