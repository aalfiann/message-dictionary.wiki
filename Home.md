Welcome to the message-dictionary wiki!

## Table of Contents
- [Get Started](#get-started)
- [Configuration](#configuration)
- [Method](#method)
- [Helper](#helper)
- [Limitation](#limitation)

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

## Configuration
Configuration is optional and default is using locale `en`.  
Example:  
```javascript
// Default config
var config = {
    locale: 'en',
    dirPath: './locales',
    namespace: 'app'
}
```
- `locale` is two letter of country language code. Default is `en`
- `dirPath` is the location file of message-dictionary. Default is `./locales`
- `namespace` is like a category or scope message to be used in your application. Default is `app`.

## Method
- [message.init()](#messageinit) - Load data from file into table `(Synchronous)`
- [message.reload(callback)](#messagereloadcallback) - Reload data from file to table
- [message.add(code,message,extend,callback)](#messageaddcodemessageextendcallback) - Add new message
- [message.update(code,message,extend,callback)](#messageupdatecodemessageextendcallback) - Update message
- [message.delete(code,callback)](#messagedeletecodecallback) - Delete message
- [message.drop(callback)](#messagedropcallback) - Drop all message
- [message.list()](#messagelist) - Get list message `(Synchronous)`
- [message.get(code)](#messagegetcode) - Get message by code `(Synchronous)`

### message.init()
This will load data from file into virtual table. This is work as synchronous, so if you have only one language, it's better just call this once on top of your script.  
Example:
```javascript
var message = MessageDictionary().init();
//...
```

### message.reload(callback)
This will reload data from file into virtual table. Actualy reload is already running automatically when the new data is added, updated or deleted. You are able to run this manually to make sure virtual table has been updated.  
Example:
```javascript
var message = MessageDictionary().init();

// you add new message
message.add('XX01','This is a new message','',function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});

// Actualy the message.list() is already reload automatically
// To make sure you can call
message.reload(function(err) {
  if(err) return console.log(err);
})
```

### message.add(code,message,extend,callback)
Add new message.  
- `code` {string} : ID of your message.
- `message` {string} : Your message.
- `extend` {object} : [optional] Add more data into message.
- `callback` : callback error and status.  
Example:
```javascript
message.add('XX012','This is your message',{user:'john doe'}, function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});
```

### message.update(code,message,extend,callback)
Update message.  
- `code` {string} : ID of your message.
- `message` {string} : Your message.
- `extend` {object} : [optional] Add more data into message.
- `callback` : callback error and status.  
Example:
```javascript
message.update('XX012','This is your updated message',{modified_by:'admin'}, function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});
```

### message.delete(code,callback)
Delete message.  
- `code` {string} : ID of your message.
- `callback` : callback error and status.  
Example:
```javascript
message.delete('XX012', function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});
```

### message.drop(callback)
This will delete all message in current locale and namespace only.  
- `callback` - [Optional] callback error.  
Example:
```javascript
message.drop(function(err) {
  if(err) return console.log(err)
})
```

### message.list()
Get list message in current locale and namespace only.  
Example:
```javascript
message.list();
```

### message.get(code)
Get message by code
- `code` - ID of message.  
Example:
```javascript
message.get('XX012');
```

## Helper
- [isCallable(fn)](#iscallablefn) - Determine if parameter is callable function
- [getFilename()](#getfilename) - Get full path of file message
- [writeStream(file,opt,data,callback)](#writestreamfileoptdatacallback) - Write file in stream
- [readStream(file,callback)](#readstreamfilecallback) - Read file in stream
- [promisify(fn)](#promisifyfn) - Make asynchronous process with Promise

### isCallable(fn)
Determine if parameter is callable function or not.
- `fn` : function  
Example:
```javascript
message.isCallable(callback)
// return boolean
```

### getFilename()
Get full path of file message.  
Example:
```javascript
message.getFilename();

// default will return
// /home/your/path/to/app/locales/app/en.js
```

### writeStream(file,opt,data,callback)
Write file in stream way.
- `file` {string} : File path.
- `opt` {object} : Flag write stream. Default is `{ flag:'w' }`.
- `data` {string} : Content to be write in file.
- `callback` : callback (error, status)  
Example:
```javascript
message.writeSream('./file/to/the/path.js',{flag:'w'},'your content', function(err, data) {
  if(err) return console.log(err);
  console.log(data);
});
```

### readStream(file,callback)
Read file in stream way.
- `file` {string} : File path.
- `callback` : callback (error, content)  
Example:
```javascript
message.readSream('./file/to/the/path.js', function(err, content) {
  if(err) return console.log(err);
  console.log(content);
});
```

### promisify(fn)
Make asynchoronous process with promise.
- `fn` : Function  
Example:  
```javascript
message.promisify(builder => {return builder}).then(msg => {
  msg.init();
  console.log(msg.get('XX012'));
});
```

## Limitation
- This library is using static file to store the data message. Currently not support to be use with any database engine.