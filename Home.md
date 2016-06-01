# nsa-uno-website wiki!

## Introduction
nsa-uno-website is the repository for the website for the NSA UNO project.
You need to have javascript enabled to use this project.

***Setup***

To build the project you will need to have a database called "nsa-uno-db" set up with the following tables:

* event with the columns: id, time, type
* eventtype with the columns: id, type
* login with the columns: id, username, password

You will also need to have a server with PHP.


***Here is how the website looks like when you are logged in and monitoring your alarm:***

![print of the website home](http://i.imgur.com/qqmkSxO.jpg)

## User views
The website has 3 user views:

* [index.php](https://github.com/LengCorp/nsa-uno-website/wiki/index.php) - The front website where you can monitor your alarm, the picture you can see above.
* [historik.php](https://github.com/LengCorp/nsa-uno-website/wiki/historik.php) - History site where you can find last 15 events.
* [login.php](https://github.com/LengCorp/nsa-uno-website/wiki/login.php) - The login site, this is where you enter username and password. You have to be logged in to use the rest of the views.

Part of other files will be shown under each of the links above.

## Languages
The website is built using:
* Bootstrap, for the design.
* jQuery, to make Ajax calls and change in the DOM (button for example).
* PHP, to send SQL queries and process the information recieved.