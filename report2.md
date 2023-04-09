# Project Wiki

This wiki provides an overview of the project's backend and frontend services.

## Backend Services:

### Overall Architecture:

The backend services are built using Node.js and Express.js, which are popular frameworks for building web applications. MySQL is used as the database management system to store and manage data.

### Database Table Design:

The database has eight tables that are designed to store different types of data, including user information, product data, carousel images, user comments, product categories, shopping cart information, seller information, and product settlement information. Each table is designed with specific fields to efficiently store and retrieve the relevant data.

### User Login Information:

To manage user login information, the session is used. The session helps to authenticate users and authorize their requests to access different parts of the application.

### Interface Design:

The application's interfaces are divided into two categories: front-end mall interfaces and back-end data management interfaces. The front-end interfaces are designed to be user-friendly and provide an enjoyable shopping experience, while the back-end interfaces are designed for data management and administration purposes.

## Frontend Services:

### Overall Architecture:

The frontend of the application is built using Vue.js and Element-UI, which are popular front-end frameworks for building Single Page Applications (SPA). For the desktop application, Electron.js is used to provide a native-like experience.

### Interface Data Request and Response:

Axios.js is used to make interface data requests, and request interception and response interception operations. It helps to streamline the process of making API calls and handling the returned data.

### Display of Interface Request Progress:

Nprogress.js is used to display the progress bar of the interface request, which helps users to know the status of the request and how long it might take to complete.

### Global Information Storage:

Vuex is used to store global information such as the shopping cart and user information. This helps to ensure that the application is scalable and that data is readily available when needed.

### Page Routing:

Vue-router is used to build page routing, which enables users to navigate between different pages of the application seamlessly.

### Project Compilation and Packaging:

Webpack is used for project compilation and packaging. Webpack helps to bundle all the required assets, including JavaScript, CSS, and images, into a single package that can be deployed to a server.

### Desktop Compilation:

Electron.js is used for desktop compilation. It enables the project to run outside of the browser, providing users with a native-like experience on their desktop devices.
