# General
* App
* * NavBar
* * MainPage (all other Components are rendered inside here)
* * Footer

# Nav Bar
**State:** CurrentUser
**Note:** Changes when making new Project
* Components:
* * SessionButton
* * Project Menu
* * * Project Menu List Items
* *  New Project Button


(Under Creating New Project URL)
* Components:
* * Link to Creator Handbook
* * Link to Campus
* * Link to Help 
* * Link to Project Rules


# Home Page
**State:** CurrentUser, Projects, Links
* ProjectIndexContainer (Category Tabs)
* * ProjectIndex
* * * Project Index Items
* * * Project Index List
* * * * Project Index List Items

* LinkIndexContainer
* * Link Index

![LPHome](https://i.imgur.com/do0mhBv.png)


# New User/Session Page
**State:** CurrentUser

if NewUser 
* UserFormContainer
* * UserForm
* * * Username/Password Input
* * * Submit Button
* * * Facebook Sign In Button

if NewSession
* SessionFormContainer
* * SessionForm
* * * Username/Password Input
* * * Submit Button
* * * Facebook Sign In Button
![LPNewSession](https://i.imgur.com/vABz89y.png)

# Search
* SearchIndexContainer
* * SearchIndexListItems

![LPSearch](https://i.imgur.com/XNvuar3.png)

# USER PROFILE
**State:** CurrentUser, Projects
* Backed Projects Index Container
* * Backed Projects Index
* * * Backed Projects Index Items

![LPUserProfile](https://i.imgur.com/xASjcIp.png)

# New Project
* New Project Form Container
* * New Project Form
* * New Project Tabs

![LPNewProject](https://i.imgur.com/PLyWwgn.png)

# Project Show Page
**State:** CurrentUser, Projects

* Project Summary Container
* * Project Current Stats
* * Project Movie/Image
* * Project Summary Body
* * Project Title

* Project Container
* * Project Nav
* * * Campaign Tab
* * * FAQ Tab
* * * Updates Tab
* * * Community Tab
* * Project Body
* * Project Rewards Index
* * * Project Rewards List Items

![LPProjectShow](https://i.imgur.com/4lkt9IZ.png)