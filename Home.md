This is a basic shopping app built using MERN stack.
Made use of React-redux for state management

PROBLEM STATEMENT:
 1. Header
- Should be visible on all pages.
- Must have Home and Login buttons and a Search Bar. User should be able to search by product name
- Login button should not be visible once user logs in. Instead it should show Cart, Orders and Logout buttons
- Cart button should navigate to Cart page.
- Orders button should navigate to Orders page.
- When user clicks Logout the header should go back to its previous state, and also all orders or cart data recorded for the user should be deleted

2. User login
- Login page must have username and password fields and a Login button. After successful login user must be directed to products listing page.
- Username and password fields must have validations(length for password plus mandatory field for validation for both username and password). Also, an error must be displayed if user enters wrong credentials.

3. Product listing
- This should be the home page. Display products 10 at a time. Display a 'load more' button to load 10 more products. If all products are fetched remove the 'load more' button(you may or may not display a message saying all products are fetched).
- The prodcuts listing should show 2-3 basic details about the product. If the user is logged in then display an 'Add to cart' button for each product on the products listing page.
- When user clicks on 'Add to cart' the product must get added to the cart.
- If a product is added to cart then the add to cart button should be disabled.

4. Cart
- Display all the products in cart, show quantity and cost for each product. If cart is empty then show a message saying cart is empty.
- The cart data must be retained even if user switches between cart page and other pages
- Each product in the cart should have a button to remove the product from the cart, and + and - buttons to increase/decrease quantity. Min quantity should be 1.
- Display a section at the right side of the page which shows the order Summary:
	- Each product, and quantity and total amount of that product
	- Total amount of the order of the entire cart
- Display a checkout button. On clicking the checkout button the cart should become empty and a success message should be displayed on the screen. The order should be recorded wherever all your app data is being stored.

5. Orders
- Display all orders for the logged in user


Added a backend server which stores data of items available , user credentials and previous orders of user

