# 🎯 Redux State Shape

The application uses **Redux Toolkit** for state management. Below is the basic structure of the Redux store:

```js
{
  session: {
    user: {
      id: 1,
      firstName: "John",
      lastName: "Doe",
      email: "john@example.com",
      username: "JohnD"
    }
  },
  spots: {
    1: {
      id: 1,
      ownerId: 2,
      name: "Luxury Beach House",
      city: "Miami",
      state: "FL",
      price: 250,
      avgRating: 4.7,
      Long: -4528.32,
      Lat: 22523.32
    }
  },
  reviews: {
    1: {
      id: 1,
      userId: 3,
      spotId: 1,
      review: "Amazing experience!",
      stars: 5
    }
  }
}
