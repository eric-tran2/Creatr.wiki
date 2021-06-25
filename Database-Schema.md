# **_Users_**
***
|Column Name|Data Type|Details|
 |-|-|-|
|id|integer|not null, primary key|
|username/email|string|not null, indexed, unique|
|passsword_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# _**Photos**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|author_id|integer|not null, foreign key|
|image_url|string|not null|
|title|string||
|description|text||
|created_at|datetime|not null|
|updated_at|datetime|not null|

# _**Favorites**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|favorited_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

# _**Likes**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, indexed, foreign key|
|liker_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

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

# _**Tags**_
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|photo_id|integer|not null, primary key|
|name|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|






