# Community Membership

Gives details

## API's

| API                                                         | Desc                                     |
|:------------------------------------------------------------|:-----------------------------------------|
| /api/v1/membership/community/:domain/members                | Get all members in a specified community |
| /api/v1/membership/community/member/role                    | Add members into a community             |
| /api/v1/membership/member/:username/community/:domain/role  | Modify role of a member in a community   |
| /api/v1/membership/community/:domain/removemember/:username | Remove member from a community           |

## Get member of a specified community

## URI

    /api/v1/membership/community/:domain/members

## Method

    GET

## URI Params

   ### Required

    domain[text]

## Data Params

    None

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

   code      :  404 NOT FOUND
   Content   :  {'error : Error in operation'}             
             or
   code      :  505 Internal server error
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
