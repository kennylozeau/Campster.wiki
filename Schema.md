# Database Schema

## users
|  Column  |  Data Type  |  Validations and Notes |
|  ------  |  ---------  |  -----------  |
| id | integer | presence (primary key) |
| username | string | presence, uniqueness (indexed) |
| email | string | presence, uniqueness (indexed) |
| password_digest | string | presence |
| session_token | string | presence, uniqueness (indexed) |
| created_at | datetime | presence |
| updated_at | datetime | presence |

## campsites
|  Column  |  Data Type  |  Validations and Notes |
|  ------  |  ---------  |  -----------  |
| id | integer | presence (primary key) |
| name | string | presence |
| location | string | presence |
| price | float | presence |
| average_rating | float |  |
| created_at | datetime | presence |
| updated_at | datetime | presence |

## reservations
|  Column  |  Data Type  |  Validations and Notes |
|  ------  |  ---------  |  -----------  |
| id | integer | presence (primary key) |
| campsite_id | integer | presence (foreign_key, indexed) |
| camper_id | integer | presence (foreign_key, indexed) |
| start_date | datetime | presence |
| end_date | datetime | presence |
| created_at | datetime | presence |
| updated_at | datetime | presence |
* campsite_id references campsites
* camper_id references users

## reviews
|  Column  |  Data Type  |  Validations and Notes |
|  ------  |  ---------  |  -----------  |
| id | integer | presence (primary key) |
| campsite_id | integer | presence (foreign_key, indexed) |
| camper_id | integer | presence (foreign_key, indexed) |
| title | string | presence |
| body | string |  |
| rating | integer | presence (between 1 and 5) |
| created_at | datetime | presence |
| updated_at | datetime | presence |
* campsite_id references campsites
* camper_id references users