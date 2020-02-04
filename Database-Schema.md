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

## **Carts**
| Column Name     | Data Type | Details                        
|-----------------|-----------|--------------------------------
| id              | integer   | not null, primary key          
| user_id         | integer   | not null, indexed, foreign key 
| anime_id        | integer   | not null, indexed, foreign key 
| created_at      | datetime  | not null                       
| updated_at      | datetime  | not null                       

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
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## **Trailers**


## **Pictures**


## **Studios**
