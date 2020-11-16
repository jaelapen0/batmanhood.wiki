{

  entities: {

    stocks: {

      1: {
        id: 1,
        name: 'Apple'
        tickerSymbol: 'AAPL'
      },
      2: {
        id: 2,
        name: 'Fastly'
        tickerSymbol: 'FSLY'
        
      }
    },
    users: {
      1: {
        id: 1,
        email: "rapgoat@hotmail.com,
        firstName: 'Kanye',
        lastName: 'West',
        buyingPower: '100000.00'

      },
    },
    transactions: {
      10: {
        user_id: 1,
        tickerSymbol: 'APPL',
        shareQuantity: 10,
        transactionType: 'sell'
        pricePerShare: ?
        isCompleted: false
      },
      1445: {
        userId: 1,
        tickerSymbol: 'FSLY',
        shareQuantity: 10,
        transactionType: 'buy'
        transactionCost: ?
        isCompleted: true
      }
    },
    watchList: {
      10: {
        userId: 1,
        tickerSymbol: 'APPL',
      },
      2: {
        userId: 1,
        tickerSymbol: 'FSLY',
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
