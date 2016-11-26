Endpoint: /posts/<pid>/comments      
API endpoint that allows the comments of a post to be viewed.        
Example:        
Input: http://localhost:8000/posts/ea8c25f6-35d6-4918-8232-e6df8e697424/comments       

Output:       

`HTTP 200 OK`       
`Allow: GET, POST, HEAD, OPTIONS`          
`Content-Type: application/json`        
`Vary: Accept`           

`[`             
    `{`              
        `"author": {`              
            `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`           
            `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`            
            `"displayName": "asdf",`             
            `"host": "a",`             
            `"friends": []`                   
        `},`               
        `"pubDate": "2016-11-26T02:08:42Z",`                 
        `"comment": "First Comment!!",`                
        `"guid": "db42e75f-4045-415a-8969-f8601360981a"`          
    `}`             
`]`               
       

Endpoint: /author/<pk>/               
Used to get the profile information of an author.          
Example:        
Input: http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/           
Output:              

`HTTP 200 OK`               
`Allow: GET, HEAD, OPTIONS`                  
`Content-Type: application/json`                
`Vary: Accept`           

`{`          
    `"url": "http://localhost:8000/author/f8c3b851-2e6a-44d1-b397-548a24b83f72/",`            
    `"id": "f8c3b851-2e6a-44d1-b397-548a24b83f72",`           
    `"displayName": "asdfg",`           
    `"host": "asdf",`             
    `"friends": []`             
`}`        


Endpoint: /posts/            
Return a list of all public posts or create a new post          
Example:              

Input: http://localhost:8000/posts/         
Output:           

`HTTP 200 OK`          
`Allow: GET, POST, HEAD, OPTIONS`            
`Content-Type: application/json`             
`Vary: Accept`             

`{`            
    `"posts": [`           
        `{`            
            `"title": "My New Post",`           
            `"source": "na",`           
            `"origin": "na",`            
            `"content": "",`           
            `"contentType": "text/plain",`            
            `"description": "",`          
            `"author": {`           
                `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`          
                `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`           
                `"displayName": "asdf",`             
                `"host": "a"`          
            `},`            
            `"count": 0,`            
            `"size": 50,`           
            `"next": "na",`         
            `"comments": [`           
                `{`           
                    `"author": {`           
                        `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b2   2b27d9c3/",`          
                        `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`           
                        `"displayName": "asdf",`           
                        `"host": "a",`           
                        `"friends": []`           
                    `},`         
                    `"pubDate": "2016-11-26T02:08:42Z",`          
                    `"comment": "First Comment!!",`          
                    `"guid": "db42e75f-4045-415a-8969-f8601360981a"`           
                `}`           
            `],`              
            `"published": "2016-11-26T02:00:44.793165Z",`           
            `"id": "ea8c25f6-35d6-4918-8232-e6df8e697424",`           
            `"visibility": "PUBLIC"`            
        `}`            
    `]`              
`}`              

Endpoint: /posts/<pk>/        
Get, update or delete a particular post          
Example:          
Input: http://localhost:8000/posts/ea8c25f6-35d6-4918-8232-e6df8e697424/         
Output:          

`HTTP 200 OK`          
`Allow: GET, POST, PUT, DELETE, HEAD, OPTIONS`         
`Content-Type: application/json`          
`Vary: Accept`        


`{`            
    `"title": "My New Post",`           
    `"source": "na",`          
    `"origin": "na",`          
    `"content": "",`          
    `"contentType": "text/plain",`          
    `"description": "",`            
    `"author": {`             
        `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`          
        `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`            
        `"displayName": "asdf",`             
        `"host": "a"`           
    `},`           
    `"count": 0,`          
    `"size": 50,`           
    `"next": "na",`            
    `"comments": [`      
        `{`           
            `"author": {`         
                `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`       
                `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`       
                `"displayName": "asdf",`        
                `"host": "a",`           
                `"friends": []`           
            `},`           
            `"pubDate": "2016-11-26T02:08:42Z",`        
            `"comment": "First Comment!!",`       
            `"guid": "db42e75f-4045-415a-8969-f8601360981a"`         
        `}`        
    `],`          
    `"published": "2016-11-26T02:00:44.793165Z",`         
    `"id": "ea8c25f6-35d6-4918-8232-e6df8e697424",`         
    `"visibility": "PUBLIC"`         
`}`          

Endpoint: /author/posts           
Return a list of all posts available to the currently authenticated user         
Example:             
Input: http://localhost:8000/author/posts/           
Output:           

`HTTP 200 OK`          
`Allow: GET, HEAD, OPTIONS`           
`Content-Type: application/json`            
`Vary: Accept`           

`{`         
    `"posts": [`             
        `{`             
            `"title": "My New Post",`           
            `"source": "na",`           
            `"origin": "na",`          
            `"content": "",`            
            `"contentType": "text/plain",`         
            `"description": "",`          
            `"author": {`         
                `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`       
                `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`         
                `"displayName": "asdf",`       
                `"host": "a"`        
            `},`        
            `"count": 0,`        
            `"size": 50,`          
            `"next": "na",`           
            `"comments": [`           
                `{`           
                    `"author": {`         
                        `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`          
                        `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`        
                        `"displayName": "asdf",`           
                        `"host": "a",`          
                        `"friends": []`          
                    `},`           
                    `"pubDate": "2016-11-26T02:08:42Z",`         
                    `"comment": "First Comment!!",`          
                    `"guid": "db42e75f-4045-415a-8969-f8601360981a"`          
                `}`           
            `],`          
            `"published": "2016-11-26T02:00:44.793165Z",`          
            `"id": "ea8c25f6-35d6-4918-8232-e6df8e697424",`          
            `"visibility": "PUBLIC"`          
        `}`             
    `]`           
`}`            


Endpoint: /author/<pk>/posts/        
Return a list of available posts created by specified user        
Example:             

Input: http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/posts/          
output:           

`HTTP 200 OK`         
`Allow: GET, HEAD, OPTIONS`       
`Content-Type: application/json`      
`Vary: Accept`     

`[`    
    `{`     
        `"title": "My New Post",`      
        `"source": "na",`      
        `"origin": "na",`      
        `"content": "",`     
        `"contentType": "text/plain",`     
        `"description": "",`     
        `"author": {`     
            `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`     
            `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`     
            `"displayName": "asdf",`     
            `"host": "a"`     
        `},`     
        `"count": 0,`     
        `"size": 50,`     
        `"next": "na",`     
        `"comments": [`    
            `{`     
                `"author": {`     
                    `"url": "http://localhost:8000/author/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/",`     
                    `"id": "6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`     
                    `"displayName": "asdf",`     
                    `"host": "a",`     
                    `"friends": []`     
                `},`     
                `"pubDate": "2016-11-26T02:08:42Z",`     
                `"comment": "First Comment!!",`     
                `"guid": "db42e75f-4045-415a-8969-f8601360981a"`     
            `}`     
        `],`     
        `"published": "2016-11-26T02:00:44.793165Z",`     
        `"id": "ea8c25f6-35d6-4918-8232-e6df8e697424",`     
        `"visibility": "PUBLIC"`     
    `}`     
`]`     


Endpoint: /friends/<uuid1>/<uuid2>      
Used to determine whether two users are friends with eachother. This      
means that each user will have the other user in their friends list.     

Input: http://localhost:8000/friends/6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3/3c1f82f3-e207-48bb-9849-a9b03f3bfb96      
Output:     

`HTTP 200 OK`     
`Allow: GET, DELETE, HEAD, OPTIONS`     
`Content-Type: application/json`     
`Vary: Accept`     

`{`     
    `"query": "friends",`     
    `"friends": true,`     
    `"authors": [`     
        `"6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3",`     
        `"3c1f82f3-e207-48bb-9849-a9b03f3bfb96"`     
    `]`     
`}`     
 

Endpoint: /friends/<uuid>      
Used to list all the mutual friends between two authors. A post from an author     
will occur, with all their friends, and the uuid in the url will give the link     
of the friend to check it with.     

Input: http://localhost:8000/friends/3c1f82f3-e207-48bb-9849-a9b03f3bfb96/     
Output:     
 
`HTTP 200 OK`     
`Allow: GET, POST, HEAD, OPTIONS`     
`Content-Type: application/json`     
`Vary: Accept`     

`{`     
    `"query": "friends",`     
    `"friends": [`     
        `"6384edbd-27bb-4ee5-9ac6-e2b22b27d9c3"`     
    `]`      
`}`     


Endpoint: /friendrequest/     
Used to make a friend request.     

POST Request object properties:      
    query      
    author - an object with the following properties:     
              * uuid - the author id      
              * host - the author host      
    friend - an object with the following properties:      
             * uuid - the friend's author id      
             * host - the friend's host     
             * url - the url where friend is located     
    POST Response object properties:     
    Posting will manipulate the database, but not return any
    serialized data. A response of success will be returned
    on a successful request, the response will be an error
    message otherwise.
