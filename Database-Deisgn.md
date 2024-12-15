# Database Schema for Shards of the Grid
#### Updated Schema as of 28 Nov 2024
## Diagram

### USERS Table

| Column Name       | Data Type  | Description                |
|-------------------|------------|----------------------------|
| id                | integer    | Primary Key (PK)          |
| name              | string     | Name                      |
| password_digest   | string     | Encrypted password        |
| email             | string     | Email address             |
| created_at        | datetime   | Creation timestamp        |
| updated_at        | datetime   | Update timestamp          |
| session_token     | string     | Session token             |
| reset_digest      | string     | Password reset digest     |
| reset_sent_at     | datetime   | Password reset sent time  |
| uid               | string     | Unique identifier         |
| shard_balance     | integer    | Shard balance             |
| profile_image     | string     | Profile image URL         |

---

### FRIENDSHIPS Table

| Column Name   | Data Type  | Description                |
|---------------|------------|----------------------------|
| id            | integer    | Primary Key (PK)          |
| user_id       | integer    | Foreign Key (FK) to USERS |
| friend_id     | integer    | Foreign Key (FK) to USERS |
| status        | string     | Friendship status         |
| created_at    | datetime   | Creation timestamp        |
| updated_at    | datetime   | Update timestamp          |

---

### CREDIT_CARDS Table

| Column Name        | Data Type  | Description                |
|--------------------|------------|----------------------------|
| id                 | integer    | Primary Key (PK)          |
| user_id            | integer    | Foreign Key (FK) to USERS |
| card_number_digest | string     | Encrypted card number     |
| expiration_date    | date       | Expiration date           |
| cardholder_name    | string     | Name on the card          |
| billing_address    | text       | Billing address           |
| created_at         | datetime   | Creation timestamp        |
| updated_at         | datetime   | Update timestamp          |

---

### PURCHASES Table

| Column Name       | Data Type  | Description                |
|-------------------|------------|----------------------------|
| id                | integer    | Primary Key (PK)          |
| user_id           | integer    | Foreign Key (FK) to USERS |
| price             | decimal    | Purchase price            |
| created_at        | datetime   | Creation timestamp        |
| payment_method    | string     | Payment method            |

---

### STORE Table

| Column Name   | Data Type  | Description                |
|---------------|------------|----------------------------|
| id            | integer    | Primary Key (PK)          |
| name          | string     | Store item name           |
| description   | text       | Item description          |
| price         | decimal    | Item price                |
| created_at    | datetime   | Creation timestamp        |
| updated_at    | datetime   | Update timestamp          |

---

### USER_STORE_ITEMS Table

| Column Name     | Data Type  | Description                |
|-----------------|------------|----------------------------|
| id              | integer    | Primary Key (PK)          |
| user_id         | integer    | Foreign Key (FK) to USERS |
| store_item_id   | integer    | Foreign Key (FK) to STORE |

---

### GAMES Table

| Column Name           | Data Type  | Description                |
|-----------------------|------------|----------------------------|
| id                   | integer    | Primary Key (PK)          |
| name                 | string     | Game name                 |
| context              | text       | Game context              |
| current_turn         | integer    | Current turn number       |
| current_turn_user_id | integer    | Foreign Key (FK) to USERS |
| owner_id             | integer    | Foreign Key (FK) to USERS |
| join_code            | string     | Code to join the game     |
| map_size             | string     | Map size                  |
| player_1_id          | integer    | Foreign Key (FK) to USERS |
| player_2_id          | integer    | Foreign Key (FK) to USERS |
| player_3_id          | integer    | Foreign Key (FK) to USERS |
| player_4_id          | integer    | Foreign Key (FK) to USERS |
| created_at           | datetime   | Creation timestamp        |
| updated_at           | datetime   | Update timestamp          |

---

### GAME_USERS Table

| Column Name        | Data Type  | Description                |
|--------------------|------------|----------------------------|
| id                 | integer    | Primary Key (PK)          |
| game_id            | integer    | Foreign Key (FK) to GAMES |
| user_id            | integer    | Foreign Key (FK) to USERS |
| health             | integer    | Health points             |
| equipment          | text       | Player equipment          |
| current_tile       | integer    | Foreign Key (FK) to TILES |
| current_tile_id    | integer    | Tile ID                   |
| created_at         | datetime   | Creation timestamp        |
| updated_at         | datetime   | Update timestamp          |

---

### TILES Table

| Column Name        | Data Type  | Description                |
|--------------------|------------|----------------------------|
| id                 | integer    | Primary Key (PK)          |
| game_id            | integer    | Foreign Key (FK) to GAMES |
| x_coordinate       | integer    | X-coordinate              |
| y_coordinate       | integer    | Y-coordinate              |
| tile_type          | string     | Type of tile              |
| image_reference    | string     | Reference to tile image   |
| spatial_index      | spatial    | Spatial index             |
| created_at         | datetime   | Creation timestamp        |
| updated_at         | datetime   | Update timestamp          |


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

    FRIENDSHIPS {
        integer id PK
        integer user_id FK
        integer friend_id FK
        string status
        datetime created_at
        datetime updated_at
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
        integer current_turn_user_id FK
        integer owner_id FK
        string join_code
        string map_size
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
        integer current_tile_id FK
        datetime created_at
        datetime updated_at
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
    USERS ||--o{ FRIENDSHIPS : "has"
    FRIENDSHIPS }o--|| USERS : "with"
    USERS ||--o{ CREDIT_CARDS : "has"
    USERS ||--o{ PURCHASES : "makes"
    USERS ||--o{ USER_STORE_ITEMS : "owns"
    USER_STORE_ITEMS }o--|| STORE : "contains"
    USERS ||--o{ GAME_USERS : "is a member of"
    GAMES ||--o{ GAME_USERS : "has"
    GAME_USERS }o--|| TILES : "is located on"
    GAMES ||--o{ TILES : "has"
    GAMES }o--|| USERS : "current_turn"
    GAMES }o--|| USERS : "current_turn_user"
    GAMES }o--|| USERS : "owner"
    GAMES }o--|| USERS : "player_1"
    GAMES }o--|| USERS : "player_2"
    GAMES }o--|| USERS : "player_3"
    GAMES }o--|| USERS : "player_4"
```
Diagram generated using GPT o1-preview based off of table structure shown below.

https://chatgpt.com/share/6736db95-d628-800d-94f4-4389f5f8d897

Updated again with:

https://chatgpt.com/share/674816a3-1144-800d-b7e4-93c7e2ee255e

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
| uid              | string     | Unique identifier for third-party login          |
| shard_balance    | integer    | User's current shard balance                     |
| profile_image    | string     | Reference to user's profile image                |

### Friendships Table
| Column Name | Data Type | Description                                      |
|-------------|-----------|--------------------------------------------------|
| id          | integer   | Primary Key                                      |
| user_id     | integer   | Foreign Key to users (indexed, not null)         |
| friend_id   | integer   | Foreign Key to users (indexed, not null)         |
| status      | string    | Friendship status (default 'pending', not null)  |
| created_at  | datetime  | Record creation timestamp                        |
| updated_at  | datetime  | Record update timestamp                          |

- **Indexes**: Unique index on `(user_id, friend_id)`
- **Foreign Keys**: 
  - `user_id` references `users(id)`
  - `friend_id` references `users(id)`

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

**Note**: The separation of credit card information enhances security by compartmentalizing sensitive data.

### Purchases Table (for tax and analytics purposes)
| Column Name     | Data Type  | Description                                      |
|-----------------|------------|--------------------------------------------------|
| id              | integer    | Primary Key                                      |
| user_id         | integer    | Foreign Key to users (indexed)                   |
| price           | decimal    | Purchase price at time of transaction            |
| created_at      | datetime   | Timestamp for when the purchase was made         |
| payment_method  | string     | Payment method used (e.g., credit_card, PayPal)  |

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
| Column Name           | Data Type  | Description                                      |
|-----------------------|------------|--------------------------------------------------|
| id                    | integer    | Primary Key                                      |
| name                  | string     | Name of the game                                 |
| context               | text       | Context information to feed back into GPT        |
| current_turn          | integer    | Foreign Key to users (whose turn it is) (indexed)|
| current_turn_user_id  | integer    | Foreign Key to users (current turn user) (indexed)|
| owner_id              | integer    | Foreign Key to users (owner of the game) (indexed)|
| join_code             | string     | Unique code for joining the game                 |
| map_size              | string     | Size of the game map (default '6x6', not null)   |
| player_1_id           | integer    | Foreign Key to users (player 1 in the game (owner)) (indexed) |
| player_2_id           | integer    | Foreign Key to users (player 2 in the game) (indexed) |
| player_3_id           | integer    | Foreign Key to users (player 3 in the game) (indexed) |
| player_4_id           | integer    | Foreign Key to users (player 4 in the game) (indexed) |
| created_at            | datetime   | Record creation timestamp                        |
| updated_at            | datetime   | Record update timestamp                          |

- **Indexes**:
  - Index on `current_turn_user_id`
  - Index on `owner_id`
  - Unique index on `join_code`
- **Foreign Keys**: 
  - `current_turn_user_id` references `users(id)`
  - `owner_id` references `users(id)`

**Note**: The `current_turn_user_id`, `owner_id`, `join_code`, and `map_size` fields have been added to match the actual schema.

### GameUsers Table (Join Table for Users in a Game)
| Column Name      | Data Type  | Description                                      |
|------------------|------------|--------------------------------------------------|
| id               | integer    | Primary Key                                      |
| game_id          | integer    | Foreign Key to games (indexed)                   |
| user_id          | integer    | Foreign Key to users (indexed)                   |
| health           | integer    | User's health in the game                        |
| equipment        | text       | User's weapons, armor, and other stats in the game|
| current_tile     | integer    | Reference to the user's current tile in the game |
| current_tile_id  | integer    | Foreign Key to tiles (current tile)              |
| created_at       | datetime   | Record creation timestamp                        |
| updated_at       | datetime   | Record update timestamp                          |

- **Indexes**:
  - Unique index on `(game_id, user_id)`
  - Index on `current_tile_id`
- **Foreign Keys**: 
  - `game_id` references `games(id)`
  - `user_id` references `users(id)`
  - `current_tile_id` references `tiles(id)`

**Note**: The `current_tile_id` field has been added to match the actual schema.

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

- **Indexes**:
  - Unique index on `(game_id, x_coordinate, y_coordinate)`

---

**Summary of Updates:**

- **Added `Friendships` Table**: Includes `user_id`, `friend_id`, and `status`.
- **Updated `Games` Table**: Added fields `current_turn_user_id`, `owner_id`, `join_code`, and `map_size` to match the actual schema.
- **Updated `GameUsers` Table**: Added `current_tile_id` field for referencing the user's current tile.

**Note**: Existing fields and tables in the wiki have been retained, as they may represent planned features not yet implemented.