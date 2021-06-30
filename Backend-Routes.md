# API Endpoints
### ```users```
* `POST` /api/users/ - signs up user
* `PATCH` /api/users/:id - edit/update user information

### ```photos```
* `POST` /api/photos - upload photo/s
* `GET` /api/photos - return user's photo/s
* `PATCH` /api/photos/:id - edit/update photo 
* `DELETE` /api/photos/:id - delete photo

### ```albums```
* `POST` /api/albums - create album
* `GET` /api/albums - returns user's album/s
* `PATCH` /api/albums/:id - edit/update album
* `DELETE` /api/album/:id - delete album

### ```comments```
* `POST` /api/comment - create comment
* `PATCH` /api/comment/:id - edit/update comment
* `DELETE` /api/comment/:id - delete comment


### ```like/favorite```
* `POST` /api/photos/:id - like a photo
* `POST` /api/photos/:id - favorite a photo
* `DELETE` /api/photos/:id - unlike a photo
* `DELETE` /api/photos/:id - un-favorite a photo


### ```tags```
* `GET` /api/tags/:id - returns photos with specific tag
* `POST` /api/tags - create tag
