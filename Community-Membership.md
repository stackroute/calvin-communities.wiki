# Community Membership

Gives details

## API's

| API                                              | Desc                                     |
|:-------------------------------------------------|:-----------------------------------------|
| GET /communitymembership/**:domain**/members         | Get all members in a specified community |
| POST /communitymembership/**:domain**/members         | Add members into a community             |
| PATCH /communitymembership/**:domain**/members         | Modify role of a members in a community  |
| DELETE /communitymembership/**:domain**/members         | Remove members from a community          |

## 1. Get member of a specified community

## URI

    HTTP GET /communitymembership/:domain/members

## URI Params

   ### Required

    domain[text] 

## Data Params

    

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

    Code      :  404 NOT FOUND
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}

# 2 . Add members into community 

 ## URI
 
     /api/v1/membership/community/member/role

## Method 

  POST

## URI Params

  /community/member/role

## Data Params

 ### Content : 
               [
                {
                  "domain"   : "Wipro",
                  "username" : "Aravindh",
                  "role"     : "Admin"
                },
                {
                  "domain"   : "Wipro" 
                  "username" : "Ashok",
                   "role"    : "Moderator"
                 }
               ]

## Success Response

   Code    : 200
   Content: {message : Member Added}

## Error Response


   code      :  404 NOT FOUND
   Content   :  {'error : Error in operation'}           
             or
   code      :  505 Internal server error
   Content   :  {'error : Unexpected error occured, please try again......!'}

# 3. Modify member role in specified community

 ## URI
 
     /api/v1/membership//member/:username/community/:domain/role
## Method 

  PATCH

## URI Params

  username [text]
domain [text]

## Data Params

 ### Content : 
               
                {
                  "role"     : "Admin"
                }
                

## Success Response

   Code    : 200
   Content: {message : Modified}

## Error Response


   code      :  404 NOT FOUND
   Content   :  {'error : Error in operation'}           
             or
   code      :  505 Internal server error
   Content   :  {'error : Unexpected error occured, please try again......!'}

# 4. Remove member from  a specified community

 ## URI
 
     /api/v1/membership/community/:domain/removemember/:username/
## Method 

  PATCH

## URI Params

  username [text]
domain [text]

## Data Params

 ### Content : 
               
                {
                  "role"     : "Admin"
                }
                

## Success Response

   Code    : 200
   Content: {message : Modified}

## Error Response


   code      :  404 NOT FOUND
   Content   :  {'error : Error in operation'}           
             or
   code      :  505 Internal server error
   Content   :  {'error : Unexpected error occured, please try again......!'}
