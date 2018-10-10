```
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "long review...",
        userId: 2,
        rating: 4.5,
        restaurantId: 25,
        funny: 3
      },
      4: {
        id: 4,
        body: "best place...",
        userId: 3,
        rating: 4.5,
        restaurantId: 20,
        cool: 5
      },
    },
    users: {
      11: {
        id: 11,
        username: "reviewer1992",
        email: 'his@email.com',
        authoredReviews: [1,4],
        location: "San Francisco",
        bookmarks: [224,35,48]
      },
      25: {
        id: 25,
        username: "reviewer1998",
        email: 'her@email.com',
        authoredReviews: [1,5],
        location: "San Francisco",
        bookmarks: [10,20,48]
      }
    },
    business: {
      15: {
        id: 15,
        restaurantName: "Pho-King",
        address: '638 International Blvd',
        neighborhood: 'Rockridge',
        city: "Oakland",
        state: "CA",
        zipCode: 94606
      },
    pictures: {
      15: {
        id: 15,
        caption: "hot-pho",
        authorId: 5,
        businessId: 5,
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