## `users`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|first_name|string|not null, indexed|
|last_name|string|not null, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|profile_image_url|string||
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
|creator_id|integer|not null, indexed, foreign key|
|date_created|date|not null|
|color|string|not null|
|style|string|not null|
|medium|string|not null|
|partner_organization|string|not null|
|url|string|not null|
|thumb_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `title`
* index on `creator_id`
* `creator_id` references `artists`
* color options: white, gray, pink, purple, dark blue, light blue, green, yellow, red, brown, black 
* style options: cubism, expressionism, fauvism, folk art, impressionism, modernism, pop art, post-impressionism, surrealism
* medium options: oil on canvas, gold on canvas, platinum on canvas, acrylic with metallic enamel paint on canvas,

***


## `artists`
|**column name**|**data type**|**details**|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|born|date|not null|
|died|date|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `name`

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
|title|string|not null, indexed|
|description|text||
|user_id|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* index on `title`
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