``` js 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Kebab",
        email: "kebab@skewers.com",
        photoUrl: "/assets/images/photos/fsdafsdfsadfasdfsdf.svg"
      },
      2: {
        id: 2,
        username: "Curry",
        email: "spicy30@curry.com",
        photoUrl: "/assests/images/photos/riwqoprsdhfsiadhgfiasdfad.svg"
      },
    },
    restaurants: {
      3: {
        id: 3,
        name: "Hot Wings",
        address: " 123 Wings St San Francisco CA 00000",
        phoneNumber: 111-222-3333,
        hours: "Monday-Sunday 11:30am - 11:30pm",
        paymentOption: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        cuisine: "American Traditional",
        dressCode: "Casual",
        crossStreet: "Jefferson/16th st",
        reviewerId: 1,
        imageUrl: "/assets/images/snaps/fjdporqiehnpodav.svg"
      },
      4: {
        id: 4,
        name: "Al's BBQ",
        address: " 456 45th St San Francisco CA 11111",
        phoneNumber: 555-999-8888,
        hours: "Tuesday-Sunday Lunch 11:00am - 3:00pm Dinner 5:30pm - 10:30pm ",
        paymentOption: "Visa, MasterCard, AMEX, DISCOVER, Apple Pay ",
        cuisine: "Barbecue",
        dressCode: "Casual",
        crossStreet: "2nd Avenue/Main st "
        reviewerId: 2, 
        imageUrl: "/assets/imgaes/snaps/fhjsadhfuiwefb.svg"
      }
    },
    reviews: {
      5: {
        id: 5,
        body: "Good Service, Good Food, Good Vibes",
        rating: 5,
        userId: 2,
        restaurantId: 2
      },
      6: {
        id: 6,
        body: "Steak was overcooked, but drinks were delicious ",
        rating: 4,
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
    signup: ["Username already taken", "Password must be at least 6 characters"],
  },
  session: { currentUserId: 2 }
}


```