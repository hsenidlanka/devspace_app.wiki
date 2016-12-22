![hSenid Software International](https://cloud.githubusercontent.com/assets/6917716/21002828/cd60ccc6-bd4d-11e6-8ff9-9dfddc49e42d.jpg  "hSenid Software International")

# PizzaShefu QA Release Note

### GIT Location
	
Branch : master
Tag : 1.0.3

To clone the project and checkout the tag, use the following commands
`$ git clone https://github.com/hsenidlanka/devspace_app.git`
`$ git checkout 1.0.3`

### How to Apply The Patch	
* 

### Modules Affected
* 

### Module Dependencies
* **Web Selfcare**
	* Core Server
	* Admin
	* CAS
* **Admin**
	* Core Logic
	* CAS
* **Core Server**
	* Core Logic
	
### Enhancements/Features
* **Web Selfcare**
	* User account creation
	* Log in
	* Update user
	* Contact Us 
	* Menu (Cart operations)
		* Add to cart
		* Remove from cart
		* Items cost generation
		* Item customization

* **CAS**
	* Override default theme and UI of CAS Server
	* Recreation of PropertyFileConfigurer.xml and replacing default one
	* Override and re-pack with changed views 
	* Authenticating login to Admin module
		* Through ssl configuration and database

* **Admin**
	* Item management 
		* View item, Add, Update and Delete item 
		* Populating category types and loading sub-category accordingly
		* Data retrieving and displaying in edit item
	* Package management
		* View, Add, Update and Delete package 
		* Auto generating package content
		* Automating data capture in javascript for content creation
		* Fetching and populating category, size, price in creating package content
		* Data retrieving and displaying in edit package

	* User Management
		* Add a user separately as a customer or a staff member
		* View the Active customers and staff members details in tabular format
		* Search customer and staff members based on username
		* Filter customers based on their registered time period and the home city
		* Filter staff members based on the designation, department and branch
		* Edit and Block Active customer and staff details
		* View the Blocked customers and staff members details in tabular format
		* Filter Blocked customers based on their home city
		* Filter Blocked staff members based on the designation, department and branch
		* View the full details of each Blocked customer or a staff member
		* Unblock a blocked customer or a staff member

	* Category Management
		* Add a new category or sub-categories to an existing category
		* View, Edit and Delete existing categories
		* View, Edit and Delete existing sub-categories for a given category
		* Search a category based on category name
		* Search a subcategory based on its subcategory name
	* CAS Integration
	* Logout from Admin

* **Core Server**
	* Provides a REST API for following services
		* Customer service
			* Customer registration, login, view profile.
		* Item service
			* Retrieve food items with some filtering.
		* Feedback service
			* Add a feedback for a food item.
		* Packages service
			* Retrieve available packages.
		* Guest service
			* Store guest records using the mobile no.
		* Coupon service
			* Check coupon validity, applying a coupon and change the status once applied.
			* Generate new coupon upon a successful checkout.
		* Category service
			* Retrieve available categories.
		* Sub-category service
			* Retrieve available sub-categories.
		* Contact service
			* Send customer queries.
		* Payment service
			* Manage payments using external payment gateway.
		* Delivery service
			* Process delivery data.
	* Mobile payments
		* Process mobile payments using DevSpace.
	* SMS notifications
		* Sends sms notifications to the customers upon a successful payment.

* **Core Logic**
	* Provide feasibility for database related functionalities
		* User Repository
			* Customer login,registration.
			* Update profile .
			* Login verification for both customer and admin users.
			* Activation and blocking of the users.
			* Filter user details by given constraints.
		* Category Repository
			* Add new categories and subcategories.
			* Update and delete specified categories and subcategories.
			* Retrieve All item details of a specified category.
			* Retrieve all subcategories of a given category.
		* Item Repository
			* Add ,delete and update item details.
			* Update sizes and prices of an item.
			* Retrieve top rated items of a given category.
			* Retrieve top rated items from all categories.
		* Contact Us Repository
			* Add contact us query.
			* Filter contact us queries by date or type.
			* Package Repository
			* Add,delete,update new packages.
			* Update and delete content of a package.
		* Shopping Cart Repository
			* Generate new cart.
			* Add products to cart.
			* Retrieve cart count for registered users and guest users.

### Areas to be tested
* **Web Selfcare**
	* User account creation
	* Log in
	* Update user
	* Contact us form
	* Menu (Including Cart operations)
	* Add to cart
	* Remove from cart
	* Items cost generation
	* Item customization

* **CAS**
	* Integration with different themes
	* Integration with other modules
	* Login credential checking through database

* **Admin**
	* Item management
	* Package management
	* Category Management
	* User Management
	* Login through CAS

* **Core-server**
All the methods in the following service classes should be tested.
	* Customer service
	* Item service
	* Feedback service
	*Packages service
	* Guest service
	* Coupon service
	* Category service
	* Sub-category service
	* Contact service
	* Payment service
	* Delivery service

* **Core Logic**
	* Shopping cart repository
	* Delivery repository methods
	* Feedback and ratings
 
### Fixed Issues

----------------------
### Limitation/ known issues
		* Web selfcare
			* In Menu Category Images won’t load unless you logged into admin.
### Notes
----------------------