# Database Schema for Shards of the Grid
#### Preliminary Schema as of 15 Nov 2024
## Diagram

```mermaid
erDiagram
    USERS {
        integer id PK
        string name
        string password_digest
        string email
        datetime created_at
        datetime updated_at
        string session_token
        string reset_digest
        datetime reset_sent_at
        string uid
        integer shard_balance
        string profile_image
    }

    CREDIT_CARDS {
        integer id PK
        integer user_id FK
        string card_number_digest
        date expiration_date
        string cardholder_name
        text billing_address
        datetime created_at
        datetime updated_at
    }

    PURCHASES {
        integer id PK
        integer user_id FK
        decimal price
        datetime created_at
        string payment_method
    }

    STORE {
        integer id PK
        string name
        text description
        decimal price
        datetime created_at
        datetime updated_at
    }

    USER_STORE_ITEMS {
        integer id PK
        integer user_id FK
        integer store_item_id FK
    }

    GAMES {
        integer id PK
        string name
        text context
        integer current_turn FK
        integer player_1_id FK
        integer player_2_id FK
        integer player_3_id FK
        integer player_4_id FK
        datetime created_at
        datetime updated_at
    }

    GAME_USERS {
        integer id PK
        integer game_id FK
        integer user_id FK
        integer health
        text equipment
        integer current_tile FK
    }

    TILES {
        integer id PK
        integer game_id FK
        integer x_coordinate
        integer y_coordinate
        string tile_type
        string image_reference
        spatial spatial_index
        datetime created_at
        datetime updated_at
    }

    %% Relationships
    USERS ||--o{ CREDIT_CARDS : "has"
    USERS ||--o{ PURCHASES : "makes"
    USERS ||--o{ USER_STORE_ITEMS : "owns"
    USER_STORE_ITEMS }o--|| STORE : "contains"
    USERS ||--o{ GAME_USERS : "participates in"
    GAMES ||--o{ GAME_USERS : "has"
    GAME_USERS }o--|| TILES : "is located on"
    GAMES ||--o{ TILES : "has"
    GAMES }o--|| USERS : "current_turn"
    GAMES }o--|| USERS : "player_1"
    GAMES }o--|| USERS : "player_2"
    GAMES }o--|| USERS : "player_3"
    GAMES }o--|| USERS : "player_4"
```
Diagram generated using GPT o1-preview based off of table structure shown below.

https://chatgpt.com/share/6736db95-d628-800d-94f4-4389f5f8d897

## Tables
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
| uid              | string     | Unique identifier for third-party login.         |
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

### Note: 
The credit cards table is intentionally kept separate from the users table to enhance security. This separation ensures that, in the event of an injection attack on the credit cards table, attackers may gain access to user IDs but won't immediately have access to sensitive information like email addresses. Conversely, if the users table is compromised, attackers won't automatically obtain credit card details. While this approach doesn't provide complete protection, it adds a layer of compartmentalization that can make data breaches more difficult and limit the impact of a potential compromise.

 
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