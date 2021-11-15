```
{
  entities: {
    users: {
      5: {
        id: 5,
        username: "DumplingMom79",  
        email: "dumplingmom79@gmail.com"
      },
      15: {
        id: 15,
        username: "fine_diner_6",
        email: "finediner6@gmail.com"
      }
    },
    restaurants: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,

      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },

    reservations: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
    reviews: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 20 }
}
```