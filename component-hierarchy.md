## Components
```
- Root
   -app
     -NavBar
     -(component to render by routes)
     -Footer
```
Routes and components:

``` 
- /
  -header
-/login
  -SessionForm
-/signup
  -SessionForm
-/search?
  -RestaurantIndex
    -RestaurantIndexItem
-/users/:user_id
    -ProfileComponent
    -ReviewsIndex
      -ReviewsIndexItem
-/reviews/new
    -ReviewForm
-/reviews/review.id
    -ReviewShow
-/reviews/:reviewId/edit
    -ReviewForm
```