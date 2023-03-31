# WhereBnB Database Schema

## `users`
| **column name** | **data type** | **details** |
|-------------|------------|---------|
| `user_id` | integer | not null, primary key |
| `email` | string | not null, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `username` | string | not null, unique|
| `password_digest` | string | not null |
| `session_token` | string | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `has_many reviews`
* `has_many reservations`
* `has_many listings`

## `listings`
| **column name** | **data type** | **details** |
|-------------|------------|---------|
| `id`| integer | not null, primary key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `host_id` | integer | not null, unique|
| `title` | string | not null |
| `description` | text | not null |
| `address` | string | not null |
| `city` | string | not null |
| `country` | string | not null |
| `price` | integer | not null |
| `num_beds` | integer | not null |
| `num_rooms` | integer | not null |
| `num_bathrooms` | integer | not null |
* `belongs_to host`
* `host_id` references `users`

## `reservations`
| **column name** | **data type** | **details** |
|-------------|------------|---------|
| `id` | integer | not null, primary key|
| `reserver_id` | integer | not null |
| `listing_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `check_in` | datetime | not null |
| `check_out` | datetime | not null|
| `num_guests` | integer | not null |
* `belongs_to reserver`
* `reserver_id` references `users`
* `listing_id` references `listings`

## `reviews` 
| **column name** | **data type** | **details** |
|-------------|------------|---------|
| `review_id` | integer | not null, primary key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `reviewer_id` | integer | not null, unique |
| `listing_id` | integer | not null |
| `content` | text | not null |
* `belongs_to reviewer`
* `reviewer_id` references `users`
* `listing_id` references `listings`