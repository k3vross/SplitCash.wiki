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
        category: "food",
        description: "taco bell",
        amount: 12.50,
        loanerId: 1,
        borrowewId: 2,
        splitType: "half"
      },
      2: {
        id: 2,
        category: "bills",
        description: "pg&e",
        amount: 70.50,
        loanerId: 1,
        borrowerId: 2,
        splitType: "full-amount"
      }
    },
    comments: {
      1: {
        id: 1,
        category: "food",
        description: "taco bell",
        amount: 12.50,
        loanerId: 1,
        borrowewId: 2,
        splitType: "half"
      },
      2: {
        id: 2,
        category: "bills",
        description: "pg&e",
        amount: 70.50,
        loanerId: 1,
        borrowerId: 2,
        splitType: "full-amount"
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