## `users`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|name|string|not null, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `email, unique: true`
* index on `name`
* index on `session_token, unique: true`


***


## `artworks`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null, indexed|
|creator|string|not null|
|date_created|integer|not null|
|color|string|not null|
|style|string|not null|
|type|string|not null|
|medium|string|not null|
|museum|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `title`


***


## `favorites` - joins table between users and artworks
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|favoriter_id|integer|not null, indexed, foreign key|
|artwork_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `favoriter_id`
* index on `artwork_id`
* `favoriter_id` references `users`
* `artwork_id` references `artworks`


***


## `galleries`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|description|text||
|user_id|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `user_id`
* `user_id` references `users`


***


## `collected_artworks` - joins table between artworks and galleries
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|gallery_id|integer|not null, indexed, foreign key|
|artwork_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `gallery_id`
* index on `artwork_id`
* `gallery_id` references `galleries`
* `artwork_id` references `artworks`