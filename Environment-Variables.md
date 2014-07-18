**Prerequisites**:
* [Twilio Account](https://www.twilio.com/try-twilio) (if using)
* Database

# Environment variables

## Twilio
* TWILIO-SID
* TWILIO-TOKEN
* TWILIO-NUMBER

## Database
* GEOSPATIAL-PROVIDER-NAME
* GEOSPATIAL-CONNECTION-STRING

# Mac OS/Linus
* In terminal/bash `sudo vi /etc/launchd.conf`
* For each variable, add this line: `setenv [key] [value]`
* Run the following command to update and reboot your IDE
`grep -E "^setenv" /etc/launchd.conf | xargs -t -L 1 launchctl`

# Windows

* Edit the environment variables for your account (user or system)
* Add each variable via **New**.
* Restart Visual Studio.

# Travis
Encrypt your environment variables and add them to your travis file:
```
travis encrypt [key]=[value] --add env.matrix
```

# Heroku
```
heroku config:set [key]=[value]
```