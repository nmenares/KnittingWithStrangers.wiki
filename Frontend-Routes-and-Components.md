# Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * Main Page
    * `Footer`

# Frontend Routes
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/knittingtimes`
  * `KnittingTimes`
* `/knittingtimes/:knittingtimeId`
  * `KnittingTimeShow`
* `/profile`
  * `UserProfile` 
* `/users/:userId` 
  * `UserShowPage`
* `/knittingtime/new`
  * `KnittingTimeForm`
* `/knittingtime/:knittingtimeId/update`
  * `KnittingTimeForm`
* `/users/:userId/update`
  * `UpdateUserForm`

# Components

## NavBar
* SessionButtonsContainer + SessionButtons
  * State: session

## Knitting Times
* KnittingTimesContainer + KnittingTimes
  * State: user, city, knittingtime 
  * Components: 
    * City Filter
      * State: knittingtime[:city_id], city[:name]
    * City
      * State: city[:name]
    * Knitting Time List (Grouped by city)
    * Knitting Time Details
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lng, :zip, :host_id, :city_id], user[:id, :username], city[:name]
    * Create Knitting Time

## Knitting Time
* KnittingTimeContainer + KnittingTime
  * State: user, knittingtime 
  * Components: 
    * Knitting Time Details
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lng, :zip, :host_id, :city_id, :description], user[:id, :username], city[:name]
    * Knitting Time Join Form (prefill currentoUser info)
      * State: user[:id, :username, :email, :phone ]
    * Knitting Time Overview
      * State: user, knittingtime
      * Host Info (currentUser info)
        * user[:username, :email, :phone]
      * Host Photo
      * Knitting Time Description
        * State: knittingtime[:host_id, :description] user[:id, :description]

## User Profile (Dashboard)
* UserProfileContainer + UserProfile
  * State: user, knittingtime 
  * Components: 
    * Side Bar
      * State: user[:username]
    * Knitting Time List (booked)
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lng, :zip, :host_id, :city_id, :description], user[:id, :username]
    * Knitting Time List (hosted)
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lng, :zip, :host_id, :city_id, :description]
    * Book Knitting Times (Knitting Times index)
    * Create Knitting Time (Knitting Time form)

## Knitting Time Form 
* KnittingTimeFormContainer + KnittingTimeForm
  * State: knittingTime
  * Components: 
    * CurrentUser information (host information)
    * Knitting Time Details
      * date, hour, address1, address2, city, state, zip, description

## Session 
* SessionFormContainer + SessionForm
  * State: errors.login

## Footer




