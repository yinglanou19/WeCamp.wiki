Components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component) 
      *  `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/` - splash page
* `/login` - user login page
   * `SessionForm` 
* `/signup` - user signup page
   * `SessionForm` 
* `/discover` - listings index page
   * `FilterIndex`
   * Map
   * `SearchIndex`
   * `ListingsIndex`
* `/listings/:listingId` - listing show page
   * `ImageItems`
* `/bookings` - shows current user's bookings
