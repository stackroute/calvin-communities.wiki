# Members

## API's

    1. Get all community for a specified members ---> /api/v1/members/community/:domain/members
    2. Add members into a community              ---> /api/v1/members/member/community/role
    3. Modify role of a member in a community    --->/api/v1/members/community/:domain/role/member/:username
    4. Remove member from a community            --->/api/v1/members/removemember/:username/community/:domain

## Get member of a specified community

## URI

    /api/v1/membership/community/:domain/members

## Method

    GET

## URI Params

   ### Required

    username[text]

## Data Params

    None

## Success Response

  ##### Code : 200

   #### Content : 
               [
                {
                  "domain" : "wipro",
                  "role"     : "Admin"
                },
                {
                  "username" : "Stack-route",
                   "role"     : "Moderator"
                 }
               ]


## Error Response

   code      :  404 NOT FOUND
   Content   :  {'error : Error in operation'}             
             or
   code      :  505 Internal server error
   Content   :  {'error : Unexpected error occured, please try again......!'}

# 2 . Add member into community 

 ## URI
 
     /api/v1/members/member/community/role

## Method 

  POST

## URI Params

  member/community/role

## Data Params

 ### Content : 
               
                {
                  "domain"   : "Wipro",
                  "username" : "Aravindh",
                  "role"     : "Admin"
                }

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
 
     /api/v1/members/community/:domain/role/member/:username
## Method 

  PATCH

## URI Params

/community/:domain/role/member/:username

## Data Params
  username [text]
domain [text]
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
 
     /api/v1/members/removemember/:username/community/:domain

## Method 

  PATCH

## URI Params
/removemember/:username/community/:domain

## Data Params
 username [text]
domain [text]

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

