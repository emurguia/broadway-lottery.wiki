## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

### App Design

#### Objective
Make Broadway shows more accessible by making it easier to enter online lotteries. 

Prices of Broadway shows are often inaccessible, but in the past few years many shows have begun offering deeply discounted tickets through daily online lotteries. However knowing which shows offer lotteries, and when each lottery opens and closes every day, can be a difficult task to manage. The goal of this app is to make it easy for Broadway super-fans and casual theatergoers alike to enter lotteries daily. 

#### Audience
This app is for anyone who wants to see Broadway shows but doesn't necessarily want to spend $200 on a ticket. Whether it is tourists who are hoping to get lucky on their trip to the city or local college students who desperately want to see the Next Big Thing, anyone who wants to win cheap Broadway tickets is a potential user of this app. 

The biggest target will be theater fans living in the New York area who will be able to enter daily and will benefit from having an app to organize their many, longterm entries. 

#### Experience
A new user will be greeted with a welcome/how to screen describing the purpose of the app and how entering online Broadway lotteries works. After this welcome screen, the user will proceed to a series of screens/form that ask the user to fill out their basic information. (This is the information that the online lottery forms require) After filling this out once, a user will never have to fill it out again. 

A typical user would open the app to a homepage that lists every lottery available for entry. The user would be able to select all lotteries that they were interested in and hide any they were not interested in. The page would indicate which lotteries were currently open, when they close, which ones were currently closed, etc. When a user tapped on a lottery, they would be brought to the entry page (a webpage) for that lottery with all their information already filled out in the form. The user would then verify the form ("I am not a Robot") and click submit. The user would then be taken back to the home screen and be able to enter another lottery. 

[Back to top ^](#)

---

### Technical

#### Screens
* Welcome -- UIPageView with 4 Views user swipes through 
* Collect User Info -- form that collects basic user info
* Home Lottery Page -- table that displays available lotteries to enter
* Lottery Entry -- web page embeds for each lottery 
* Options Page -- options to change notification settings and autofill info 

#### External services
* [SwiftKeychainWrapper](https://github.com/jrendel/SwiftKeychainWrapper)
* [IQKeyboardManager](https://github.com/hackiftekhar/IQKeyboardManager)
* [SwiftWebVC](https://github.com/meismyles/SwiftWebVC)

#### Views, View Controllers, and other Classes
Views: 
* Show Cell -- a cell that displays information about a show 
* Setting Cell -- a cell that displays settings information 
* Show Notification Cell -- cell that displays notification settings for a show 

View Controllers: 
* WelcomePageViewController -- Page View Controller that handles welcome logic 
* UserInfoViewController -- View Controller that handles collection of user data 
* HomeViewController -- View Controller that displays shows in a table view  
* SettingsViewController -- View Controller that handles settings logic and displays settings in table view

Other Classes: 

Data models: 
* Show -- model that stores titles and lottery times of shows 

Internal services: 

Extensions: 
* UIColor+Utility -- standardize colors throughout app 
* UIFont+Utility -- standardize fonts throughout app

Supporting: 
* Constants -- holds constants references for setting keys 

[Back to top ^](#)

---

### MVP Milestones

#### Week 1
Monday: 
* Finish App Design Document - 4 hours - DONE 

Tuesday: 
* Create Welcome storyboard with ability to swipe through to different views - 1 hour - DONE 
* Add text elements and images for each view - 1 hour - DONE 
* Connect button to CollectUserInfo - 1 hour - DONE 

Wednesday:
* Set up CollectUserInfo storyboard and connect to ViewController - .5 hours - DONE 
* Set up SwiftKeychainWrapper pod - .5 hours - DONE 
* Set up IQKeyboardManager pod - .5 hours - DONE 
* Put values of textfields into keychains- 3 hours - DONE 

Thursday:
* Create Constants.swift to store key values for keychain - 1 hour - DONE 
* Create "Finished" button in CollectUserInfo to take user to Lottery Home- 2 hours - DONE 

Friday:
* Set up UserDefaults isLoggedIn - 1 hour - DONE 
* Configure AppDelegate so Welcome/CollectUserInfo only shows up if first time user - 3 hours - DONE 

#### Week 2
Monday: 
* Create Show class with title, open time, close time variables - .5 hours - DONE 
* Create enum with cases for all shows - .5 hours - DONE 
* Create TableView for LotteryHome - .5 hours - DONE
* Create ShowCell - .5 hours - DONE 
* Populate ShowCells with show information - 2 hours - DONE 

Tuesday:
* Collect URLs of all online lotteries to connect to - .5 hours - DONE 
* Set up SwiftWebVC for every lottery entry web page - 4 hours - DONE

Wednesday:
* Connect each cell to corresponding Lottery Web Page - 4 hours - DONE 

Thursday: 
* Get ids of inputs for all lottery entry websites - 1 hour - DONE
* Write JavaScript to autofill user info - 3 hours - DONE

Friday: 
* Inject JavaScript into WKWebView by creating WKUserScripts for each website - 3 hours - DONE 
* Test autofill functionalities - 1 hour - DONE 

#### Week 3
Monday: 
* Create Settings Table View and connect to View Controller - .5 hours - DONE
* Set up Settings Cell and Show Notification Cell - 1 hour - DONE
* Display Show Notifications dynamically - 3 hours - DONE
* Set up notifications for shows based on lottery opening/closing times - 5 hours - DONE 

Tuesday: 
* Continue setting up notifications 
* Test notifications based on time - 1 hour - DONE 

Wednesday: 
* Connect on/off slider with sending notifications for shows - 4 hours - DONE 

Thursday: 
* Create a Edit User Info Button that directs view to CollectUserInfo - 1 hour - DONE 
* Update logic so keychain values can be updated when user edits - 3 hours - DONE 

Friday: 
* Design UI that indicates whether a lottery is open or closed - 1 hour 
* Implement UI based on time - 3 hours  

Other tasks: 
* Display lottery open/close times in local times instead of eastern time - DONE 
* Fix midnight am/pm issue - DONE  
* Add Header to Notifications Table View (explanation) - DONE 
* Collect User Info - Form validation → prevent user from continuing if not all fields are filled out - DONE 
* Refresh Settings page when application becomes active
* Figure out how to link Facebook/Twitter apps to web views
* Figure out how to vary lottery close time based on matt/evening performance 


#### Week 4
_starting the polish_
Monday: 
* Choose fonts and colors - 3 hours
* Add fonts and colors to UIColor+Utility and UIFont+Utility - 1 hour

Tuesday:  
* Layout and design edits - 3 hours 

Wednesday: 
* Draft and edit copy for Welcome, GetUserInfo, and Settings - 3 hours 

Thursday: 
* Create graphics from app interface to add to Welcome screen - 3 hours
* Add graphics to Welcome screen - 1 hour 

Friday: 
* Design App icon/logo - 4 hours 

#### Week 5
_submitting to the App Store_

* User Testing 
* Bug fixes and final tweaks 
* Double check all lottery times


[Back to top ^](#)