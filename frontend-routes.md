The components are organized as follows:

* Root
  - App

    - NavBar
       - (main component goes here)
    - Footer


The following routes, defined in App, will render components between NavBar and Footer.


#MainContent
* /(when not logged in)
  - Splash

* / (when logged in)
  - portfolio
  - Watchlist
  - search
  - graph

* /login
  - SessionForm

* /signup
  - Signup Form

* /account
  - ProfileComponent
  - Stocks_index
  - StockIndexItem

* /stocks/:ticker_symbol
  - show_stock