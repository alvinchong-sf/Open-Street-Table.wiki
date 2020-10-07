``` js 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Kebab",
        email: "kebab@skewers.com",
      },
      2: {
        id: 2,
        username: "Curry",
        email: "spicy30@curry.com",
      },
    },
    restaurants: {
      3: {
        id: 3,
        name: "Hot Wings",
        address: " 123 Wings St San Francisco CA 00000",
        reviewerId: 1
      },
      4: {
        id: 4,
        name: "Al's BBQ",
        address: " 456 45th St San Francisco CA 11111",
        reviewerId: 2
      }
    },
    reviews: {
      5: {
        id: 5,
        body: "Good Service, Good Food, Good Vibes",
        rating: 5/5,
        userId: 2,
        restaurantId: 2
      },
      6: {
        id: 6,
        body: "Steak was overcooked, but drinks were delicious ",
        rating: 4/5,
        userId: 1,
        restaurantId: 3
      },
    },
    reservations: {
      7: {
        id: 7,
        numberOfGuest: 2,
        date: 10-10-2010,
        time: 6:30pm,
        restaurantId:5
      },
      8: {
        id: 8,
        numberOfGuest: 4,
        date: 07-07-2017,
        time: 7:30pm,
        restaurantId:3
      },
    },
    cities: {
      1: {
        id: 1,
        cityName: "bluebirds like blueberries",
        restaurantId: 11,
      },
      2: {
        id: 2,
        cityName: "bluebirds also like blue potatoes",
        restaurantId: 25,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}


```