```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "SammyW",
        email: "s@email.com"
      },
      2: {
        id: 2,
        username: "MikeyM",
        email: "m@email.com"
      },
      3: {
        id: 3,
        username: "JoeyB",
        email: "j@email.com"
      }
    },
    bills: {
      1: {
        id: 1,
        description: "taco bell",
        authoredChirpIds: [1, 3],
        likedChirpIds: [1],       
      },
      2: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        likedChirpIds: [1,3], 
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```