# Memberrequests

### APIs
|Method| API                                                | Desc                                                         
|:------------------|:---------------------------------------------------|----------------------------------------------------------------------|
|GET| /memberrequests/:domain                     | Get all invites and join requests of specified community          |
|POST| /memberrequests/:domain                     | Register invite or join request for a specified community                  |
|PATCH| /memberrequests/:domain/person/:person             | Update the status and member when the type is request         |
|PATCH| /memberrequests/:domain/person/:person             | Update the status when the type is invite                     |
|DELETE| /memberrequests/:domain/person/:person             | Delete the person if he rejected the request or invite        |


## 1.Get all invite or request lists of particular domain

## URI
    HTTP GET /memberrequests/:domain

## URI Params
  #### Required:
         domain[text]

## Data Params
    None

## Success Response:
  #### Code    : 200
  #### Content : 
        [{
        "domain"    : "ge",
        "person"    : "harry@gmail.com"
        "createdon" : "2017-06-21T05:03:52.449Z",
        "role"      : "moderator",
        "invitedBy"    : "sandy",
        "status"    : "accepted",
        "type"      : "invite",
        "updatedon" : "2017-06-21T05:10:53.556Z"
       }, {
        "domain"    : "ge",
        "person"    : "jhon@gmail.com"
        "createdon" : "2017-06-21T05:03:52.449Z",
        "role"      : "moderator",
        "invitedBy"    : "sandy",
        "status"    : "accepted",
        "type"      : "invite",
        "updatedon" : "2017-06-21T05:10:53.556Z"
       }] 

## Error Response
    Code    : 404 NOT FOUND
    Content : {error: 'please enter valid name!!'}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' } 
         
## 2.Add the data when requests or invite occured

## URI
    HTTP POST /memberrequests/:domain

## URI Params
    /:domain

## Data Params
  #### Content : 
        {
           
            "personrole": [{
                           "email": "person@email.com",
                           "role": "moderator"
                           },
                           {
                           "email": "man@email.com",
                           "role": "admin"
                            }],
            "invitedBy": "sandy",
            "status": "invitesent",
            "type"  : "invite"
         }       

## Success Response:
    Code    : 200
    Content : { message : Inserted } 
 
## Error Response
    Code    : 404 NOT FOUND
    Content : {error: 'Please enter valid values!!'}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' } 

## 3.Update the status and member when the type is request

## URI
    HTTP PATCH /memberrequests/:domain/person/:person

## URI Params
  #### Required:
          domain[text]/person/:person[text]

## Data Params
  #### Content : 
        {
         "status": "approved",
         "invitedBy": "sandy",
         "role"  : "admin"
        } 

## Success Response:
    Code    : 200
    Content : {message : "Updated" }  

## Error Response
    Code    : 404 NOT Modified
    Content : {error: 'Not updated due to invalid values'}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' }

## 4. Update the status when the type is invite

## URI
    HTTP PATCH /memberrequests/:domain/person/:person

## URI Params
  #### Required:
      domain[text]/person/:person[text]

## Data Params
  #### Content : 
         {
          "status": "accepted",
         } 

## Success Response:
    Code : 200
    Content : {message : "Updated" }  

## Error Response
    Code : 404 NOT Modified
    Content : {error: 'Not updated due to invalid values'}
      OR
    Code : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' }

## 5. Delete the person if he rejected the request or invite

## URI
    HTTP DELETE /memberrequests/:domain/person/:person

## URI Params
  ## Required:
      domain[text]/person/:person[text]

## Success Response:
    Code : 200
    Content : {message : "Deleted" }  

## Error Response
    Code : 404 NOT Found
    Content : {error: 'Unable to delete the domain and person'}
      OR
    Code : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' 




         





  



    
