``` JS
{
  entities: {
    users: {
      1: {
         id: 1,
         email: 'test@email.com',
         name: 'Test Test'
      }
    },
    products: {
      1: {
          id: 1,
          name: "Yeezy Boost 350 V2 Earth",
          ticker: "YB350V2-RTH",
          style: "FX9033",
          color: "EARTH/EARTH/EARTH",
          retailPrice: 299.99,
          releaseDate: 02/22/2020,
          brand: "adidas",
          description: ""
      },
      2: {
          id: 2,
          name: "Jordan 11 Retro Playoffs Bred (2019)",
          style: "378037-061",
          color: "BLACK/WHITE-VARSITY RED",
          retailPrice: 199.49,
          releaseDate: 12/14/2019,
          brand: "nike",
          description: "Jordan Brand brings back a monument of Jordan hype with the Air Jordan 11 Retro Playoffs Bred."
      },
      3: {
          id: 3,
          name: "SB Dunk Low Raygun Tie-Dye Black",
          style: "BQ6832-001",
          color: "BLACK/BLACK-ORANGE FLASH",
          retailPrice: 149.00,
          releaseDate: 12/28/2019,
          brand: "nike",
          description: ""
      }
    },
    productListing: {
      1: {
          id: 1,
          product_id: 2,
          price: 299.99
        },
      2: {
          id: 2,
          product_id: 1,
          price: 199.49
        }
    },
    cart: { 
      1: { 
        id: 1,
        productId: 1,
        userId: 1,
        quantity: 1
      },
      2: { 
        id: 2,
        productId: 2,
        userId: 1,
        quantity: 2
      }
    }
  },
  ui: {
    filters: {
      query: 'jordan',
      loading: true/false
    }
  },
  errors: {
    signup: ["Invalid email"],
    login: ["Incorrect email and/or password! Please try again."],
    productForm: ["Please fill all required fields!"]
  },
  session: { 
    userId: 1 
  }
}

```