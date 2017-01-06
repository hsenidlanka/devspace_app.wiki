![hSenid Software International](https://cloud.githubusercontent.com/assets/6917716/21002828/cd60ccc6-bd4d-11e6-8ff9-9dfddc49e42d.jpg  "hSenid Software International")

# PizzaShefu QA Release Note
## GIT Location
	
Branch : **master**

Tag : **1.1.0**

To clone the project and checkout the tag, use the following commands
	
$ `git clone https://github.com/hsenidlanka/devspace_app.git`

$ `git checkout 1.1.0`

## How to Apply The Patch	

* First go to **/devspace_app/modules/database/** import **pizza-shefu_create-tables.sql**,  **initialize_tables.sql** and **contact_us.sql** into your database server.
* Then go to using terminal **/devspace_app/modules/parent/** run `mvn clean install`
* After that put Individual war files in **/devspace_app/modules/** into tomcat server's **$CATALINA_HOME/webapps/** folder.
* After that you need to start the **core server.**
    * First go to **/devspace_app/modules/core-server/target/** using the **terminal**
    * Then run `tar -xvf core-server.tar.gz` then `cd /bin`
    * Finally  `./core-server start`
    * If you need to confirm the core server is running run command  `./core-server status`
* Now you need to start your tomcat server (If it was shutdown )


## Modules Affected

* Admin
    * Category Management
    * User Management
    * Notification Management
    * Item Management
    * Package Management

* CAS
    * ---
* Core-server
    * Customer service
    * Payment service
	
* Core-logic
    * Shopping cart repository
    * Feedback repository

* Selfcare
    * Registration
    * Login
    * Profile
    * Contact us
    * Menu

## Module Dependencies
* Web Selfcare
    * Core Server
    * Admin
    * CAS
* Admin
    * Core Logic
    * CAS
* Core Server
    * Core Logic

## Enhancements/Features
* Web Selfcare
    * User account creation
    * Log in
    * Email Verification
    * Profile Page
        * Update user    
        * Change password
        * View user details
    * Contact Us
    * Menu (Cart operations)
        * Add to cart
        * Remove from cart
        * Items cost generation
        * Item customization
        * Search menu items by search term together with category
* CAS
    * Obtained the user attributes to be used in admin module

* Admin
    * Item management
        * Added filters for search item by category and sub-category wise
        * Added creator and date for add item

    * Package management
        * Added creator and date for add package

    * User Management
        * Added a new status for the customer user as Non-Verified

    * Category Management
        * Category creation date and the creator added to the category information

    * Notification Management
        * View user posted comments
        * Approve or discard the comments to be shown in self-care

* Core Server
    * Following services added
        * Email service
        * Resend customer verification code
        * Send password change notification
        * Send verification success email
        * Purchase history service
        * Retrieve order history for a customer
        * Retrieve items of an order
        * Retrieve delivery and payment details of an order
        * Search order by placed date
        * Server side pagination supported
    * Following services updated
        * Customer service
            * Added customer email verification process
            * Email notification will send to the customer once the password has changed
            * Email notification will send to the customer once the account has verified
            * SMS notifications
            * New coupon code generates upon a successful order placement will be send to the customer via SMS

* Core Logic
    * Provide feasibility for database related functionalities
    * Shopping Cart Repository
    * Add new cart and add products into cart
    * Add delivery details for a cart
    * Add payment transaction details for a cart
    * Update cart,delivery,transaction details
    * Get purchase history for a user
    * Search orders by date
    * Feedback Repository
    * Search feedback by date range
    * Filter feedback by status
    * Select feedbacks for a specific user


## Areas to be tested
* Web Selfcare
    * User account creation
    * Log in
    * Profile 
    * Update user
    * Contact us form
    * Menu (Including Cart operations)
        * Add to cart
        * Remove from cart
        * Items cost generation
        * Item customization
* CAS
    * Integration with different themes
    * Integration with other modules
    * Login credential checking through database

* Admin
    * Item management
    * Package management
    * Category Management
    * User Management
    * Notification Management

* Core-server
    * Customer service
    * Item service
    * Feedback service
    * Packages service
    * Guest service
    * Coupon service
    * Category service
    * Sub-category service
    * Contact service
    * Payment service
    * Delivery service
    * Purchase history service

* Core Logic
    * Shopping cart repository
    * Feedback and ratings
    * Item repository methods
    
## Fixed Issues	

* Admin
    * Item Management
        * Fixed bug with exact item search by name
        * Added numberformatter for price input fields 
        * Added unit price for item
        * Fixed the position of the item image upload button
        * Fixed the search functionality data population consistency with accordance to the user and category search 
        * Fixed the usability issue had with search item by category and category wise
        * Fixed the button alignment issues as consistently

    * Package Management
        * Changed the package content dropdown list’s color
        * Fixed the alignment of the quantity spinner
        * Fixed the bug had with exact search of package by name
        * Re-ordered as recently added package comes first

## Limitation/ known issues
* Web selfcare
    * In Menu Category Images won’t load unless you logged into admin.
    * Registration Modal is not redirecting to the Email verification.
    * Sometimes purchase history searched data gives false pagination. 
* Admin
    * In notification management section Ratings part is not completed for correct functionality
In item view, category and sub-category dropdowns get stuck and get a previous record as a latency is occurring
Notes



