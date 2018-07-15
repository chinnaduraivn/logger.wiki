## 1. Application will make use of your logger library to log messages to a destination (sink). 

### Message 

• has content which is of type string
• has a level associated with it 
• is directed to a destination (sink) 
• has namespace associated with it to identify the part of application that sent the message 

### Sink 

• This is the destination for a message (eg text file, database, console, etc) 
• Sink is tied to one or more message level 
• one or more message level can have the same sink
 
## 2. Logger library

• Accepts messages from application(s) 
• Routes messages to appropriate sink 
• Supports following message level: DEBUG, INFO, WARN, ERROR, FATAL 
• Enriches message with current timestamp while directing message to a sink 
• Requires configuration during setup 

## 3. Sending messages 

• Sink need not be mentioned while sending a message to the logger library. 
• A message level is tied to a sink. 
• You specify message content, level and namespace while sending a message 

## 4. Logger configuration (see sample below) 

• Specifies all the details required to use the logger library. Example: 
• time format 
• logging level 
• sink type 
• details required for sink (eg file location) depending on sink type 

## 5. Goals
 
• Design your logger library to allow users to provide their own implementation of sink 
• you must provide at least one implementation of sink 

## 6. Guidelines 

• You may consider logger configuration as a key, value pair 
• Use structures provided by the Java language of your choice. 
• Usage of any logging library as a part of implementation is prohibited

## 7. Sample configurations 

### Sample Config 1: 

text file as sink 
ts_format:ddmmyyyyM1M1mmss 
log_level :INFO 
sinktype :FILE 
filetocation rvar/logiapp/info. log
(optional)threadmodel :SINGLE
(optional)write_mode:SYNC 

### Sample Config 2:

database as sink 
ts_format:dd:mm:yyyy M111:mm: ss 
logteyel:E1111011 
sinktype:DB
Host:<IP address> 
disport:Ed:3 port> 
(optional)threadmodel :MULTI 
(optional)write_mode:ASYNC 

