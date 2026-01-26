- All HTTP messages fall into two types: request Messages and response messages
1. Request messages request an action from a web server
2. Response messages carry results of a request back to a client 
3. Both requests and response messages have the same basic message structure 

---
- Get request is, hey web server get this cat video (I Client) don't have it
- Post request is when you send data to a server or providing a payload to a server

---
### Start lines methods 
- GET, Get a document from the server, No message body 
- HEAD, Get just the headers for a document from the server, No message body 
- POST, Sent data to the server for processing, Yes message body 

---
### Status codes 
- 100-199(Defined Range 100-101) Informational
- 200-299(Defined Range 200-206) Successful 
- 300-399(Defined Range 300-305) Redirection 
- 400-499(Defined Range 400-415) Client Error 
- 500-599(Defined Range 500-505) Server error 

---
### Request Headers: User Agent
- This header can carry several pieces of information such as 
1. Browser name and version
2. Operating system Name and version
3. Default language
- This is how websites can collect certain general information about their surfers system
