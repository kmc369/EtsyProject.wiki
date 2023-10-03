# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null,                 |
| email       | string    | not null, unique          |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
 
## `products`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | string    | not null              |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| image       | String    | not null              |
| image1      | String    | nullable              |
* `userId` references `users` table



* `userId` references `users` table
* `prodcutId` references `product` table

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          | 
| product_Id    | integer   | foreign key                    |
| stars         | integer   | nullable = false

* `userId` references `users` table
* `postId` references `posts` table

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
1. GET /api/products/:id

### Returns the information for one product
1. PUT /api/products/:id

### Edits the information for one product
1. DELETE /api/products/:id

### Deletes a product
1. POST /api/products/:id/comments/

### Creates a new review for a specific post

1. PUT /api/review/:id

### Edits a review
1. DELETE /api/review/:id

Deletes a review