# Project Wiki

This wiki provides an overview of the project's backend and frontend services.

## Backend Services:

### Overall Architecture:
Node.js + Express.js is used to build the backend services. MySQL is used as the database.

### Database Table Design:
There are eight tables designed for the database. These include:
- User Information Table
- Product Data Table
- Carousel Table
- User Comment Table
- Product Category Table
- Shopping Cart Table
- Seller Information Table
- Product Settlement Table

### User Login Information:
Session is used to save the user login information, which helps in resolving the issue of failed interface request permission verification.

### Interface Design:
The interfaces are divided into two categories:
- Front-end mall interfaces
- Back-end data management interfaces

## Frontend Services:

### Overall Architecture:
Vue.js + Element-UI is used to build a Single Page Application (SPA). For desktop, Electron.js is used.

### Interface Data Request and Response:
Axios.js is used for interface data request, request interception, and response interception operations.

### Display of Interface Request Progress:
Nprogress.js is used to display the progress bar of the interface request, which is the blue progress bar at the top.

### Global Information Storage:
Vuex is used to store global information such as shopping cart and user information.

### Page Routing:
Vue-router is used to build page routing.

### Project Compilation and Packaging:
Webpack is used for project compilation and packaging.

### Desktop Compilation:
Electron.js is used for desktop compilation, which enables the project to run outside of the browser.
