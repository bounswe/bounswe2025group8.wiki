## 🧩 Attach Photo to Task




### 🎭 **Actors**

- **Registered User**: Murat Demir 
  - **Age**: 45  
  - **Location**: İzmir, Turkey  
  - **Job**: Accountant  
  - **Situation**: Murat’s kitchen sink pipe is leaking, and he needs urgent help from someone skilled in minor plumbing repairs. He wants to make the issue clearer by attaching a photo of the leak when creating his assistance request, hoping it attracts more suitable volunteers.  
  - **Goal**: Post a repair request with a photo attachment to quickly find a volunteer who can fix the leak.

---

### ✅ **Preconditions**

- Murat is a registered and logged-in user.  
- Murat has already taken a photo of the leaking pipe.  
- Murat has permission to upload files in the application.  
- The "Attach Photo" functionality is implemented according to [Task Creation & Management 1.1.8.5](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#task-creation-and-management).

---

### 🧭 **Main Flow (Steps)**

1. Murat navigates to the **"Create Task"** page.  

2. Murat fills in the required fields:  
   - Title: "Urgent Kitchen Pipe Repair Needed"  
   - Description: "There is a severe leak under my kitchen sink. I need urgent help. I’ve attached a photo below."  
   - Category: Repairs  
   - Location: His apartment address (entered manually)  
   - Deadline: Same day evening  
   - Requirements: "Preferably someone experienced in minor plumbing."  
   - Urgency Level: High  
   - Volunteer Number: 1  

   ➡️ (Fulfills [1.1.3.5](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#registered-user), [1.1.8.1](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#task-creation-and-management) and [1.1.8.2](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#task-creation-and-management))

3. Murat clicks the **"Attach Photo"** button next to the description field and uploads the photo of the leaking pipe.  
   ➡️ (Fulfills [1.1.8.5](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#task-creation-and-management))

4. Murat clicks the **"Post Request"** button.

5. The system validates the form, saves the task with the attached photo, and displays a success message like "Your task has been successfully posted!"  
   ➡️ (Also triggers feed update [1.1.7.1](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#feed))

6. Volunteers browsing the feed see Murat’s task with the attached photo, making the problem clearer and increasing engagement.  
   ➡️ (Helps volunteers during task browsing [1.1.8.3](https://github.com/bounswe/bounswe2025group8/wiki/Requirements#task-creation-and-management))

---

### 🧾 **Postconditions / Outcome**

- ✅ Murat’s task request is successfully created and displayed in the community feed with the attached photo, making it easier for volunteers to understand the repair need.

---
