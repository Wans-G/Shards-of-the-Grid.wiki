# Database Schema for Shards of the Grid
#### Updated Schema as of 28 Nov 2024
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


**Summary of Updates:**

- **Added `Friendships` Table**: Includes `user_id`, `friend_id`, and `status`.
- **Updated `Games` Table**: Added fields `current_turn_user_id`, `owner_id`, `join_code`, and `map_size` to match the actual schema.
- **Updated `GameUsers` Table**: Added `current_tile_id` field for referencing the user's current tile.

**Note**: Existing fields and tables in the wiki have been retained, as they may represent planned features not yet implemented.