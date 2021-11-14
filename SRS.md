# Software Requirements Specification for E-commerce Website

## Prepared By- 
1. Talvia Tasnim Prante - 1711206042


## 1.3 Intended Use

This project is a prototype for Online E-commerce Website and it is not restricted to a certain premise. This has been implemented under the guidance of a university professor. This project is useful for any age of users.


## Prepared By-
2. Md Faisal - 1821725042

## 1.4 Product Scope

We have designed a web application called "The Alpha Store" online Platform for the consumers to sell particular products via the internet. The web application will run on a central server with each user having a remote user interface through a web browser to interact with it. The prime objective of the web application is to give service to the consumer without hassle with great trust.

The web application will allow users to create a secure account to become a customer and profile management facility where customers can reset the password, update the shipping address. There will be an admin who can manage the whole site according to the requirements. 

The web application provides the customer to search, browse, select and add products according to choice. There will be a shopping cart where the customer can add, update, remove multiple categories of products. The checkout page will help the user to pay online through the payment gateway with the popular E-wallets.

The seller can manage his profile and offer different items that will appear according to the latest update on the home page. There will be a feedback mechanism where customers can give reviews on the specific products as well as the sellers. The system will not provide any kind of promotional code for the customers.

## 2.1 User Classes and Characteristics

Typically, the user can be anyone who has access to the internet and web browser. Here, the primary-class user called Admin will have overall control of the site. The Admin permit access functionally likes, adding new users, resetting the password, updating and deleting the products. The secondary user class might be one or more that will get permission from the primary user for specific tasks. The customers are specific users those access for taking the services.

## 2.2 User Needs
The user should be familiar with the Internet and know-how to access and browse with devices and accessories. The user must know about the basic concepts likes, Shopping cart, Checking out, Transaction, and how to access the web. Here, We have assumed that the users are known to buy the products online


## 3. Requirements
## 3.1 Functional Requirements 

### Feature #1 - Login

**Card-**

As a user, user can login in to the website using an valid email address, entering name and a password.
Confirmation

**Acceptance Criterion 1 (success):**

Given that the email was valid and the password was strong, user will be able to login into the website. 

**Acceptance Criterion 2 (Failure):**

Given that the email is not valid, user will not be able to login into the website.

### Feature #2 - Logout

**Card-**

As a user, after shopping the user will be able to logout, even after logout, all the history of the user will be stored.

**Acceptance Criterion 1 (success):**

Given that the logout button is working, the user will be able to logout.

**Acceptance Criterion 2 (Failure):**

Given that the logout button is not working or there is some technical issues, user will not be able to logout.

### Feature #3 – Add to Cart

**Card-**

As a user, user will be able to view products on the website and add desired products in the cart for shopping.

**Acceptance Criterion 1 (success):**

Given that the add to cart button is working properly, user will be able to add products on the carts and view the products on the cart.

**Acceptance Criterion 2 (Failure):**

Given that the add to cart is not working properly or there are some technical difficulties, customer will not be able to add products in the cart.

### Feature #4 – Checkout Page

**Card-**

As a user, after adding products to the cart, user will be able to go to the checkout page, where all the shopped product will be listed.


**Acceptance Criterion 1 (success):**

Given that the checkout button is working properly, user will be able to see the checkout page properly. 

**Acceptance Criterion 2 (Failure):**

Given that the checkout button is not working or there is some technical difficulties, user will not be able to checkout.

### Feature #5 – Adding Product Images 

**Card-**

As an admin, admin will be able to upload available product images in the website.

**Acceptance Criterion 1 (success):**

Given that the website is working properly, admin panel will be able to upload/update new images of the product on the website.

**Acceptance Criterion 2 (Failure):**

Given that, the website is not working properly, there is some bugs in the code, admin panel will not be able to upload images of the products.

### Feature #6- Calculation Total Orders

**Card-**

As a user, user will be able to see the total orders or total amount of money user needs to pay and also the products user has purchased.

**Acceptance Criterion 1 (success):**

Given that the website is bug free and is working properly, user will be able to see the total amount of money and total purchase history.

**Acceptance Criterion 2 (Failure):**

Given that, the website is not working properly or there is some network issue, user will not be able the total order history.


### Feature #7 – Customers Address/Shipping Information

**Card-**

As a user, user needs to put their address, phone number etc to make purchases.

**Acceptance Criterion 1 (success):**

Given that the site is working properly, user will be able to put the name, address etc in the site for the shipping information.

**Acceptance Criterion 2 (Failure):**

Given that the site is not working properly, user will be able to put the information in the shipping information but the information will not be saved.

### Feature #8 – Search Bar

**Card-**
As a user, user will be able to search for the desired products in the search bar.

**Acceptance Criterion 1 (success):**

Given that the search bar button is working properly, user/customer will be able to see related products he/she searched for.


**Acceptance Criterion 2 (Failure):**

Given that, the search bar button is not working properly, user might not see any related products.

### Feature #9 – Update Cart
**Card-**

As a user, user will be able to able to go the checkout page after finishing shopping, also user can go back and update the cart and order more products.

**Acceptance Criterion 1 (success):**

Given that the buttons are working properly, user will be able to update the cart.

**Acceptance Criterion 2 (Failure):**

Given that the buttons are not working properly or there is some network issues, user might not be able to update cart.


### Feature #10 – Seller Information

**Card-**

As a user, user will be bale to see from where the products are coming from. A detailed seller information will be provided.

**Acceptance Criterion 1 (success):**

Given that the seller is registered to the website, users/customers will be able to see those information.

**Acceptance Criterion 2 (Failure):**

Given that the seller did not register to the website or there is some network issues, the customers/users will not be able to see those information.


## 3.2 Non Functional Requirements

### 1. Security

Security comes with utmost importance if the site is dealing with monetary transactions, users’ financial and sensitive data. Using an SSL certificate and data privacy policy will create trust among the users for the website and convert the customers into brand advocates. 

### 2. Performance

For increasing the traffic on the website, admins have to give special attention to the performance. The focus should be on loading the e-commerce store as fast as possible regardless of the number of integrations and traffic on the website.
