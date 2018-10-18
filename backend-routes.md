
## HTML

- `GET /StaticPagesController#root`

## API Endpoints

### **`users`**

- `Get /api/users/:Id` -returns user information 
- `POST /api/users` -sign up

### **`session`**

- `POST /api/session` -log in
- `DELETE /api/session` -log out

### **`Reviews`**


- `PATCH /api/reviews/:id` - edit a review
- `DELETE /api/reviews/:id` - removes a review
- Creating a review is nested under business

### **`Business`**

- `GET /api/business` -returns relevant business (filtered search)
- `GET /api/business/:id` - returns specific business
- `POST /api/business/:id/reviews` - creates a review
- `GET /api/business/:id/reviews` - return relevant reviews that matches current business