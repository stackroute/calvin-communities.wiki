## Community Life cycle events
Below are the events, which are published for community life cycle event and their data at the time of publishing

### Event Type: 'newmemberadded'
Sample JSON: 

     {
	"domain":"wipro",
        "username":"roshininasar",
        "role":"mentor"
	"event":"newmemberadded",
	"body":1
     }

### Event Type:'newinvite'
Sample JSON:

     {
        "domain": "wipro", 
        "event": "newinvite", 
        "body": 2 
     }

### Event Type:'newrequests'
Sample JSON:

     {
	 "domain": "wipro", 
	 "event": "newrequests", 
	 "body":1
     }

### Event Type:'newtooladded'
Sample JSON:

     {
	 "domain":"balajir",
	 "event":"newtooladded",
	 "body":3
     }

### Event Type:'removemember'
Sample JSON:

     {   
         "domain":"wipro",
         "username":"roshininasar",
         "role":"mentor"
	 "domain":"wipro",
	 "event":"removemember",
	 "body":1
     }

### Event Type:'removetool'
Sample JSON:

     {
	  "domain":"balaji",
	   "event":"removetool",
	   "body":1
     }

### Event Type:'rejectinvite'
Sample JSON:

    {
        "domain": "wipro", 
        "event": "rejectinvite", 
        "body": 2 
     }

### Event Type:'rejectrequests'
Sample JSON:

     {
        "domain": "wipro", 
        "event": "rejectrequests", 
        "body": 1 
     }
