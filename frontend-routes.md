## Components
- `Root`
   - `app`
     - `NavBar`
     - (component to render by routes)
     - `Footer` 

The following routes, defined in App, will render components between `NavBar` and `Footer`


- `/`
  - `head`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/search?`
  - `BusinessIndex`
    - `BusinessIndexItem`
- `/users/:user_id`
    - `ProfileComponent`
    - `ReviewsIndex`
       - `ReviewsIndexItem`
- `reviews/new`
    - `ReviewForm`
- `/reviews/review.id`
    - `ReviewShow`
- `/reviews/:reviewId/edit`
    - `ReviewForm`