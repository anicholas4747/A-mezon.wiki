# Database Schema

## **Users**
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
- Users have many items in their cart
- Users have many authored reviews

## **Carts**
| Column Name     | Data Type | Details                        
|-----------------|-----------|--------------------------------
| id              | integer   | not null, primary key          
| user_id         | integer   | not null, indexed, foreign key 
| anime_id        | integer   | not null, indexed, foreign key 
| created_at      | datetime  | not null                       
| updated_at      | datetime  | not null                       
- Carts are join tables linking users to the anime they have in their cart

## **Reviews**
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | text      | not null                       |
| rating      | integer   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| anime_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- Reviews belong to a specific user
- Reviews belong to a specific anime

## **Anime**
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | text      |                                |
| genre       | string    |                                |
| release_yr  | integer   | not null                       |
| price       | integer   | not null                       |
| studio_id   | integer   | not null, indexed, foreign key |
- Anime have many reviews
- Anime have many trailers
- Anime have many pictures
- Anime belong to a specific studio

## **Trailers**
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| video_url   | string    |                                |
| anime_id    | integer   | not null, indexed, foreign key |
- Trailers belong to a specific anime

## **Pictures**
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| image_url   | string    |                                |
| anime_id    | integer   | not null, indexed, foreign key |
- Pictures belong to a specific anime

## **Studios**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      |                       |
| site_url    | string    |                       |
- Studios have many produced anime
