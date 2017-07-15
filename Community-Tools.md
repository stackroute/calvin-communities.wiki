# Community Tools

## APIS

| METHOD | API                                              | Desc                                     |
|:--------------------------------------------|:--------------------------------------------|:-----------------------------------------------------------------------|
| GET | /communitytools/**:domainname**/tools    |GET all tools and their actions and activity events for a given domain |
| GET | /communitytools/**:domainname**/tools/**:toolid**    | GET all actions and activity events for a given tool of a domain|                       
| POST | /communitytools/**:domainname**/tools   | POST tools, actions and activity events for a particular domain|
| PATCH |/communitytools/**:domainname**/tools/**:toolid**   | ADD actions for a given tool of a domain|                                                               
| DELETE |/communitytools/**:domainname**/tools/**:toolid**    | DELETE a tool from a domain   |   
| DELETE |/communitytools/**:domainname**/tools/**:toolid**/action/:**name**    | DELETE action of a tool from a domain   |  
                               
       


## 1.GET all tools and their actions and activity events for a given domain
## URI
    HTTP GET /api/v1/communitytools/:domainname/tools

## URI Params
  ### Required:
      domainname[text]

## Data Params
      None

## Success Response

  ##### Code : 200

   ##### Content : 
    "domain": "writer.community",
    "tools": [
        {
            "toolid": "forum",
            "actions": [
                "Likemessage",
                "edit",
                "postmesage",
                "read",
                "share"
            ],
            "activityevents": [
                "like",
                "newannouncement",
                "remove"
            ],
            "createdon": "2017-06-20T17:54:16.812Z",
            "updatedon": "2017-06-20T17:54:34.257Z",
            "toolname": "sermotool",
            "purpose": "this tool is for techincal",
            "avatar": "abc.jpg"
        },
        {
            "toolid": "quora",
            "actions": [
                "postmesage",
                "read"
            ],
            "activityevents": [
                "newannouncement",
                "remove"
            ],
            "createdon": "2017-06-20T17:54:16.812Z",
            "updatedon": "2017-06-20T17:54:16.812Z",
            "toolname": "sermotool",
            "purpose": "this tool is for techincal",
            "avatar": "abc.jpg"
        }
    ]
    }

## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 2.GET all actions and activity events for a given tool of a domain
## URI
    HTTP GET /api/v1/communitytools/:domainname/tools/:toolid

## URI Params
  ## Required:
      domainname[text]
      toolid[text]

## Data Params
      None

## Success Response:

##### Code : 200

##### Content : {

    {
    "domain": "writer.community",
    "toolid": "forum",
    "data": [
        {
            "actions": [
                "edit",
                "likemessage",
                "postmesage",
                "read",
                "share"
            ],
            "activityevents": [
                "like",
                "newannouncement",
                "remove"
            ],
            "toolname": "sermotool",
            "purpose": "this tool is for techincal",
            "avatar": "abc.jpg"
        }
    ]
    }
## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 3. POST tools, actions and activity events for a particular domain
## URI
    HTTP POST /api/v1/communitytools/:domainname/tools



## URI Params
  ## Required:
      domainname[text]

## Data Params
      [
        {
    "toolId": "sermo",
    "actions": ["postmesage", "read", "Likemessage", "edit", "share"],
    "activityEvents": ["newannouncement", "like", "remove"],
    "toolname" : "sermotool",
    "avatar" : "abc.jpg",
    "purpose" : "this tool is for the purpose technical
     }
     ]

## Success Response:
##### Code : 201

##### Content  : {message:'tool created'}

## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Tool exists!!'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}


## 4. UPDATE actions and activity events for a given tool of a domain
## URI
    HTTP PATCH /api/v1/communitytools/:domainname/tools/:toolid


## URI Params
  ## Required:
      domainname[text]
      toolid[text]

## Data Params
      {        
     "action":"actionname",
     "events":"eventname"
    }
## Success Response:
##### Code : 202

##### Content   : {message:'Tool modified'}

## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Please enter a valid domain and tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}



## 5. DELETE a tool from a domain
## URI
    HTTP DELETE  /api/v1/communitytools/:domainname/tools/:toolid


## URI Params
  ## Required:
      domainname[text]
      toolid[text]

## Data Params
     None

## Success Response:
##### Code : 200

##### Content  : {message:'deleted'}

## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 6. DELETE action of a tool from a domain
## URI
    HTTP DELETE  /api/v1/communitytools/:domainname/tools/:toolid/action/:name


## URI Params
  ## Required:
      domainname[text]
      toolid[text]
      name[text]

## Data Params
     None

## Success Response:
##### Code : 200

##### Content  : {message:'action deleted'}

## Error Response
        Code :  400 Bad Request
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code :  400 Bad Request
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}