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
* Add a new environment variable (user or system)
* Add the variables listed below to the file 

## Twilio
* **name**: TWILIO-SID **value**: [insert twilio sid here]
* **name**: TWILIO-TOKEN **value**: [insert twilio token here]
* **name**: TWILIO-NUMBER **value**: [insert twilio phone number here]

* Edit the environment variables for your account (user or system)
* Add the variables listed below via **New**.

## Twilio
* **name**: TWILIO-SID  **value**: [insert twilio sid here]
* **name**: TWILIO-TOKEN  **value**: [insert twilio token here]
* **name**: TWILIO-NUMBER **value**: [insert twilio phone number here]