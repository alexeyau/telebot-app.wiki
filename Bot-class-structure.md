### Bot class needs:
- connection to storage
- settings
- content data
- api methods (start, stop, play, etc)
- events methods (onSend, onBeforeSend)

### To do:
- inject connection to storage (setLastId(n), getLastId())
- inject telegram api methods (getMessages, sendMessage)
- static settings object with fields list to be set in react interface