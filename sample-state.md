```
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "long review...",
        user_id: 2,
        rating: 4.5,
        restaurant_id: 25,
        funny: 3
      },
      4: {
        id: 4,
        body: "best place...",
        user_id: 3,
        rating: 4.5,
        restaurant_id: 20,
        cool: 5
      },
    },
    users: {
      11: {
        id: 11,
        username: "reviewer1992",
        email: 'his@email.com',
        authored_reviews: [1,4],
        location: "San Francisco",
        bookmarks: [224,35,48]
      },
      25: {
        id: 25,
        username: "reviewer1998",
        email: 'her@email.com',
        authored_reviews: [1,5],
        location: "San Francisco",
        bookmarks: [10,20,48]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Your review cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```