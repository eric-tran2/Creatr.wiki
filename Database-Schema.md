# **_Users_**
***
|Column Name|Data Type|Details|
 |-|-|-|
|id|integer|not null, primary key|
|firstname|string|not null|
|lastname|string|not null|
|email|string|not null, indexed, unique|
|passsword_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* add_index for ```firstname``` ```lastname```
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
|title|string|not null|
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
|author_id|integer|not null, foreign key|
|title|string||
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

* belongs to a ```user```
* author_id references ```user```
* add_index for ```title```
* add_index for ```comments```
* has many ```photos```
* has many ```likes```
* has many ```favorites```

# _**Favorites**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|favorited_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* belongs to a ```photo```
* belongs to ```user who favorite'd```

# _**Likes**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|liker_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* belongs to a ```photo```
* belongs to ```liker```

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

* comment references ```commenter_id```
* belongs to a ```photo```

# _**Tags**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, foreign key|
|name|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|






