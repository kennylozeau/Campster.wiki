# Frontend Routes

The components which are rendered consistently are organized as follows:
* Root
  * App
    * NavBar (holds SearchBar except at root path)
    * -- Variable content will be rendered here, as needed --
    * Footer

What follows are the frontend routes and the subsequent components which will be rendered upon navigating to each route:
* /
  * SearchBar
* /login
  * SessionForm
* /signup
  * SessionForm
* /discover
  * CampsiteIndex
    * CampsiteIndexItem
  * MapResults
* /trips
  * Profile
  * Reservations
* /campsites/:campsiteId
  * Photos
  * ReserverationModal
  * CampsiteItem
    * Reviews
* /users/:userId
  * Profile