## Contents
1. [User](https://github.com/elizawimberly/flickr_group_project/wiki/API-Documentation#user-authenticationauthorization)
2. [Photos](https://github.com/elizawimberly/flickr_group_project/wiki/API-Documentation#photos)
3. [Albums](https://github.com/elizawimberly/flickr_group_project/wiki/API-Documentation#albums)

---

## Database Schema

![DB Schema](https://user-images.githubusercontent.com/48700338/201409868-01f1f2dc-55ac-4a20-8078-b57aed3e636d.png)

---

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require proper authorization

_All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s)._

> - Request: endpoints that require proper authorization
> - Error Response: Require proper authorization
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Forbidden",
>       "statusCode": 403
>     }
>     ```

### Get the Current User

_Returns the information about the current user that is logged in._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/session
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com"
>     }
>     ```

### Log In a User

_Logs in a current user with valid credentials and returns the current user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/session
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "email": "john.smith@gmail.com",
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "token": ""
>     }
>     ```
> - Error Response: Invalid credentials
>   - Status Code: 401
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Invalid credentials",
>       "statusCode": 401
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Email is required",
>         "password": "Password is required"
>       }
>     }
>     ```

### Sign Up a User

_Creates a new user, logs them in as the current user, and returns the current
user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/users
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "token": ""
>     }
>     ```
> - Error response: User already exists with the specified email
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "User already exists",
>       "statusCode": 403,
>       "errors": {
>         "email": "User with that email already exists"
>       }
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Invalid email",
>         "firstName": "First Name is required",
>         "lastName": "Last Name is required"
>       }
>     }
>     ```

---

## PHOTOS

### Get all Photos

_Returns all the photos._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/photos
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Photos": [
>         {
>           "id": 1,
>           "userId": 1,
>           "albumId": 1,
>           "name": "Evening Tennis on the Water",
>           "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>           "url": "photo.url",
>           "private": true,
>           "takenOn": "2021-11-19 20:39:36",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```

### Get all Photos uploaded by the Current User

_Returns all the photos by the current user._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/photos/current
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Photos": [
>         {
>           "id": 1,
>           "userId": 1,
>           "albumId": 1,
>           "name": "Evening Tennis on the Water",
>           "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>           "url": "photo.url",
>           "private": true,
>           "takenOn": "2021-11-19 20:39:36",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```

### Get details of a Photo by ID

_Returns the details of a photo specified by its id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/photos/:photoId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "albumId": 1,
>       "name": "Evening Tennis on the Water",
>       "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "url": "photo.url",
>       "private": true,
>       "takenOn": "2021-11-19 20:39:36",
>       "Comments": [
>         {
>           "commentId": 1,
>           "userId": 2,
>           "comment": "Great photo!"
>         }
>       ],
>       "Tags": [
>         {
>           "tagId": 1,
>           "tag": "Sports"
>         }
>       ],
>       "createdAt": "2021-11-19 20:39:36"
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Create a Photo

_Creates and returns a new photo._

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/photos
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "albumId": 1,
>       "name": "Evening Tennis on the Water",
>       "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "url": "photo.url",
>       "private": true,
>       "takenOn": "2021-11-19 20:39:36",
>       "Tags": [
>         {
>           "tagId": 1,
>           "tag": "Sports"
>         }
>       ]
>     }
>     ```
> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "albumId": 1,
>       "name": "Evening Tennis on the Water",
>       "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "url": "photo.url",
>       "private": true,
>       "takenOn": "2021-11-19 20:39:36",
>       "Tags": [
>         {
>           "tagId": 1,
>           "tag": "Sports"
>         }
>       ],
>       "createdAt": "2021-11-19 20:39:36"
>     }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "albumId": "Album does not exist",
>         "name": "Name must be 60 characters or less",
>         "about": "About must be 50 characters or more",
>         "private": "Private must be a boolean",
>         "url": "Url is required",
>         "takenOn": "Taken On must be a date"
>       }
>     }
>     ```

### Edit a Photo

_Updates and returns an existing photo._

> - Require Authentication: true
> - Require proper authorization: Photo must belong to the current user
> - Request
>   - Method: PUT
>   - URL: /api/photos/:photoId
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "albumId": 1,
>       "name": "Evening Tennis on the Water",
>       "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "private": true,
>       "takenOn": "2021-11-19 20:39:36"
>     }
>     ```
>   - Successful Response
>     - Status Code: 200
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "id": 1,
>         "userId": 1,
>         "albumId": 1,
>         "name": "Evening Tennis on the Water",
>         "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge  ",
>         "url": "photo.url",
>         "private": true,
>         "takenOn": "2021-11-19 20:39:36",
>         "createdAt": "2021-11-19 20:39:36"
>       }
>       ```
>   - Error Response: Body validation error
>     - Status Code: 400
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "Validation Error",
>         "statusCode": 400,
>         "errors": {
>           "albumId": "Album does not exist",
>           "name": "Name must be 60 characters or less",
>           "about": "About must be 50 characters or more",
>           "private": "Private must be a boolean",
>           "takenOn": "Taken On must be a date"
>         }
>       }
>       ```
>   - Error response: Couldn't find a Photo with the specified id
>     - Status Code: 404
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "Photo couldn't be found",
>         "statusCode": 404
>       }
>       ```

### Add Tags to a photo

_Adds tags to an existing photo_

> - Require Authentication: true
> - Require proper authorization: User must own the photo
> - Request
>   - Method: Post
>   - URL: /api/photos/:photoId/tags
>   - Body:
>     ```json
>     {
>       "Tags": [
>         {
>           "tagId": 1,
>           "tag": "sports"
>         }
>       ]
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Tags": [
>         {
>           "tagId": "tag",
>           "tag": "sports"
>         }
>       ]
>     }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "comment": "Tags must be between 2 and 10 characters."
>       }
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Delete a Tag

_Removes an existing tag on a photo._

> - Require Authentication: true
> - Require proper authorization: Photo must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/photos/:photoId/tags/:tagId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```
> - Error response: Couldn't find a Comment with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:

>     ```json
>     {
>       "message": "Tag couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Add a Comment to a photo

_Adds a comment to an existing photo_

> - Require Authentication: true
> - Require proper authorization: User must be logged in
> - Request
>   - Method: Post
>   - URL: /api/photos/:photoId/comments
>   - Body:
>     ```json
>     {
>       "comment": "Great photo!"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "commentId": 1,
>       "comment": "Great photo!"
>     }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "comment": "Comments must be less than 50 characters."
>       }
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Delete a Comment

_Deletes an existing comment on a photo._

> - Require Authentication: true
> - Require proper authorization: Comment or Photo must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/photos/:photoId/comments/:commentId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```
> - Error response: Couldn't find a Comment with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Comment couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Delete a Photo

_Deletes an existing photo._

> - Require Authentication: true
> - Require proper authorization: Photo must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/photos/:photoId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a Photo with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Photo couldn't be found",
>       "statusCode": 404
>     }
>     ```

---

## Albums

### Get All Albums

_Returns all the albums._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/albums
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Albums": [
>         {
>           "id": 1,
>           "userId": 1,
>           "name": "Tennis Photos",
>           "about": "Photos showcasing people's Tennis skills",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```

### Get details of an Album specified by its id

_Returns the details of an album specified by its id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/albums/:albumId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "name": "Tennis Photos",
>       "about": "Photos showcasing people's Tennis skills",
>       "createdAt": "2021-11-19 20:39:36",
>       "Photos": [
>         {
>           "id": 1,
>           "userId": 1,
>           "albumId": 1,
>           "name": "Evening Tennis on the Water",
>           "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>           "url": "photo.url",
>           "private": true,
>           "takenOn": "2021-11-19 20:39:36",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```
> - Error response: Couldn't find a Album with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Album couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Create an Album

_Creates and returns a new album_

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/albums
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "name": "Tennis Photos",
>       "about": "Photos showcasing people's Tennis skills",
>       "Photos": [
>         {
>           "photoId": 1
>         }
>       ]
>     }
>     ```
>   - Successful Response
>     - Status Code: 200
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "id": 1,
>         "userId": 1,
>         "name": "Tennis Photos",
>         "about": "Photos showcasing people's Tennis skills",
>         "createdAt": "2021-11-19 20:39:36",
>         "Photos": [
>           {
>             "id": 1,
>             "userId": 1,
>             "albumId": 1,
>             "name": "Evening Tennis on the Water",
>             "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>             "url": "photo.url",
>             "private": true,
>             "takenOn": "2021-11-19 20:39:36",
>             "createdAt": "2021-11-19 20:39:36"
>           }
>         ]
>       }
>       ```
>   - Error Response: Body validation errors
>     - Status Code: 400
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "Validation Error",
>         "statusCode": 400,
>         "errors": {
>           "photoId": "Photo does not exist",
>           "name": "Name must be 60 characters or less",
>           "about": "About must be 50 characters or more"
>         }
>       }
>       ```

### Edit an Album specified by its id

_Edit and returns an album specified by its id_

> - Require Authentication: true
> - Require Authorization: Current User must be the owner of the album
> - Request
>   - Method: PUT
>   - URL: /api/albums/:albumId
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "name": "Tennis Photos",
>       "about": "Photos showcasing people's Tennis skills"
>     }
>     ```
>   - Successful Response
>     - Status Code: 200
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "id": 1,
>         "userId": 1,
>         "name": "Tennis Photos",
>         "about": "Photos showcasing people's Tennis skills",
>         "createdAt": "2021-11-19 20:39:36",
>         "Photos": [
>           {
>             "id": 1,
>             "userId": 1,
>             "albumId": 1,
>             "name": "Evening Tennis on the Water",
>             "about": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>             "url": "photo.url",
>             "private": true,
>             "takenOn": "2021-11-19 20:39:36",
>             "createdAt": "2021-11-19 20:39:36"
>           }
>         ]
>       }
>       ```
>   - Error Response: Body validation errors
>     - Status Code: 400
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "Validation Error",
>         "statusCode": 400,
>         "errors": {
>           "photoId": "Photo does not exist",
>           "name": "Name must be 60 characters or less",
>           "about": "About must be 50 characters or more"
>         }
>       }
>       ```

### Delete an Album

_Deletes an existing album._

> - Require Authentication: true
> - Require proper authorization: Album must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/albums/:albumId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find an Album with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Album couldn't be found",
>       "statusCode": 404
>     }
>     ```