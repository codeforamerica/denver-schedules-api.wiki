**Prerequisites**:
* [Twilio Account](https://www.twilio.com/try-twilio) (if using)

# Mac OS/Linus
* In terminal/bash `sudo vi /etc/launchd.conf`
* Add the variables listed below to the file 
* Run the following command to update and reboot your IDE
`grep -E "^setenv" /etc/launchd.conf | xargs -t -L 1 launchctl`

## Twilio
```
setenv TWILIO-SID [insert twilio sid here]
setenv TWILIO-TOKEN [insert twilio token here]
setenv TWILIO-NUMBER [insert twilio phone number here]
```

# Windows

* Edit the environment variables for your account (user or system)
* Add the variables listed below via **New**.
* Restart Visual Studio.

## Twilio
* **name**: TWILIO-SID  **value**: [insert twilio sid here]
* **name**: TWILIO-TOKEN  **value**: [insert twilio token here]
* **name**: TWILIO-NUMBER **value**: [insert twilio phone number here]

# Travis
Encrypt your environment variables and add them to your travis file:
```
travis encrypt MY_SECRET_ENV=super_secret --add env.matrix
```