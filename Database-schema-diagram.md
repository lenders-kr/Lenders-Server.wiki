![image](https://user-images.githubusercontent.com/62484853/235436992-649fbcef-72ec-4d16-925e-bbc77be6e0bf.png)

dbdiagram.io generate-able schema

```text
enum UserRoleType {
  ROLE_USER
  ROLE_ADMIN
}

enum UserSsoProviderType {
  GOOGLE
}

enum PostCategoryTypes {
  ELECTRONICS
  FURNITURE
  KITCHEN
  INTERIOR
  LIVING
  BABY
  BOOK
  CLOTHES
  FASHION
  BEAUTY
  SPORTS_AND_LEISURE
  GAME
  MUSIC
  PLANTS
  OTHER
}

enum PostStatusTypes {
  AVAILABLE
  RESERVING
  LENDING
  LENT
  RETURNED
  DONE
  REMOVED
}

Table users as u {
  id bigint [pk, increment]
  email varchar [not null, unique]
  password varchar [null]
  name varchar(20) [default: '', not null, note: 'name from social login']
  nickname varchar(20) [default: '', not null, note: 'user provided name']
  image varchar [note: 'user profile image url, TODO: consider replacing with image_id from images table']
  role UserRoleType [not null, default: 'UserRoleType.ROLE_USER']
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  Indexes {
    (name) [name: 'index_users_on_name']
    (email) [name: 'index_users_on_email', note: 'unique email field']
  }
}

Table user_sso_details as usd {
  id bigint [pk, increment]
  user_id bigint
  provider UserSsoProviderType
  identifier varchar [note: 'id token provided from sso service']
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  Indexes {
    (user_id) [name: 'index_user_sso_details_on_user_id']
  }
}

Table posts as p {
  id bigint [pk, increment]
  user_id bigint [not null, note: 'user who created the post']
  title varchar(50) [not null, default: '']
  description varchar(1000) [not null, default: '']
  price decimal [not null, default: 0.0, note: 'in case we go global 8)']
  currency varchar(5) [not null, default: 'KRW', note: 'in case we go global 8)']
  category PostCategoryTypes [not null]
  status PostStatusTypes [not null, default: 'AVAILABLE']
  trader_id bigint [note: 'user_id of trader']
  traded_at datetime [note: 'time when trade is complete']
  location_id bigint [not null]
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  Indexes {
    (user_id) [name: 'index_posts_on_user_id']
    (title) [name: 'index_posts_on_title']
    (category) [name: 'index_posts_on_category']
    (title, location_id) [name: 'index_posts_on_title_and_location_id']
    // TODO: add necessary composite indexes
  }
}

Table post_images as pi {
  id bigint [pk, increment]
  post_id bigint [not null]
  image varchar [not null, note: 'image url of post']
  seq int [not null, default: 0, note: 'order of post images on post']
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  indexes {
    (post_id) [name: 'index_post_images_on_post_id']
  }
}

Table user_bookmark_posts as ubp {
  id bigint [pk, not null]
  user_id bigint [not null]
  post_id bigint [not null]
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  Indexes {
    (user_id) [name: 'index_user_bookmark_posts_on_user_id']
  }
}

Table reviews as r {
  id bigint [pk, not null]
  post_id bigint [not null]
  user_id bigint [not null, note: 'reviewer\'s user_id']
  content varchar(200) [not null, default: '']
  rating int [not null, default: 5, note: '1 ~ 5']
  created_at datetime [not null, default: 'now()']
  updated_at datetime [not null, default: 'now()']
  
  Indexes {
    (post_id) [name: 'index_reviews_on_post_id']
    (user_id) [name: 'index_reviews_on_user_id']
  }
}

Table locations as l {
  id bigint [pk, increment]
  province varchar [not null]
  district varchar [not null]
  latitude decimal [not null, note: 'y coordinate']
  longitude decimal [not null, note: 'x coordinate']
  
  Indexes {
    (province, district) [name: 'index_locations_on_city_and_province']
    (latitude, longitude) [name: 'index_locations_on_latitude_and_longitude']
  }
}

Ref: "user_sso_details"."user_id" - "users"."id"

Ref: "users"."id" < "posts"."user_id"

Ref: "posts"."location_id" < "locations"."id"

Ref: "posts"."id" < "post_images"."post_id"

Ref: "users"."id" < "user_bookmark_posts"."user_id"

Ref: "posts"."id" < "user_bookmark_posts"."post_id"

Ref: "users"."id" < "reviews"."user_id"

Ref: "posts"."id" < "reviews"."post_id"

Ref: "users"."id" < "posts"."trader_id"
```