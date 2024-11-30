## Iteration Summary

For sprint 2, the focus went from logic regarding the game to expanding user experience initially. Some styling was used to make everything look clean. consistent, and appealing. Many new critical features were added to ensure the MVP contained some display of what gameplay would look like, a store page for in game purchases, and allowing users to create servers that their friends can join. Another large focus was usability of the website. Ensuring that all web pathing was implemented correctly and easy to understand.

Due to the solid foundation of the database schema back in sprint 1 (see [**Database Design**](Database-Deisgn)) it has made further work much simpler for the developers. Because of this, branching could be heavily utilized for everyone to work in their own sections and properly develop their stories. This work has allowed us to focus on some of the more difficult processes in this game to allow for potential increased efficiency of coding in the future. 

In general, the team has been handling much of the stories we've encountered in a robust way. Allowing future implementation to go much more smoothly. While it may seem like the pace is not being held, future stories and implementation of new features will come much easier because of the time spent up to this point. 

Here's what we've completed so far:

---

### **Completed Stories**
- Game Page - Join a game - #78  
- Game Page - Create a game - #77  
- Game Page - Player Name - #27 
- Store Page - Purchase confirmation - #65  
- Profile Page - Button to Game Store - #24  
- Profile Page - View Shard Balance - #23  
- Profile Page - Forgot Password - #22  
- Profile Page - Update Email Address - #21 
- Profile Page - Edit Profile Image - #20
- Landing Page - View Shard Balance - #19  
- Landing Page - Button to Game Store - #18  
- Landing Page - Scroll Through Game List - #17  
- Landing Page - Join Games - #16  
- Landing Page - Manage Friends - #15 
- Landing Page - Add Friends to Game - #14
- Landing Page - Create New Game with Shards - #13  
- Landing Page - Logging Out - #11  
- Landing Page - Settings Page Button - #10  
- Landing Page - Friend Page Button - #9  
- Landing Page - Account Dropdown - #7  
- Login Page - 3rd Party Login - #72
- Login Page - Create Account - #5  
- Login Page - Login - #3  


---

### **Features Not Yet Completed**

- Store Page - Currency exchange - #71
- Store Page - Spending Limit - #70
- Store Page - Purchase Notifications - #69
- Store Page - Refund - #68
- Store Page - Discounts and Offers - #67  
- Store Page - Purchase History - #66
- Store Page - Detailed Descriptions of Items - #64
- Profile Page - Payment Method Entry - #25  
- Landing Page - Add a "Leave Game" Button for Joined Games - #8 

---

### **What Went Well**

This sprint demonstrated significant improvements in team coordination and collaboration compared to the previous sprint, even with the challenges posed by Thanksgiving break. Here’s what went well:

- **Constant Communication**: Despite the holiday break, the team maintained near-constant communication, ensuring that no one felt stuck for too long. This strong communication culture allowed for efficient problem-solving and knowledge sharing.

- **Peer Programming Sessions**: The team conducted multiple 12-hour-long peer programming sessions using Teams video conferencing and screen-sharing features. These sessions facilitated real-time collaboration, enabling team members to help each other debug and refine their code. 

- **Cross-Branch Collaboration**: With close communication, team members were able to work on each other's branches when necessary. This level of trust and coordination helped resolve blockers and expedited progress.

- **Process Improvements**: 
  - Adoption of a **pull request template** streamlined the documentation of changes and improved clarity in code reviews.
  - Enforcing **peer reviews** for merging into `devel` and `main` branches ensured higher code quality. Exceptions were made only for time-sensitive circumstances, and even in those cases, decisions were discussed with at least one other team member to maintain alignment.
  - Rule flexibility was used strategically to minimize the time bugs persisted in `main` or `devel`.

- **Proactive Heroku Deployment**:
  - Setting up the `i2dev` server early on Heroku allowed the team to identify and resolve critical deployment issues before the sprint's end. This approach minimized last-minute deployment stress.
  - Addressing early challenges with **Google Authentication** and **AWS S3 storage** integration ensured these components functioned smoothly by the sprint's end. Additionally, tackling email-related issues on Heroku early in the sprint prevented future delays.
  - While this early deployment came with personal costs, the team agreed it was worth it to maintain project momentum and avoid rushed fixes later.

Overall, the team made substantial strides in project management, technical execution, and collaboration, setting a solid foundation for future sprints.

---

### **Test Coverage**

Our project employs a comprehensive testing strategy combining **Behavior-Driven Development (BDD)** and **Test-Driven Development (TDD)** to ensure high-quality and reliable code.

- **BDD with Cucumber**: We use **Cucumber** to define and execute feature tests that describe the application's behavior from the end-user's perspective. This approach helps in validating that the system meets the desired specifications and user requirements.

- **TDD with RSpec**: For unit testing, we utilize **RSpec** to drive the development of individual components. This ensures that each part of the application functions correctly in isolation, promoting modularity and maintainability.

Through this combined approach, we have achieved a **C0 (Statement) coverage of 90%** using **SimpleCov**. C0 coverage measures the percentage of executable lines of code that are executed during the tests, providing a baseline assurance that the majority of the codebase is tested.

### **Coverage Report**

The detailed coverage report generated by SimpleCov is included in the repository under the following directory: `coverage/`

You can view the HTML coverage report by opening the `index.html` file located in the [`coverage/`](https://github.com/uiowahjmjohnsonselt2024/projectdirectory-selt_2024_team_007/tree/main/coverage) folder:

You can also view the [**coverage table**](Sprint2‐Coverage) here.


This directory is committed to the Git repository to ensure that the coverage metrics are accessible and can be reviewed as part of the project's documentation and continuous integration process.




---

### **Challenges This Sprint**

- Actually following branching rules we set was annoying (felt like it slowed us down sometimes but probably saved rework and merge conflicts).
As successful as this sprint was in comparison to the 1st, we still have more work to do regarding our team communication and efficiency. While we made very good progress, more stories will need to be added for the next sprint in order to handle issues we did not foresee early on. Some of this lack of communication and efficiency came in the form of this thanksgiving break, which caused us to not be able to have physical meetings. The attempt was made to supplement with Teams meetings, which worked fairly well, but given the holiday, was not perfect. 

In addition to this, we had changed our branching rules, which cause us to slow down at times. However, ultimately this likely saved us much time in terms of merge conflicts and rework. As time goes on, this will likely become more efficient as a team.

As seen above, some stories were not completed regarding the store page. Some things were expected to be slightly simpler, so full integration of the store has not been completed. There has however, been very good progress regarding this.

---

### **Screenshots**

#### Updated Landing Page  
![image](https://github.com/user-attachments/assets/bc35acfc-e328-4e2e-aa60-7f6e8d8b873a)

#### Store Page with Shard Packages  
![image](https://github.com/user-attachments/assets/b03ae86e-ae55-44c8-9a7c-1deed5188363)

#### Game Creation Modal  
![image](https://github.com/user-attachments/assets/9658c959-505e-4268-8918-1ef5eea99d03)

#### Profile Settings Page  
![image](https://github.com/user-attachments/assets/9656845f-0e32-4fa0-8ae0-012b61ae8e99)

#### Forgot Password Page  
![image](https://github.com/user-attachments/assets/af3ce9e8-cb13-4093-8f13-afac81ea6845)

#### Forgot Password Email
![image](https://github.com/user-attachments/assets/f872cf4e-fc46-4ac7-b194-df0da746dd9b)

#### Updated Log In Page
![image](https://github.com/user-attachments/assets/5ccaef92-fa50-49c2-a46f-7394d98e18ca)

#### Adding Friends to Game (As Owner)
![image](https://github.com/user-attachments/assets/4802a36c-a953-4859-950b-70deb6d39b86)

