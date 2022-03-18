``` JS
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'user1@email.com',
        name: 'User 1'
      },
      2: {
        id: 2,
        email: 'user2@email.com',
        name: 'User 2'
      }
    },
    products: {
      1: {
        id: 1,
        name: "Yeezy Boost 350 V2 Earth",
        style: "FX9033",
        color: "EARTH/EARTH/EARTH",
        price: 299.99,
        brand: "adidas",
        description: 'Yeezy Boost 350 V2 Earth description...',
        releaseDate: 02 / 22 / 2020
      },
      2: {
        id: 2,
        name: "Jordan 11 Retro Playoffs Bred (2019)",
        style: "378037-061",
        color: "BLACK/WHITE-VARSITY RED",
        price: 199.49,
        brand: "nike",
        description: "Jordan Brand brings back a monument of Jordan hype...",
        releaseDate: 12 / 14 / 2019
      },
      3: {
        id: 3,
        name: "SB Dunk Low Raygun Tie-Dye Black",
        style: "BQ6832-001",
        color: "BLACK/BLACK-ORANGE FLASH",
        price: 149.00,
        brand: "nike",
        description: "SB Dunk Low Raygun Tie-Dye Black description...",
        releaseDate: 12 / 28 / 2019
      }
    },
    cart: {
      1: {
        id: 1,
        status: false,
        amount: 898.99,
        productId: 1,
        userId: 1,
        quantity: 1
      },
      2: {
        id: 2,
        status: true,
        amount: 500.00,
        productId: 2,
        userId: 2,
        quantity: 2
      }
    },
    cartItems: {
      1: {
        id: 1,
        productId: 3,
        quantity: 1,
        total: 149.00,
        cartId: 1
      },
      2: {
        id: 2,
        productId: 1,
        quantity: 3,
        total: 898.99,
        cartId: 2
      }
    }
  },
  ui: {
    loading: true / false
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

{
  entities: {
    users: {
      1: {
         id: 1,
         email: 'user1@email.com',
         name: 'User 1'
      },
      2: {
         id: 2,
         email: 'user2@email.com',
         name: 'User 2'
      }
    },
    products: {
      1: {
          id: 1,
          name: "Yeezy Boost 350 V2 Earth",
          style: "FX9033",
          color: "EARTH/EARTH/EARTH",
          price: 299.99,
          brand: "adidas",
          description: 'Yeezy Boost 350 V2 Earth description...',
          releaseDate: 02/22/2020
      },
      2: {
          id: 2,
          name: "Jordan 11 Retro Playoffs Bred (2019)",
          style: "378037-061",
          color: "BLACK/WHITE-VARSITY RED",
          price: 199.49,
          brand: "nike",
          description: "Jordan Brand brings back a monument of Jordan hype...",
          releaseDate: 12/14/2019,      
      },
      3: {
          id: 3,
          name: "SB Dunk Low Raygun Tie-Dye Black",
          style: "BQ6832-001",
          color: "BLACK/BLACK-ORANGE FLASH",
          price: 149.00,
          brand: "nike",
          description: "SB Dunk Low Raygun Tie-Dye Black description...",
          releaseDate: 12/28/2019
      }
    },
    cart: { 
      1: { 
        id: 1,
        status: false,
        amount: 898.99,
        productId: 1,
        userId: 1,
        quantity: 1
      },
      2: { 
        id: 2,
        status: true,
        amount: 500.00,
        productId: 2,
        userId: 2,
        quantity: 2
      }
    },
    cartItems: { 
      1: { 
        id: 1,
        productId: 3,
        quantity: 1,
        total: 149.00,
        cartId: 1
      },
      2: { 
        id: 2,
        productId: 1,
        quantity: 3,
        total: 898.99,
        cartId: 2
      }
    }
  },
  ui: {
    loading: true/false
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