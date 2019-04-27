# Database Schema

## `Users`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `email` | string  |  Not Null, Unique, Indexed |
| `password_digest` | string | Not Null |
| `fname` | string  |  Not Null |
| `lname` | string  |  Not Null |
| `img_url` | string  |   |
| `session_token` | string  |  Not Null, Unique, Indexed |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

## `Spots`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `title` | string  | Not Null | 
| `type` | string  | Not Null | 
| `host_id` | integer  | Not Null, Foreign Key | 
| `description` | text  |  Not Null |
| `lat` | float  |  Not Null |
| `long` | float  |  Not Null |
| `price` | float  |  Not Null |
| `city` | string | Not Null, Indexed | 
| `address` | string | Not Null, Indexed, Unique | 
| `num_bedrooms` | integer  |  Not Null |
| `num_beds` | integer  |  Not Null |
| `num_guest` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

`host_id` foreign key from Users table


## `Features`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `name` | string |  Not Null |
| `img_url` | string | Not Null |

## `Spot_Features`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `feature_id` | integer | Not Null, Foreign Key |
| `spot_id` | integer | Not Null, Foreign Key |

`feature_id` foreign key from Features table
`spot_id` foreign key from Spots table


## `Images`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `spot_id` | integer | Not Null, Foreign Key |
| `img_url` | string | Not Null |

`spot_id` foreign key from Spots table



## `Reviews`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `user_id` | integer  | Not Null, Foreign Key | 
| `spot_id` | integer  | Not Null, Foreign Key, Indexed | 
| `body` | text | Not Null |
| `score` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

`guest_id` foreign key from Users table
`spot_id` foreign key from Spots table

## `Bookings`

|  Column Name | DataType  | Details  | 
|---|---|---|
| `id` | integer | Primary Key, Not Null, Unique |
| `host_id` | integer  | Not Null, Foreign Key | 
| `guest_id` | integer  | Not Null, Foreign Key | 
| `spot_id` | integer  | Not Null, Foreign Key | 
| `start` | datetime | Not Null |
| `end` | datetime  |  Not Null |
| `num_guest` | integer  |  Not Null |
| `created_at` | datetime  |  Not Null |
| `updated_at` | datetime  |  Not Null |

`host_id` foreign key from Users table
`guest_id` foreign key from Users table
`spot_id` foreign key from Spots table
