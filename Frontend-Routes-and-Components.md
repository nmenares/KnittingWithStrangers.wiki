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
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :name ]
    * Knitting Time City List
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :name ]
    * Knitting Time
      * state: knittingtime[:date, :hour, :address, :city, :host_id]

## Knitting Time
* KinittingTimeContainer + KnittingTime
  * State: host, user, knittingtime 
  * Components: 
    * Knitting Time Overview
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :name]
    * Knitting Time Join Form
      * state: user[:id, :name, :email, :phone ]
    * Tea Time Description 
    * Host Name
      *state: host[:name], knittingtime[:host_id]
    * Host Photo
      *state: host[:name, :photo]
    * Host Overview
      *state: host[:name, :overview]

## User Profile (Dashboard)
* UserProfileContainer + UserProfile
  * State: host, knittingtime 
  * Components: 
    * Side Bar
      * state: user[:name]
    * Knitting Time List
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :name ] 
    * Knitting Time
      * state: knittingtime[:date, :hour, :address, :city, :host_id], host[:id, :name ]
    * Add Knitting Time

## Hosting Form 
* HostProfileContainer + HostProfile
  * State: host 
  * Components: 
    * Side Bar
      * state: host[:photo]
    * Form Host
      * state: host[:name, :email, :phone, :address, :date, :city, :overview]

## Session 
* SessionFormContainer + SessionForm
  *State: errors.login


