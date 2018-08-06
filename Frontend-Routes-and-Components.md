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
* /knitting_times/:kinttingtimeId 
  * Knitting Time
* /profile
  * User Profile 
* /host 
  * Host Form 

# Components

## NavBar
* SessionButtonsContainer + SessionButtons
  * State: session

## Knitting Times
* KnittingTimesContainer + KnittingTimes
  * State: host, knittingtime 
  * Components: 
    * City Filter
      * State: knittingtime[:city]
    * City
      * State: knittingtime[:city]
    * Knitting Time List
      * State: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Knitting Time City List
      * State: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Knitting Time
      * State: knittingtime[:date, :hour, :address, :city, :host_id]

## Knitting Time
* KnittingTimeContainer + KnittingTime
  * State: host, user, knittingtime 
  * Components: 
    * Knitting Time Overview
      * State: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username]
    * Knitting Time Join Form
      * State: user[:id, :username, :email, :phone ]
    * Tea Time Description 
    * Host Name
      * State: host[:username], knittingtime[:host_id]
    * Host Photo
      * State: host[:username, :img_url
    * Host Overview
      * State: host[:username, :overview]

## User Profile (Dashboard)
* UserProfileContainer + UserProfile
  * State: host, knittingtime 
  * Components: 
    * Side Bar
      * State: user[:username]
    * Knitting Time List
      * State: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ] 
    * Knitting Time
      * State: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Add Knitting Time

## Host Form 
* HostProfileContainer + HostProfile
  * State: host 
  * Components: 
    * Side Bar
      * state: host[:img_url]
    * Form Host
      * State: host[:username, :email, :phone, :address, :date, :city, :overview]

## Session 
* SessionFormContainer + SessionForm
  * State: errors.login

## Footer




