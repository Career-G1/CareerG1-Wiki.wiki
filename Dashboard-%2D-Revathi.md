Application Flow Wiki
=====================

This document explains the full flow of the application using the screenshots provided. Each step describes what happens when the user interacts with the system.

* * *

**1. Landing Page – Role Selection**
------------------------------------

This is the first page the user sees when they visit the application.
**Screenshot:**
![Screenshot (1).png](/.attachments/Screenshot%20(1)-e6b2a764-1e94-4ddb-b2ff-15428fb5007b.png)

### **Description:**

*   The user is prompted to **Sign in**.
    
*   They must choose whether they are a **Student** or a **Parent**.
    
*   Clicking a role moves them to the respective Google Sign‑In screen.
    

* * *

**2. Student Role Selected – Google Sign-In Displayed**
-------------------------------------------------------

After clicking **Student**, Google Sign-In button appears.
**Screenshot:**
![Screenshot (2).png](/.attachments/Screenshot%20(2)-26149590-3b99-4f82-bb8f-5a179c28575d.png)

### **Description:**

*   Student button turns blue (active state).
    
*   A **Sign in with Google** button becomes visible.
    
*   User must sign in to proceed to the student dashboard.
    

* * *

**3. Google Account Selection Screen**
--------------------------------------

User chooses a Google account to authenticate.
**Screenshot:**
![Screenshot (3).png](/.attachments/Screenshot%20(3)-a3a4176f-a710-42c2-986e-48f3c325e839.png)
### **Description:**

*   Google popup appears to select or add an account.
    
*   Once the user selects an account, authentication completes and the app redirects.
    

* * *

**4. Student Dashboard**
------------------------

When Google Sign-In succeeds, the user is redirected to the **Student Dashboard**.
**Screenshot:**
![Screenshot (4).png](/.attachments/Screenshot%20(4)-5efc5a02-7c56-40db-916a-a3a986000db5.png)
### **Features:**

*   **Take Assignment** button.
    
*   **Choose Career** dropdown (e.g., Engineering, Medical, etc.).
    
*   **Assignment Status** button.
    
*   **Logout** button to return to the landing page.
    

* * *

**5. Parent Role Selected – Google Sign-In Displayed**
------------------------------------------------------

When the user selects **Parent**, the Google Sign-In button appears similar to the student flow.
**Screenshots:**
![Screenshot (5).png](/.attachments/Screenshot%20(5)-e102d4c1-ad8a-4e70-90af-8f23f97d441a.png)![Screenshot (6).png](/.attachments/Screenshot%20(6)-f8eeea87-35ab-4c41-8cda-6e9e74a3aac2.png)

### **Description:**

*   Parent button becomes active.
    
*   User must authenticate using Google.
    

* * *

**6. Parent Dashboard**
-----------------------

After signing in, the user reaches the parent dashboard.
**Screenshot:**
![Screenshot (7).png](/.attachments/Screenshot%20(7)-c3469d5b-1b4f-4bf5-8bd3-33f4877c656f.png)
### **Features:**

*   Input fields for **Marks** and **Rank**.
    
*   **Choose Career** dropdown.
    
*   **View Performance** button.
    
*   **Download Report** button.
    
*   **Logout** button to return to the main screen.
    

* * *

**7. Logout – Return to Landing Page**
--------------------------------------

After clicking logout from any dashboard, the user is returned to the landing page.
**Screenshot:**
![Screenshot (8).png](/.attachments/Screenshot%20(8)-d4eae881-84db-4704-9f4c-650bce92e977.png)

### **Description:**

*   User is again asked to select **Student** or **Parent**.
    
*   Session resets.
    

**Overall Flow Summary**
========================

1.  User visits app → **Landing Page**.
    
2.  User selects **Student** or **Parent**.
    
3.  Google Sign-In button appears.
    
4.  User authenticates via Google.
    
5.  User is redirected:
    *   Student → **Student Dashboard**.
        
    *   Parent → **Parent Dashboard**.
        
6.  User performs actions (assignments / performance inputs).
    
7.  User logs out → returns to landing page.

![Overall Flow.png](/.attachments/Overall%20Flow-dfa1e29a-ef31-44c8-8bc1-88b460716382.png)
    

