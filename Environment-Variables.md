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
