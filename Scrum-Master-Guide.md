# Managing Sprints with GitHub Milestones and Issue Templates

## Section 1: Setting Up Sprints with Milestones
1. **Create a New Milestone**:
   - Navigate to the “Milestones” tab in GitHub Issues.
![image](https://github.com/user-attachments/assets/75fcf8b6-f8c9-422b-9576-34e394609ea0)
   - Click “New Milestone” and name it based on the sprint, e.g., "Sprint 1."
![image](https://github.com/user-attachments/assets/cfaaee9e-97bd-4e64-80fa-62efeca8d143)
   - Set a due date to define the sprint timeline, then click “Create Milestone.”
![image](https://github.com/user-attachments/assets/0142105b-0912-4072-a2ce-26928c5aa32f)

2. **Adding Issues to a Milestone**:
   - Go to each issue you want to add to the sprint and select the Milestone dropdown to choose the relevant sprint.
![image](https://github.com/user-attachments/assets/93861a31-b129-4e20-b068-02b704f3a436)

   - You can track the progress of each sprint directly in the Milestone view.
![image](https://github.com/user-attachments/assets/a0c14cc2-e103-489b-9332-9b4215f64a71)

___

## Section 2: Creating Issues Using Templates

# Creating a New Issue in GitHub

Follow these steps to create a new issue and prepare it for Agile tracking:

## Step 1: Create a New Issue
1. **Go to the Issues Tab**: Navigate to the "Issues" section in the GitHub repository.
![image](https://github.com/user-attachments/assets/0d5d7e87-daf5-4492-af21-4464f5d34810)

2. **Click on "New Issue"**: Select “New Issue” to start creating a new item.
![image](https://github.com/user-attachments/assets/449da4b4-13e4-40b8-9dc2-c63207e26760)

## Step 2: Fill Out Issue Details
1. **Title**: Give the issue a clear, descriptive title.
2. **Description**: Add a detailed description, using the appropriate issue template (see Sections 4 and 5 of this page):
   - For features, use the **User Story** template.
   - For bugs, use the **Bug Report** template.

## Step 3: Set Initial Fields
1. **Milestones**: In the “Milestone” dropdown, select **Backlog** to categorize the issue as a task that hasn’t yet been assigned to a sprint.

![image](https://github.com/user-attachments/assets/24f460cf-3ef2-4738-a762-fc8411e695b3)

2. **Assignee**: Leave the issue assigned to **No one** until it's ready to be moved to a sprint.

![image](https://github.com/user-attachments/assets/e347d0e9-1291-4e9a-af14-c14c40ab394b)

3. **Feature Tag**: On the right sidebar, select the appropriate feature tag (e.g., `Feature: Database`, `Feature: Game Page`) that corresponds with this story’s functionality.

![image](https://github.com/user-attachments/assets/7033417d-68ef-4090-85bd-9751b676e669)

4. **State**: Set the state to **To Do** by adding the `State: To Do` tag.\

![image](https://github.com/user-attachments/assets/c55b98f0-76b7-482e-bf76-e93102ff5391)

5. **Story Points**: Set the **Story Points** tag to **SP: UNSIZED** until the issue is moved to a sprint

![image](https://github.com/user-attachments/assets/5d16addf-2818-4305-9ee0-d101f093fe41)

6. Priority: Set the priority to **Priority: Normal** for most stories. 

![image](https://github.com/user-attachments/assets/ce9482ad-0977-4db3-8846-6115f3a819bb)

7.) Preview the issue to ensure that the markdown is formatted correctly.
![image](https://github.com/user-attachments/assets/0a5f5158-91ad-4f5e-8d2d-e82caa5ebd58)

6. **Create**: Once all the fields are set, click **Submit New Issue**.
![image](https://github.com/user-attachments/assets/32e53547-1907-4c27-8849-a2abfef00b18)

___


# Section 3: Moving an Issue into a Sprint

When an issue is ready to be included in an upcoming sprint, follow these steps:

1. **Assign a Team Member**: Open the issue
![image](https://github.com/user-attachments/assets/54448e8b-aa49-4c08-8211-583837e755e5)

2. Then, select an **Assignee** from your team, assigning it to a specific team member responsible for the task.

![image](https://github.com/user-attachments/assets/410f3378-f8d0-4ece-b7ef-7fbd5d531cd2)

3. **Set Story Points**: Determine the story points for this issue, remove the **SP: UNSIZED** tag, then add the appropriate **Story Points** tag (e.g., `SP: 1`, `SP: 2`).

![image](https://github.com/user-attachments/assets/ebb395ed-2259-4d7a-ada2-832f82ae81b6)

4. **Update Milestone**: Change the **Milestone** field from "Backlog" to the **current sprint milestone**.

![image](https://github.com/user-attachments/assets/c671ad98-0e2b-49bb-a6a1-3f7193ec0fbd)

5. **Update State if Needed**: Confirm the issue is still marked as `State: To Do` or update to `State: In Progress` if work has started.

6. Make sure the story is added to the project:

![image](https://github.com/user-attachments/assets/a6b70f5c-58ea-4996-a657-1bf67221d6f8)

___


### Section 4: User Stories Template
When creating a new user story, use the following template for consistency:

```markdown
### User Story (for Feature Requests)
**As a** [role]  
**I want** [feature or function]  
**So that** [benefit or value]  

*Example:*  
_As a user, I want to be able to filter search results by date, so that I can quickly find the latest content._
```

1. **Tag the Issue**: Apply the relevant `Feature` tag (e.g., `Feature: Database` or `Feature: Game Page`).
2. **Assign Story Points**: Add the appropriate `SP: [value]` tag (e.g., `SP: 3`) to estimate effort.

___

### Section 5: Bug Reports Template
For bug-related issues, follow this structured template:

```markdown
<!-- https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository -->
---
### Summary
<!-- Briefly describe the issue or feature request. -->

---

### Steps to Reproduce (for Bug Reports)
1. **Step One:** 
2. **Step Two:** 
3. **Step Three:** 

**Expected Behavior:**
<!-- What should happen? -->

**Actual Behavior:**
<!-- What actually happens? -->

### Screenshots/Logs
<!-- If applicable, add screenshots, error logs, or other information to help illustrate the problem. -->

### Additional Context
<!-- Add any other context about the issue here (e.g., operating system, browser version, dependency versions). -->

---

### Issue Type
- [ ] 🐛 Bug Report
- [ ] 🚀 Feature Request
- [ ] 📝 Documentation Improvement
- [ ] 💬 General Feedback/Other

### Checklist
- [ ] I have checked for similar issues.
- [ ] I have provided steps to reproduce (for bugs).
- [ ] I have attached relevant screenshots/logs (if applicable).
- [ ] I have marked my issue type correctly.
```

1. **Tag the Issue**: Use `type: bug` or any other relevant `type` tag.
2. **Add Priority**: Add `Priority: High`, `Priority: Normal`, or `Priority: Low` based on urgency.

___

## Section 6: Tracking Progress and Updating Issues
- **Update State**: Change issue state tags (e.g., `State: In Progress`, `State: Complete`) as the team works through each sprint.
- **Use Comments for Updates**: Add comments to issues for significant updates or link related issues in comments.

___

## Section 7: Additional Tips
- **Categorize Issues by Feature**: Use the feature tags you’ve created (e.g., `Feature: Landing Page`, `Feature: User Profile Page`) to group related user stories and bugs. To create a new feature, simply create a new tag formatted in teh same way as the others (e.g., `Feature: Feature Name`).
- **Monitor Sprint Progress**: Regularly check the Milestone page to see which issues are completed and which remain open, adjusting priorities as needed.
  