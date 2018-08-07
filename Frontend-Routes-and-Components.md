# Functional Component Hierarchy
* Root
  * App
    * NavBar
    * Main Page
    * Footer

# Frontend Routes
* /
  * Splash
* /login
  * Session Form
* /signup
  * Session Form
* /knitting_times
  * Knitting Times
* /knitting_times/:knittingtimeId 
  * Knitting Time Show
* /profile
  * User Profile 
* /users/:userId 
  * user public ShowPage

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
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lon, :zip, :user_id, :city_id], user[:id, :username], city[:name]
    * Create Knitting Time

## Knitting Time
* KnittingTimeContainer + KnittingTime
  * State: user, knittingtime 
  * Components: 
    * Knitting Time Details
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lon, :zip, :user_id, :city_id, :description], user[:id, :username], city[:name]
    * Knitting Time Join Form (prefill currentoUser info)
      * State: user[:id, :username, :email, :phone ]
    * Knitting Time Overview
      * Host Info
        * State: user[:id :username], knittingtime[:host_id]
      * Host Photo
      * Knitting Time Description
        * State: knittingtime[:description]

## User Profile (Dashboard)
* UserProfileContainer + UserProfile
  * State: user, knittingtime 
  * Components: 
    * Side Bar
      * State: user[:username]
    * Knitting Time List (booked)
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lon, :zip, :user_id, :city_id, :description], user[:id, :username]
    * Knitting Time List (hosted)
      * State: knittingtime[:date, :hour, :address1, :address2, :city, :state, :lat, :lon, :zip, :user_id, :city_id, :description]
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




