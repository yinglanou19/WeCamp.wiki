Components are organized as follows:

* `Root`
   * `App`
      * `NavBar` 
         * `SearchIndex`
      * (main component) 
      *  `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/` - splash page
   * `SessionForm` - login/signup page

* `/discover` - listings index page
   * `FilterIndex`
   * `Map`
   * `ListingsIndex`

* `/listings/:listingId` - listing show page
   * `ListingShow`

* `/users/:id/bookings` - shows current user's bookings
   * `bookingsIndex`
