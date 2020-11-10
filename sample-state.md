{

  entities: {

    stocks: {

      1: {
        id: 1,
        name: 'Apple'
        ticker_symbol: 'AAPL',
        price: 117.43
 
      },
      2: {
        id: 2,
        name: 'Fastly'
        ticker_symbol: 'FSLY',
        price: 69.80
        
      }
    },
    users: {
      1: {
        id: 1,
        username: "kanyewest",
        email: "rapgoat@hotmail.com 
      },
    },
    transactions: {
      10: {
        user_id: 1,
        stock_id: 2,
         share_quantity: 10,
        transaction_type: sell
        transaction_cost: ?
        is_completed: false
      },
      1445: {
        userId: 2,
        stockId: 2,
        share_quantity: 10,
        transaction_type: buy
        transaction_cost: ?
        is_completed: true
      }
    },
    watchList: {
      10: {
        userId: 1,
        stockId: 1,
      },
      2: {
        userId: 1,
        stockId: 5,
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {

    login: ["Incorrect username or password combination"],
    Transaction: ["Insufficient funds to complete buy order"],
    Transaction: ["Quantity to sell exceeds what you have"]

  },

  session: { currentUserId: 1 }
