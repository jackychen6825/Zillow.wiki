```j

{
  entities: {
    properties: {
      1: {
        id: 1,
        price: 1000000,
        address: "1919 Colonial Road, Brooklyn NY, 11228",
        layout: "3 bedrooms 3 bathrooms",
        listingType: "sale",
        ownerId: 1
      },
      2: {
        price: 1200000,
        address: "779 Berkshire Road, Brooklyn NY, 11225",
        layout: "5 bedrooms 3 bathrooms",
        listingType: "sale",
        ownerId: 12
      },
      3: {
        price: 1600,
        address: "349 Columbus Road, Brooklyn NY, 11220",
        layout: "1 bedroom 1 bathroom",
        listingType: "rental",
        ownerId: 15
      }
    },
    users: {},
    saves: {
        1: {
           homeId: 1, 
           userId: 22
        }, 
        13: {
           homeId: 12, 
           userId: 19
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: { login: ["Incorrect username/password combination"]},
  session: { currentUserId: 63 }
}