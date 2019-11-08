# HTML
* **GET** / StaticPagesController#root

# API Endpoints
## users
* **POST** /api/users - sign up

## session
* **POST** /api/session - log in 
* **DELETE** /api/session - log out

## account
* **GET** /api/account -- account homepage??

## watchlist
* **GET** /api/watchlists -- returns watchlist
* **POST** /api/watchlists -- create new watchlist
* **GET** /api/watchlists/:watchlistID -- shows individual watchlist

## holdings
* **GET** /api/holdings -- returns holdings
* **POST** /api/holdings -- creates holding
*** GET** /api/holdings/:holdingID -- returns individual holding 
* **PATCH** /api/holdings/:holdingID -- edit holding, buy more stock
* **DELETE** /api/holdings/:holdingID -- delete holding, sell stock