```javascript
{
  entities: {
    campsites: {
      1: {
        id: 1,
        name: "Brewster River Camping",
        location: "Stowe, Vermont",
        price: 30.00
      },
      2: {
        id: 2,
        name: "Sleepy Pines",
        location: "Lozeau, Montana",
        price: 17.50
      },
    },
    users: {
      35: {
        id: 35,
        username: "kennylozeau"
      },
      403: {
        id: 403,
        username: "lebrunner2002"
      },
    },
    reviews: {
      100: {
        id: 100,
        title: "Amazing location!",
        body: "Especially love hearing the river at night.",
        rating: 5,
        camperId: 403,
        campsiteId: 1
      },
      101: {
        id: 101,
        title: "Very quiet",
        body: "Lovely place, but definitely low-key.",
        rating: 4,
        camperId: 403,
        campsiteId: 2
      }
    }
  },
  ui: {
    loading: false
  },
  errors: {
    login: ["Sorry, invalid username or password!"]
  },
  session: {
    currentUserId: 35
  }
}
```