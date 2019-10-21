Welcome to the message-dictionary wiki!

## Table of Contents
- [Get Started](#get-started)
- [Method](#)
- 

### Get Started
```javascript
const MessageDictionary = require('message-dictionary');

var message = new MessageDictionary().init();

// or with config
var config = {
    locale: 'en',
    dirPath: './locales',
    namespace: 'app'
}
var message = new MessageDictionary(config).init();

// Get list
message.list();

// Get message
message.get('CODE');
```

If this is your first time of using message-dictionary, then you have to create message data first
```javascript
// Add message
message.add('XX01','This is a new message','',function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});

// Update message
message.update('XX01','This is a updated message','',function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});

// Delete message
message.delete('XX01',function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});

// Drop all message
message.drop(function(err) {
  if(err) return console.log(err);
})
```