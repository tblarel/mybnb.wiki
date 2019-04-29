## Frontend Routes

Mybnb is a Single Page Application organized as follows:

* `Root`
  * `App`
  * * `NavBar`
    * (Main component to be rendered)
    * `Footer`

The following routes are defined in `App` and control the rendering of components between the `NavBar` and `Footer`: 

* `/`
* * Landing Page

* `/users/:id`
* * ProfileComponent

* `/spots`
* * SpotsIndex
* * * SpotIndexElement
* * * MapComponent

* `/spots/:id`
* * SpotShow

* `/spots/new`
* * CreateSpotForm

* `/spots/:id/edit`
* * EditSpotForm

* `/spots/:id/booking`
* * BookingForm

* `/spots/:id/review`
* * ReviewForm

* `/bookings`
* * BookingsIndex


