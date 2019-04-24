# Database Schema

## `Users`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `username` | string  | Not Null, Unique, Indexed | 
| `password_digest` | string | Not Null |
| `email` | string  |  Not Null, Unique |
| `fname` | string  |  Not Null |
| `lname` | string  |  Not Null |
| `session_token` | string  |  Not Null, Unique, Indexed |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Spots`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `title` | string  | Not Null, Indexed | 
| `type` | string  | Not Null | 
| `host_id` | integer  | Not Null, Indexed, Foreign Key | 
| `description` | text  |  Not Null |
| `lat` | float  |  Not Null |
| `long` | float  |  Not Null |
| `price` | float  |  Not Null |
| `num_bedrooms` | integer  |  Not Null |
| `num_beds` | integer  |  Not Null |
| `num_guest` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Reviews`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `user_id` | integer  | Not Null, Indexed, Foreign Key | 
| `spot_id` | integer  | Not Null, Indexed, Foreign Key | 
| `body` | text | Not Null |
| `score` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Rentals`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `user_id` | integer  | Not Null, Indexed, Foreign Key | 
| `spot_id` | integer  | Not Null, Indexed, Foreign Key | 
| `start` | date | Not Null |
| `end` | date  |  Not Null |
| `num_guest` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

