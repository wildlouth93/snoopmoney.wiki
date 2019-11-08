# Frontend Routes

Our components are organized as follows: 

* Root
  * App
    * NavBar/SearchBar
    * Main
    * Footer

The following routes, defined in App, will render components between NavBar/SearchBar and Footer.

* /
  * when logged in 
    * Dashboard
      * Holdings 
        * Holding 
      * Watchlist 
        * WatchedCompany
  * when logged out 
    * signin/signup page 
* /login 
  * SessionForm
* /signup 
  * SessionForm
* STOCK API STUFF -- Not 100% nailed down yet