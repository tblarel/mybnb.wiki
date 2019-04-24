# Database Schema

## `Users`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `username` | string  | Not Null, Unique, Indexed | 
| `password_digest` | string | Not Null |
| `email` | string  |  Not Null, Unique |
| `session_token` | string  |  Not Null, Unique, Indexed |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Spots`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `name` | string  | Not Null, Indexed | 
| `user_id` | integer  | Not Null, Indexed | 
| `description` | string  |  Not Null |
| `lat` | float  |  Not Null, Unique |
| `long` | float  |  Not Null, Indexed |
| `price` | float  |  Not Null, Indexed |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Reviews`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `user_id` | integer  | Not Null, Indexed | 
| `price` | float  |  Not Null, Indexed |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |
