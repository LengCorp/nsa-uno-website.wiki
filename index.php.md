# index.php

## Interface
This is how it can look when you are on the "Hem" tab and you are logged in:
![print of the website home](http://i.imgur.com/qqmkSxO.jpg)

## Purpose
The purpose of this view is to show you the alarm's current status and let to change it to ON or OFF. It is here you will be noted if the alarm has been triggered and if it has, it will be shown like this: 
![print of the website with alarm triggered](http://i.imgur.com/Z7NOP71.jpg)

As you notice the background is now red and the button changed to "Stäng av (alarmet har gått!)" which if you click on it will change the alarm status to OFF. Means that you've seen the trigger and decided to turn it off.

## Codes
When you enter this view this PHP function will be called:

```PHP
databaseSelect("index");
```

And what it does is that it will get the most recent event using this SQL query:
```SQL
SELECT time, eventtype.type, event.id FROM event JOIN eventtype ON event.type = eventtype.id ORDER BY event.id DESC LIMIT 1
```

and that will return the time, type(in text format rather than number) and id then take action according to what type of event it is:
 * OFF - make the background white and the button into "Starta" which would start the alarm.
 * ON - make the background white and the button into "Stäng av" which would turn off the alarm.
 * TRIGGER - make the background **red** and the button into "Stäng av (alarment har gått!)" which would turn off the alarm.

The id value is saved into a session variable for comparing with the database when looking for new events.


```C
int alarm_triggered()
```

```C
void alarm_reset()
```
## Functions
### alarm_start
`alarm_start(const int pin)` binds the pin `const int pin` to the alarm unit, which is the pin used to check if the magnet sensor has been triggered. It actually binds a RISING-interrupt to that pin (our magnet sensor returns HIGH when their is no magnet field), which means the alarm is only triggered when it goes from closed to open.

### alarm_reset()
resets the alarm to an unbroken state. alarm_triggered will always be true if this function is not called in between.

### alarm_triggered()
returns 1 if the magnet field has been broken since the last time `void alarm_reset()` has been called.
Otherwise it returns 0.

## Usage
You start by calling alarm_start, then you can check if the alarm has been triggered using alarm_triggered(), and when it has you should reset it through alarm_reset.

Here is an example:
```C
void setup()
{
  alarm_start(3); // binds pin 3 to the alarm
}

void loop()
{
  if(alarm_triggered()){ //checks if the alarm was triggered
    Serial.println("alarm was triggered");
    alarm_reset(); // resets the alarm
  }
  delay(1000); // delay one second
}
```