# **_Users_**
***
|Column Name|Data Type|Details|
 |-|-|-|
|id|integer|not null, primary key|
|first_name|string|not null|
|last_name|string|not null|
|your_age|integer|not null|
|email|string|not null, indexed, unique|
|passsword_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* add_index for ```email``` ```unique: true```
* add_index on session_token ```session_token``` ```unique: true```
* has many ```albums```
* has many ```photos```
* has many ```comments```
* has many ```likes```
* has many ```favorites```


# _**Albums**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|author_id|integer|not null, foreign key|
|title|string|not null, indexed|
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

* belongs to a ```user```
* author_id references ```user```
* add_index for ```title```
* has many ```photos```

# _**Photos**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|author_id|integer|not null, indexed, foreign key|
|views|integer|not null, default: 0|
|title|string||
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

* belongs to a ```user```
* author_id references ```user```
* add_index for ```author_id```
* has many ```comments```
* has many ```favorites```

# _**Favorites**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|favoriter_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* ```photo_id``` foreign_key references ```photo```
* ```favoriter_id``` foreign_key references ```users```
* belongs to a ```photo```
* belongs to ```favoriter```
* add_index for ```photo_id```
* add_index for [```favoriter_id```,```:photo_id```], ```unique: true```
# _**Comments**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|body| text|not null|
|photo_id|integer|not null, indexed, foreign key|
|commenter_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* ```photo_id``` foreign_key references ```photos```
* ```commenter_id``` foreign_key references ```users```
* belongs to a ```photo```
* belongs to ```commenter```
* add_index for ```photo_id```
* add_index for ```commenter_id```

# _**Tags**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|name|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* ```photo_id``` foreign_key references photos
* belongs to ```photo```
* add_index for ```name```
* add_index for [```photo_id```,```:name```], ```unique: true```








