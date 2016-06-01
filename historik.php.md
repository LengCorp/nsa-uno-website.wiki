# historik.php

## Interface
This is how it can look when you are on the "Historik" tab and you are logged in:
![print of the website history](http://i.imgur.com/0lsGByS.jpg)

If you are not logged in you will be redirected to the [login.php](https://github.com/LengCorp/nsa-uno-website/wiki/login.php) page instead with this call:
```PHP
$_SESSION['loginReferer'] = $page;
header('Location: login.php');
```

## Purpose
The purpose of this view is to show you the alarm's last 15 statuses. This can be useful to show you when previous events occured if you had not recorded it. It will also color each TRIGGER event red so they stand out from the rest.

## Explanation
When you enter the view this PHP function will be called:

```PHP
databaseSelect("history");
```

And what it does is that it will get the 15 most recent events using this SQL query:
```SQL
SELECT time, eventtype.type FROM event JOIN eventtype ON event.type = eventtype.id ORDER BY event.id DESC LIMIT 15
```

And that will return the time, type(in text format rather than number) and id then save them in an array and lastly print them out in a table.

The id value of the most recent one is saved into a session variable for comparing with the database when looking for new events. But this comparing is only happening in the [index.php](https://github.com/LengCorp/nsa-uno-website/wiki/index.php) part of the project.