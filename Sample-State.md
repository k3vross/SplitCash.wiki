```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "SammyW",
        email: "s@email.com",
        friendships: [1, 2],
        bills: [1, 2]
      },
      2: {
        id: 2,
        username: "MikeyM",
        email: "m@email.com",
        friendships: [1],
        bills: [1]
      },
      3: {
        id: 3,
        username: "JoeyB",
        email: "j@email.com",
        friendships: [2],
        bills: [2]
      }
    },
    friendships: {
      1: {
        id: 1,
        user_id: 1,
        friend_id: 2,
        friendship_confirmed: true,
      },
      2: {
        id: 2,
        user_id: 1,
        friend_id: 3,
        friendship_confirmed: false,
      }
    },
    bills: {
      1: {
        id: 1,
        category: "food",
        description: "taco bell",
        amount: 75.50,
        loanerId: 1,
        borrowewId: 2,
        splitType: "half",
        comments: [1]
      },
      2: {
        id: 2,
        category: "bills",
        description: "pg&e",
        amount: 70.50,
        loanerId: 1,
        borrowerId: 3,
        splitType: "full-amount",
        comments: [2]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "You bought way too much Taco Bell. I'm not paying for this!",
        authorId: 2,
        billId: 1
      },
      2: {
        id: 2,
        body: "Pay the bills",
        authorId: 3,
        billId: 2
      }
    },
  },
  errors: {
    login: ["Incorrect username/password combination"],
    billForm: ["Bill amount cannot be blank"], ["Bill description cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```