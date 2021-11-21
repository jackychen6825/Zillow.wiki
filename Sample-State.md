```j

{
  entities: {
    homes: {
      2: {
        id: 2,
        address: "11 Colonial Road, Brooklyn, NY 11228",
        latitude: 43.1923791,
        longitude: -65.8123789,
        city: "Brooklyn",
        state: "NY",
        zipcode: 11228, 
        bedrooms: 4,
        bathrooms: 4,
        sqft: 3000,
        description: "This elegant single family home sits on a tree-lined street in highly desirable Bay Ridge, just minutes to Littleton Academy elementary, Heritage High School, downtown Littleton & Brooklyn center...",
        year_built: 1999,
        price: 1000000,
        for_sale: true,
        seller_id: 81
      }
    },
    users: {
      56: {
        id: 56,
        email: "jacky@gmail.com"
      },
      27: {
        id: 27,
        email: "james@gmail.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: ["Incorrect username/password combination"],
    homeForm: ["Home information cannot be blank"],
    search: ["Address is out of bounds or doesn't exist"]
  },
  session: { currentUserId: 56 }
}