# Users
***
|Column Name|Data Type|Details|
 |-|-|-|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|passsword_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|uploaded_at|datetime|not null|

# Photos
***
|Column Name|Data Type|Details|
 |-|-|-| 
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key|
|image_url|string|not null|
|title|string|not null|
|description|text||
|created_at|datetime|not null|
|uploaded_at|datetime|not null|



