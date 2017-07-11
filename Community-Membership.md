# Community Membership

Gives details

## API's

|Method          | API                                              | Desc                                     |
|----------------|:-------------------------------------------------|:-----------------------------------------|
|GET             | /communitymembership/**:domain**/members         | Get all members in a specified community |
| POST           | /communitymembership/**:domain**/members         | Add members into a community             |
| PATCH          | /communitymembership/**:domain**/members         | Modify role of a members in a community  |
| DELETE         | /communitymembership/**:domain**/members         | Remove members from a community          |

## 1. Get member of a specified community

## URI

    HTTP GET /communitymembership/:domain/members

## URI Params

   ### Required

    domain[text] 

## Data Params
     No Input Data
## Success Response

  ##### Code : 200

   #### Content : 
               [
                {
                  "username" : "Aravindh",
                  "role"     : "Admin"
                },
                {
                  "username" : "Ashok",
                   "role"     : "Moderator"
                 }
               ]


## Error Response

    Code      :  400 Bad Request
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}

# 2 . Add members into community 

 ## URI
 
   HTTP POST /communitymembership/:domain/members

## URI Params

   ### Required

    domain[text] 

## Data Params

 ### Content : 
               [
                {
                  "username" : "Aravindh",
                  "role"     : "Admin"
                },
                {
                  "username" : "Ashok",
                   "role"     : "Moderator"
                 }
               ]
## Success Response

  ##### Code : 200
   Content: {message : Member Added}

## Error Response

    Code      :  400 NOT FOUND
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}


# 3. Modify member role in specified community

 ## URI
 
  HTTP  PATCH /communitymembership/:domain/members

## URI Params

   ### Required

    domain[text] 

## Data Params

 ### Content : 
               [
                {
                  "username" : "Aravindh",
                  "role"     : "Admin"
                },
                {
                  "username" : "Ashok",
                   "role"     : "Moderator"
                 }
               ]
## Success Response
   Code    : 200
   Content: {message : Modified}
## Error Response

    Code      :  400 BAD REQUEST
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}


# 4. Remove member from  a specified community

 ## URI
 
     HTTP DELETE /communitymembership/:domain/members
## URI Params

   ### Required

    domain[text] 

## Data Params

 ### Content : 
               [
                {
                  "username" : "Aravindh",
                },
                {
                  "username" : "Ashok",
                 }
               ]
## Success Response
   Code    : 200
   Content: {message : Memeber deleted}
## Error Response

    Code      :  400 BAD REQUEST
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}

