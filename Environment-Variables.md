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
 * For postgres use `Npgsql`
* GEOSPATIAL-CONNECTION-STRING
 * For postgres use `Server=localhost;Port=5432;User Id=denver_schedules;Password=denver_schedules;Database=denver_schedules_development;`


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