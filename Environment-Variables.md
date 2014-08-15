**Prerequisites**:
* [Twilio Account](https://www.twilio.com/try-twilio) (if using)
* [Mandrill Account](https://mandrill.com/signup/)
* Database

# Environment variables

## Send Reminders
* ADMIN_USERNAME
* ADMIN_PASSWORD

## Twilio
* TWILIO_SID
* TWILIO_TOKEN
* TWILIO_NUMBER

## Mandrill
* MANDRILL_API_KEY
* MANDRILL_FROM_EMAIL

## Database
* GEOSPATIAL_PROVIDER_NAME 
 * For postgres use `Npgsql`
* GEOSPATIAL_CONNECTION_STRING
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