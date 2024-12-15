## Iteration Summary

# SaaS Game Infrastructure Requirements

## 1. User Authentication and Account Management
- **Implement a login and signup screen**.
- **Each user must have an account**.
- **Features to consider:**
  - Session management.
  - Password hashing.
  - Profile customization.


## 2. Game Mechanics and Grid Exploration
- **Multiple game instances**:
  - Allow the creation of separate worlds (e.g., current grid position, items, stats).
- **Clickable grid**:
  - Minimum size: 6x6.
  - Each grid square represents a unique location within the game world.
- **Grid navigation**:
  - Users start at position `(0, 0)`.
  - Users can navigate the grid freely, discovering content and interacting with various features.
  - **Movement rules**:
    - Moving to adjacent squares is free.
    - Moving to non-adjacent squares costs at least **0.25 Shards** (dynamic costs may apply).
- **Grid content generation**:
  - Content for each grid position should be generated using an API call to an external service.
  - Content (e.g., stories, images) must remain consistent for all users once revealed.
- **Shard earning**:
  - Incorporate mechanics to earn Shards through gameplay elements like:
    - Quests.
    - Challenges.
    - Other events (creative flexibility encouraged).
- **Shared experience**:
  - If multiple players interact with the same grid location, they must all have the same experience.


## 3. Game Servers (Instances of a Game) and Multiplayer Functionality
- **Game servers**:
  - Allow users to create new instances of the game (referred to as "game servers").
  - Each server may have unique settings, enabling varied gameplay experiences.
- **Server browser page**:
  - Include a page to view and search available game servers.


## 4. Currency System: "Shards"
- **Value**:
  - Shards are valued at **0.75 USD per Shard**.
- **Shard acquisition**:
  - Earned through gameplay as defined in the game mechanics.
  - "Purchased" with mock money by entering an amount in one of several currencies:
    - Supported currencies: USD, CAD, GBP, Euro, JPY.
    - Use a real-time currency conversion API to convert these amounts to Shards.
    - This is done by detecting user IP address and using the local currency.


## 5. Shop System
- **Shop functionality**:
  - Allow users to spend Shards on items that enhance gameplay.
  - **Item effects**:
    - Impact navigation or exploration.
    - Provide strategic advantages (e.g., access to new grid areas or boosts for in-game actions).


## 6. Potential Advanced Features
Consider implementing the following advanced features to elevate gameplay:
- **Questlines and Achievements**:
  - Structured story arcs or objectives that reward players with Shards or exclusive items.
- **Character Development**:
  - Implement character stats or progression that evolves based on gameplay.
- **World Events**:
  - Periodic events affecting specific grid areas or creating unique encounters.
- **Multiplayer Chat**:
  - Enable communication between players on the same server.
- **Monetized Improved User Experience**:
  - Introduce more engaging and high-fidelity capabilities through:
    - Subscriptions.
    - One-time payment options.


---

### **Completed Stories**
- BUG: Text Response contains function calls - #128  
- Game Page - GPT Context Summary - #121  
- Global - Background Music - #116  
- Add Friends by Unique Username - #111  
- [Bug] Arbitrary Shard Purchase Exploit Allows Negative Balances and Account Lockout - #110  
- Store Page - Purchase History - #66  
- Game Page - Deaths - #60  
- Game Page - Shards Button - #55  
- Game Page - User Icon - #54  
- Game Page - Image Generation - #53  
- Game Page - Chat Descriptions Box - #52  
- Game Page - Teammate Icons - #51  
- Game Page - Health Bar - #50  
- Game Page - Page Return Button - #47  
- Game Page - Legal Compliance - #45  
- Game Page - Quest Showing - #43  
- Game Page - Stats Storage - #40  
- Game Page - User Guide Link - #37  
- Game Page - Information Display - #36  
- Game Page - Map Showing - #32  
- Game Page - Equipment and Item Function - #26  
- Profile Page - Payment Method Entry - #25  
- Landing Page - Add a "Leave Game" Button for Joined Games - #26  


---

### **Features Not Yet Completed**

For the scope of the sprint, we completed all of our issues. The following issues are prepped for NEXT sprint and were reach goals to pull from the backlog if needed:
- Store Page - Spending Limit - #70  
- Store Page - Purchase Notifications - #69  
- Store Page - Refund - #68  
- Store Page - Discounts and Offers - #67  
- Game Page - Paid Characters - #48  
- Game Page - Chat - #42  


---

### **What Went Well**

As a team, we developed greatly in our capability to coordinate as a team. While it wasn't perfect, we were learning to implement all of our strategies in terms of pull requests and workflow. Many of our members had learned how to use the tools of GitHub, rails, and other programs used for the later portion of the class. Our standard of workflow started really increasing our efficiency as a team. Members started creating their own branch, implementing their changes, and then performing a well-documented pull request into our development branch. Other members took the time to ensure the tests were correct and greatly reduced the likelihood of bugs related to merge conflicts or missing changes related to testing. 

In terms of the game itself, many user stories were completed in a holistic manner, allowing for future implementations. While as developers we may not have been perfect in some respects, what was implemented feels very robust with the information we gained in this course. All of our teammates are very proud of what we were able to accomplish this semester and this project.

Continuous deployment on the Heroku i3dev server made the deployment process incredibly clean despite us adding more services this sprint on Heroku. The issues we ran into were dealt with early; before the branch even was merged into devel. 

We used this [Database Design](Database-Design) at the beginning of this project and maintained the use of this throughout most of the time. Very few things were implemented that were not laid out by this plan. This database was a solid framework for us throughout the entire process.

---

### **Test Coverage**

Our project employs a comprehensive testing strategy combining **Behavior-Driven Development (BDD)** and **Test-Driven Development (TDD)** to ensure high-quality and reliable code.

- **BDD with Cucumber**: We use **Cucumber** to define and execute feature tests that describe the application's behavior from the end-user's perspective. This approach helps in validating that the system meets the desired specifications and user requirements.

- **TDD with RSpec**: For unit testing, we utilize **RSpec** to drive the development of individual components. This ensures that each part of the application functions correctly in isolation, promoting modularity and maintainability.

Through this combined approach, we have achieved a **C0 (Statement) coverage of 88.93%** using **SimpleCov**. C0 coverage measures the percentage of executable lines of code that are executed during the tests, providing a baseline assurance that the majority of the codebase is tested.

### **Coverage Report**

The detailed coverage report generated by SimpleCov is included in the repository under the following directory: `coverage/`

You can view the HTML coverage report by opening the `index.html` file located in the [`coverage/`](https://github.com/uiowahjmjohnsonselt2024/projectdirectory-selt_2024_team_007/tree/main/coverage) folder:

You can also view the [**coverage table**](Sprint3‐Coverage) here.


This directory is committed to the Git repository to ensure that the coverage metrics are accessible and can be reviewed as part of the project's documentation and continuous integration process.




---

### **Challenges This Sprint**

It was quite difficult to meet all milestones and expectations for this project while finals and other course projects came into full swing with finals week. The channels system was quite difficult to set up so that events would trigger asynchronously on all players of a game. To resolve this issue, multiple team members pulled multiple all-nighters and near all-night coding sessions during the sprint. 

As a result of our teams hard work and dedication, we were able to meet ALL project goals, meet the scope of what the customer NEEDED as well as what the customer WANTED, and produce a product that is fun to use!
 
---

### **Screenshots**
![Screenshot from 2024-12-15 02-56-47](https://github.com/user-attachments/assets/aa5d2cda-8f7b-4672-b46e-92a9f350d7d7)
![image](https://github.com/user-attachments/assets/8a10a825-b2db-4382-be0d-96f83a43b2fe)
![image](https://github.com/user-attachments/assets/ea1ca180-a06c-4fba-b8dd-573e6b18a2c2)
![image](https://github.com/user-attachments/assets/8126b1b7-d039-43b2-8b5e-c9a0b815864d)
![image](https://github.com/user-attachments/assets/21ecf3dd-da77-4a3f-a40f-f7d54e35ae6e)
![image](https://github.com/user-attachments/assets/7ef337e4-8352-49c3-9ba1-0dbb59d7bea8)
![image](https://github.com/user-attachments/assets/b91c8770-5be8-4bc1-92f7-71bf51fd3600)
![Screenshot from 2024-12-13 20-57-19](https://github.com/user-attachments/assets/d1024627-6ef3-4be8-b7a7-330d17888564)
![image](https://github.com/user-attachments/assets/e49dcdcd-b826-4bcc-a5d5-ad726bd10536)
![Screenshot from 2024-12-13 20-57-19](https://github.com/user-attachments/assets/655a6fb2-0d6d-493a-ad92-d41b3ce98aa2)
![Screenshot from 2024-12-13 01-04-40](https://github.com/user-attachments/assets/592e6942-0e37-4dc6-8607-d0f74c95f69b)

