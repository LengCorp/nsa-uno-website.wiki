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
The purpose of this view is to show you the alarm's last 15 statuses. This can be useful to show you when older things happen if you had forgot. It will also color each TRIGGER event red so they stand out from the rest.

## Explanation
When you enter the view this PHP function will be called:

```PHP
databaseSelect("index");
```

And what it does is that it will get the most recent event using this SQL query:
```SQL
SELECT time, eventtype.type, event.id FROM event JOIN eventtype ON event.type = eventtype.id ORDER BY event.id DESC LIMIT 1
```

And that will return the time, type(in text format rather than number) and id then take action according to what type of event it is:
 * OFF - make the background white and the button into "Starta" which would start the alarm.
 * ON - make the background white and the button into "Stäng av" which would turn off the alarm.
 * TRIGGER - make the background **red** and the button into "Stäng av (alarment har gått!)" which would turn off the alarm.

The id value is saved into a session variable for comparing with the database when looking for new events.
To check for new data we use this value and the ajax call:
```JS
setInterval(function(){
    $.ajax({
        url: "resources/include/checkdata.php",
        context: document.body,
        success: function(data){
            if (data == "true"){
                location.reload();
            }
        }
    });
}, 2000);
```
If this returns true it is time to update the view with the correct information.