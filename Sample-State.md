```javascript
{
  entities: {
    campsites: {
      1: {
        id: 1,
        name: "Brewster River Camping",,
        description: "Riverside camping",
        latitude: 44.613609,
        longitude: -72.821579,
        location: "Stowe, Vermont",
        price: 30.00
      },
      2: {
        id: 2,
        name: "Sleepy Pines",
        description: "Rural camping",
        latitude: 47.119029,
        longitude: 114.775278,
        location: "Lozeau, Montana",
        price: 17.50
      },
    },
    users: {
      35: {
        id: 35,
        firstName: "Kenny",
        zipCode: 03753
      },
      403: {
        id: 403,
        firstName: "Tom",
        zipCode: 11237
      },
    },
    reviews: {
      100: {
        id: 100,
        title: "Amazing location!",
        body: "Especially love hearing the river at night.",
        rating: 5,
        camperId: 403,
        reservationId: 45
      },
      101: {
        id: 101,
        title: "Very quiet",
        body: "Lovely place, but definitely low-key.",
        rating: 4,
        camperId: 403,
        reservationId: 67
      }
    },
    reservations: {
      45: {
        id: 45,
        campsiteId: 1,
        startDate: 06-23-2019,
        endDate: 06-26-2019
      },
      67: {
        id: 67,
        campsiteId: 2,
        startDate: 07-04-2019,
        endDate: 07-10-2019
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