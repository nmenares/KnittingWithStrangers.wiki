React Component Hierarchy# 
## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * Main Page
    * Footer

## NavBar
* SessionButtonsContainer + SessionButtons
  * State: session

Note: All other components are rendered inside of MainPage

## Knitting Times
* KinittingTimesContainer + KnittingTimes
  * State: host, knittingtime 
  * Components: 
    * City Filter
      * state: knittingtime[:city]
    * City
      * state: knittingtime[:city]
    * Knitting Time List
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Knitting Time City List
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Knitting Time
      * state: knittingtime[:date, :hour, :address, :city, :host_id]

## Knitting Time
* KinittingTimeContainer + KnittingTime
  * State: host, user, knittingtime 
  * Components: 
    * Knitting Time Overview
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username]
    * Knitting Time Join Form
      * state: user[:id, :username, :email, :phone ]
    * Tea Time Description 
    * Host Name
      * state: host[:username], knittingtime[:host_id]
    * Host Photo
      * state: host[:username, :img_url
    * Host Overview
      * state: host[:username, :overview]

## User Profile (Dashboard)
* UserProfileContainer + UserProfile
  * State: host, knittingtime 
  * Components: 
    * Side Bar
      * state: user[:username]
    * Knitting Time List
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ] 
    * Knitting Time
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :username ]
    * Add Knitting Time

## Hosting Form 
* HostProfileContainer + HostProfile
  * State: host 
  * Components: 
    * Side Bar
      * state: host[:img_url]
    * Form Host
      * state: host[:username, :email, :phone, :address, :date, :city, :overview]

## Session 
* SessionFormContainer + SessionForm
  * State: errors.login


