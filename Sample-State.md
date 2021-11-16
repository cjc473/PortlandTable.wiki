```
{
  entities: {
    users: {
      5: {
        id: 5,
        username: "DumplingMom79",  
        email: "winemom79@gmail.com"
      },
      15: {
        id: 15,
        username: "foodcartfan6",
        email: "bobsimpson12@hotmail.com"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: Fried Egg I'm In Love,
        description: "Fried Egg I'm In Love makes Portland's best breakfast sandwiches. Each fried egg 
                     sandwich has a punny name, a perfectly cooked egg, and is crafted with love."
        price: 1
        neighborhood: Laurelhurst
        primary_tag: Breakfast
        secondary_tag: Sandwich
        tertiary_tag: Vegan-Friendly
      },
      2: {
        id: 2,
        name: Buranko,
        description: "Buranko Cafe is a sister space from Phat Cart cafe located in downtown Portland, 
                     serving a blend of modern asian fusion comfort food."
        price: 2
        neighborhood: Old Town
        primary_tag: Korean
        secondary_tag: Thai
      },
      3: {
        id: 3,
        name: Nostrana,
        description: "Nostrana specializes in wood-fired, hand-tossed pizzas, creative seasonal pastas, 
                     robust meat and fish dishes and an award-winning selection of wines from Italy and 
                     the Northwest."
        price: 4
        neighborhood: Hollywood
        primary_tag: Italian
      },
    },
    reservations: {
        1: {
           id: 1, 
           time: 'Dec 12, 2021 / 07:00:00PM'
           party_size: 6
           restaurant_id: 28
           userId: 12
        }
        2: {
           id: 2, 
           time: 'Dec 11, 2021 / 08:30:00PM'
           party_size: 4
           restaurant_id: 19
           userId: 5
        }
    }
    reviews: {
        1: {
           id: 1, 
           title: "Best Pho in Southeast!"
           body: "Always delicious and fairly priced. The staff work hard to provide food quickly. My 
                 go-to for great Pho."
           score: 5
           restaurant_id: 6
           author_id: 13
        }
        16: {
           id: 16, 
           title: "Disappointing"
           body: "The steak was grey and kind of bland. Overpriced cocktails."
           score: 2
           restaurant_id: 6
           author_id: 13
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    reviewForm: ["Review cannot be blank"],
  },
  session: { currentUserId: 20 }
}
```