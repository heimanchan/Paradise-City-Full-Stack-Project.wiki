## Hierarchy
* `Root`
  *  `App`
      * `NavBar`
      * `Main`
      * `Footer`

## Routes and Components
* `/`
  * `Index`
* `/login`
  * `SessionForm`
* `/signup`
  * `CreateUserForm`

* `/spots`
  * `SpotIndex`
    * `SpotIndexItem`
* `/spots/:spotId`
  * `SpotShow`
    * `SpotPictures`
      * `SpotPicturesItems`
    * `SpotInfo`
    * `CreateBookingForm`
    * `ReviewIndex`
      * `ReviewIndexItem`
      * `CreateReviewForm`
    * `Map`

* `/users/:userId`
  * `UserShow`
    * `BookingIndex`
      * `BookingIndexItem`