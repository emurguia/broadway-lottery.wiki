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
    * [Week 6](#week-6)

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
* SwiftKeychainWrapper
* SwiftWebVC 

#### Views, View Controllers, and other Classes
Views: 
* Show Cell -- a cell that displays information about a show 

View Controllers: 
* WelcomePageViewController -- Page View Controller that handles welcome logic 
* UserInfoViewController -- View Controller that handles collection of user data 
* HomeViewController -- View Controller that displays shows in a table view  
* OptionsViewController -- View Controller that handles options logic 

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
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* Sketch out storyboard of app/user flow 
* Research embedding web pages, filling forms on web page
* Detail UI and all functionality (and stretch functionality) 
 
#### Week 2
_finishing a usable build_
Monday: 
* Finish App Design Document - 4 hours 

Tuesday: 
Welcome 
* Create storyboard with ability to swipe through to different views - 1 hour
* Add text elements and images for each view - 1 hour
* Connect button to CollectUserInfo - 1 hour 

Wednesday - Friday: 
CollectUserInfo
* Set up Storyboard and connect to ViewController - .5 hours 
* As user fills out textfields, save data to keychain - 3 hours 
* Create Constants.swift to store key values for keychain - 1 hour  
* Switch view to LotteryHome after last screen - 1 hour 
* Configure AppDelegate so welcome/collect user info only shows up if first time user - 2 hours 

#### Week 3
LotteryHome
* Create TableView and TableViewCell 
* Hard code in number of cells/contents of cells 
* Create Show class with title, open time, close time variables 
* Create enum with cases for all shows 
* Connect each cell to corresponding Lottery Web Page 

LotteryEntry 
* Autofill user information into forms by injecting JavaScript  

#### Week 4
* Lottery home shows if lottery is open/closed; user can select favorite lotteries 
* Push notifications for lottery open/close times  

#### Week 5
_starting the polish_
* UI/Design 

#### Week 6
_submitting to the App Store_
* Write and perfect copy 
* Add graphics to how-to/welcome 
* App icon/logo 

[Back to top ^](#)