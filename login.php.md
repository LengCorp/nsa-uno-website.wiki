# login.php

## Interface
This is how it can look when you are on the "Logga in" tab and you are not logged in:
![print of the website login](http://i.imgur.com/mxznw3S.jpg)
And this is how it looks when you are logged in (as a user named 'kalle'):
![print of the website logout](http://i.imgur.com/exqGbBF.jpg)


## Purpose
The purpose of this view is to log you in or out of the website. This is required to make the rest of the website reachable. There has to be a user and a matching md5 hash in the database table called 'login' for you to be able to authenticate.

## Explanation
To check if the entered username and password is correct the website sends following SQL query:
```SQL
SELECT * FROM login WHERE username = '" . $username . "' AND password = '" . $password . "'
```
And if that query returns a row it means it was the correct information and you will be logged in. This will set a PHP session variable to true and you will be able to reach the other pages of the website.

If you click on the logout button the following coede will run:
```PHP
if (isset($_POST['logout'])) {
    session_destroy();
    header('Location: ' . $_SERVER['HTTP_REFERER']);
}
```