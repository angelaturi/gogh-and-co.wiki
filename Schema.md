`users`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|name|string|not null, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

`artworks`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|creator|string|not null|
|date_created|integer|not null|
|style|string|not null|
|type|string|not null|
|medium|string|not null|
|museum|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

`favorites` - joins table between users and artworks
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|favoriter_id|integer|not null, indexed, foreign key|
|artwork_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

`collected_artworks`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|collector_id|integer|not null, indexed, foreign key|
|artwork_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|


`galleries`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|description|text||
|user_id|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|



