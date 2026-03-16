# Posts API

Simple REST API for managing posts.

## Requirements

- PHP 8.1+
- Laravel 9
- MySQL

## Installation

Clone repository and install dependencies:

composer install

cp .env.example .env

php artisan key:generate

Configure database connection in `.env`.

php artisan migrate

php artisan serve

API will be available at:

http://127.0.0.1:8000/api/posts


## API Examples

### Create Post

Method: POST  
URL: /api/posts

Body:

{
"title": "Test post 2",
"content": "Test posts",
"is_published": true
}

Response:

{
"title":"Test post 2",
"content":"Test posts",
"is_published":true,
"slug":"test-post-2",
"published_at":"2026-03-16T13:25:16.850554Z",
"updated_at":"2026-03-16T13:25:16.000000Z",
"created_at":"2026-03-16T13:25:16.000000Z",
"id":4
}

curl:

curl -X POST http://127.0.0.1:8000/api/posts \
-H "Content-Type: application/json" \
-d '{"title":"Test post 2","content":"Test posts","is_published":true}'


### Get Posts

Method: GET  
URL: /api/posts

Response:

{
"current_page":1,
"data":[
{
    "id":2,
    "title":"Test post",
    "slug":"test-post",
    "content":"This is test content",
    "is_published":1,
    "published_at":"2026-03-16 13:19:08",
    "created_at":"2026-03-16T13:19:08.000000Z",
    "updated_at":"2026-03-16T13:19:08.000000Z"
},
{
    "id":4,
    "title":"Test post 2",
    "slug":"test-post-2",
    "content":"Test posts",
    "is_published":1,
    "published_at":"2026-03-16 13:25:16",
    "created_at":"2026-03-16T13:25:16.000000Z",
    "updated_at":"2026-03-16T13:25:16.000000Z"
}
],
"per_page":10,
"total":2
}

curl:

curl -X GET http://127.0.0.1:8000/api/posts


### Get Post

Method: GET  
URL: /api/posts/{id}

Response:

{
"id":4,
"title":"Test post 2",
"slug":"test-post-2",
"content":"Test posts",
"is_published":1,
"published_at":"2026-03-16 13:25:16",
"created_at":"2026-03-16T13:25:16.000000Z",
"updated_at":"2026-03-16T13:25:16.000000Z"
}

curl:

curl -X GET http://127.0.0.1:8000/api/posts/4


### Update Post

Method: PUT  
URL: /api/posts/{id}

Body:

{
"title":"Updated post",
"content":"Updated content example",
"is_published":true
}

Response:

{
"id":4,
"title":"Updated post",
"slug":"updated-post",
"content":"Updated content example",
"is_published":true,
"published_at":"2026-03-16 13:25:16",
"created_at":"2026-03-16T13:25:16.000000Z",
"updated_at":"2026-03-16T13:32:06.000000Z"
}

curl:

curl -X PUT http://127.0.0.1:8000/api/posts/4 \
-H "Content-Type: application/json" \
-d '{"title":"Updated post","content":"Updated content example","is_published":true}'


### Delete Post

Method: DELETE  
URL: /api/posts/{id}

curl:

curl -X DELETE http://127.0.0.1:8000/api/posts/4
