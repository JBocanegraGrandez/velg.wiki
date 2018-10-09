## Components
- `Root`
   - `app`
     - `NavBar`
     - (component to render by routes)
     - `Footer` 

The following routes, defined in App, will render components between `NavBar` and `Footer`


- `/`
  - `Home`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/search?`
  - `BusinessIndex`
    - `BusinessIndexItem`
- `/users/:userId`
    - `ProfileComponent`
    - `ReviewsIndex`
       - `ReviewsIndexItem`
- `reviews/new`
    - `ReviewForm`
- `/reviews/reviewId`
    - `ReviewShow`
- `/reviews/:reviewId/edit`
    - `ReviewForm`