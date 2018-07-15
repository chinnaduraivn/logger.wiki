# 1. Application will make use of your logger library to log messages to a destination (sink). 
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

