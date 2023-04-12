# CSI4900 Honor Project: Building a Node.js and Vue.js Based E-Mall Application
# Professor
- Stéphane Some

# Group Members
- Wei Liu (Student Number: 300005620)
- Ruo Yan Xu (Student Number: 300128046)

## Abstract

This report describes the development of an e-mall application using Node.js, Express.js, and Vue.js, with a MySQL database. The application consists of a front-end e-mall store and a back-end data management interface. The front-end was built using Vue.js and Element-UI, while the back-end was built using Node.js and Express.js.

The project aimed to create a robust and scalable e-mall application with key features such as session management, API interfaces, and global information storage. The application is designed to be a single-page application (SPA) and can be compiled for desktop application development using Electron.js.

## Introduction

The objective of this project was to develop an e-mall application using Node.js, Express.js, and Vue.js, with a MySQL database. The development team consisted of Wei Liu and Ruoyan Xu, under the guidance of Professor Stéphane Some. The project aimed to create an e-mall application with a robust and scalable architecture that would be easy to maintain and extend.

## Operation method

1. Go to web-client, open package.json with notepad and set "server": "cd. /web-server && npm run dev" to "server": "cd ... /SERVER && npm run dev".

2. Go to web-server, open config.js with notepad, and change the database account password to the current one on your computer.

3. Open the database command line MysQL 8.0 Command LineClient, enter the password of your database and enter:

* show databases;
* ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
* FLUSH PRIVILEGES;
* SELECT user,host,plugin from mysql.user;
* use mall;
* set character_set_client = utf8;
* set character_set_server= utf8;

4. Without closing the command line, go to the web-server folder, open the properties of web shop.sql, click on security, copy your object name, then open the command line and type SOURCE the path you copied; (change the \ inside the path you copied to /).

5. Go to the web-server\src directory and run the following command from the command line.
* npm install nodemon --save-dev
* npm install -g nodemon
* npm run dev

6. Go to web-client and start the command line, npm start

The site is running successfully!

## Methodology

### Back-end Services

The back-end services were built using Node.js and Express.js, and the database used was MySQL. The following services were implemented:

1. Database table design:
   Eight tables were designed, including user information table, product data table, carousel table, user review table, product category table, shopping cart table, administrator information table (i.e., seller table), and product settlement table.

2. Session management:
   Session management was used to save user login information and solve the problem of failed API request authentication.

3. API interface:
   The API interface was divided into two parts, including the front-end e-mall store interface and the back-end data management interface.

### Front-end Services

The front-end services were built using Vue.js, Element-UI, and Electron.js for desktop application development. The following services were implemented:

1. API data requests:
   Axios.js was used to make API data requests and perform request and response interception operations.

2. Progress bar display:
   NProgress.js was used to display the progress bar during API requests, which appears as a blue bar at the top of the page.

3. Global information storage:
   Vuex was used to store global information, including shopping cart and user information.

4. Page routing:
   Vue-router was used to build the page routing for the application.

5. Project compilation and packaging:
   Webpack was used to compile and package the project for deployment.

6. Desktop application development:
   Electron.js was used to compile the application for desktop application development, allowing the project to run outside of a web browser.

## Results

The e-mall application was successfully developed and tested. The application consists of a front-end e-mall store and a back-end data management interface. The front-end was built using Vue.js and Element-UI, while the back-end was built using Node.js and Express.js. The project successfully implemented API data requests, session management, progress bar display, global information storage, page routing, and desktop application development.

## Conclusion

In conclusion, this project successfully developed an e-mall application using Node.js, Express.js, and Vue.js, with a MySQL database. The application is designed to be a robust and scalable SPA with key features such as session management, API interfaces, and global information storage. The project was successfully completed by Wei Liu and Ruoyan Xu, under the guidance of Professor Stéphane Some. The application can be compiled for desktop application development using Electron.js and is ready for deployment.
