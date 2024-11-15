## Database Schema for Shards of the Grid
#### Preliminary Schema as of 14 Nov 2024

### Users Table
| Column Name      | Data Type  | Description                                      |
|------------------|------------|--------------------------------------------------|
| id               | integer    | Primary Key                                      |
| name             | string     | User's name                                      |
| password_digest  | string     | Hashed password for authentication               |
| email            | string     | User's email (unique)                            |
| created_at       | datetime   | Record creation timestamp                        |
| updated_at       | datetime   | Record update timestamp                          |
| session_token    | string     | Session token for user login                     |
| reset_digest     | string     | Hashed reset token for password reset            |
| reset_sent_at    | datetime   | Timestamp when the reset token was created       |
| shard_balance    | integer    | User's current shard balance                     |
| profile_image    | string     | Reference to user's profile image                |

### Credit Cards Table
| Column Name         | Data Type  | Description                                      |
|---------------------|------------|--------------------------------------------------|
| id                  | integer    | Primary Key                                      |
| user_id             | integer    | Foreign Key to users                             |
| card_number_digest  | string     | Hashed credit card number                        |
| expiration_date     | date       | Card expiration date                             |
| cardholder_name     | string     | Name on the card                                 |
| billing_address     | text       | Billing address for the card                     |
| created_at          | datetime   | Record creation timestamp                        |
| updated_at          | datetime   | Record update timestamp                          |

### Purchases Table (for tax and analytics purposes)
| Column Name     | Data Type  | Description                                      |
|-----------------|------------|--------------------------------------------------|
| id              | integer    | Primary Key                                      |
| user_id         | integer    | Foreign Key to users (indexed)                   |
| price           | decimal    | Purchase price at time of transaction            |
| created_at      | datetime   | Timestamp for when the purchase was made         |
| payment_method  | string     | Payment method used (e.g., credit_card, paypal)  |


### Store Table
| Column Name    | Data Type  | Description                                      |
|----------------|------------|--------------------------------------------------|
| id             | integer    | Primary Key                                      |
| name           | string     | Name of the store item or bundle                 |
| description    | text       | Description of the item                          |
| price          | decimal    | Price of the item                                |
| created_at     | datetime   | Record creation timestamp                        |
| updated_at     | datetime   | Record update timestamp                          |

### User Store Items Table (Join Table for User-Owned Store Items)
| Column Name     | Data Type  | Description                                      |
|-----------------|------------|--------------------------------------------------|
| id              | integer    | Primary Key                                      |
| user_id         | integer    | Foreign Key to users (indexed)                   |
| store_item_id   | integer    | Foreign Key to store                             |


### Games Table
| Column Name    | Data Type  | Description                                      |
|----------------|------------|--------------------------------------------------|
| id             | integer    | Primary Key                                      |
| name           | string     | Name of the game                                 |
| context        | text       | Context information to feed back into GPT        |
| current_turn   | integer    | Foreign Key to users (whose turn it is) (indexed)|
| player_1_id    | integer    | Foreign Key to users (player 1 in the game (owner)) (indexed) |
| player_2_id    | integer    | Foreign Key to users (player 2 in the game) (indexed) |
| player_3_id    | integer    | Foreign Key to users (player 3 in the game) (indexed) |
| player_4_id    | integer    | Foreign Key to users (player 4 in the game) (indexed) |
| created_at     | datetime   | Record creation timestamp                        |
| updated_at     | datetime   | Record update timestamp                          |

### GameUsers Table (Join Table for Users in a Game)
| Column Name    | Data Type  | Description                                      |
|----------------|------------|--------------------------------------------------|
| id             | integer    | Primary Key                                      |
| game_id        | integer    | Foreign Key to games (indexed)                   |
| user_id        | integer    | Foreign Key to users (indexed)                   |
| health         | integer    | User's health in the game                        |
| equipment      | text       | User's weapons, armor, and other stats in the game|
| current_tile   | integer    | Reference to the user's current tile in the game |


### Tiles Table
| Column Name     | Data Type  | Description                                      |
|-----------------|------------|--------------------------------------------------|
| id              | integer    | Primary Key                                      |
| game_id         | integer    | Foreign Key to games (indexed)                   |
| x_coordinate    | integer    | X coordinate of the tile                         |
| y_coordinate    | integer    | Y coordinate of the tile                         |
| tile_type       | string     | Type of the tile (e.g., forest, mountain, water) |
| image_reference | string     | Reference to generated image for the tile        |
| spatial_index   | spatial    | R-tree index for efficient spatial querying      |
| created_at      | datetime   | Record creation timestamp                        |
| updated_at      | datetime   | Record update timestamp                          |
