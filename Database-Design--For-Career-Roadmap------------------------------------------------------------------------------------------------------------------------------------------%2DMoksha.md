
## **This database is designed to:**
*   store complete student academic and personal details
*   capture assessment responses
*   calculate personality-based career insights
*   generate structured career roadmaps
*   support parent-driven decision inputs



 **1.Core Entities**
1.1 USERS (Authentication Layer)
==============================

**Stores all users in the system.**

**CREATE TABLE users** (  
    **user_id** UUID PRIMARY KEY,  
    **email** VARCHAR(255) UNIQUE NOT NULL,  
    **password_hash** TEXT NOT NULL,  
    **role** VARCHAR(20) CHECK (role IN ('student','parent','admin')),  
    **created_at** TIMESTAMP DEFAULT CURRENT_TIMESTAMP  
);

* * *

1.2 STUDENT_PROFILE (Main Student Table)
===========================================

This is your **central table (very important)**
Stores all major and minor student details.


     
  
    CREATE TABLE student_profile (  

    student_id UUID PRIMARY KEY,  
    user_id UUID REFERENCES users(user_id), 

    full_name VARCHAR(150),  
    gender VARCHAR(20),  
    date_of_birth DATE,  
  
    current_class VARCHAR(50), -- 10th, 12th, graduation  
    stream VARCHAR(50), -- Science, Commerce, Arts  
  
    school_name VARCHAR(255),  
    college_name VARCHAR(255),  
  
    Pincode TEXT,  
    city VARCHAR(100),  
    state VARCHAR(100),  
  
    interests TEXT, -- comma-separated or JSON  
    hobbies TEXT,  

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP  );


* * *

📊 1.3 STUDENT_ACADEMIC_RECORDS (Detailed Marks)
================================================

 **Stores** **all academic scores (flexible design)**
  
  
    

  
    CREATE TABLE student_academic_records (  

    record_id UUID PRIMARY KEY,  

    student_id UUID REFERENCES student_profile(student_id),

    education_level VARCHAR(50),     -- 10th, 12th, diploma, graduation  

    board VARCHAR(50), -- CBSE, ICSE, State  
  
    maths_score NUMERIC,  

    science_score NUMERIC,  

    biology_score NUMERIC,  

    english_score NUMERIC,  

    social_score NUMERIC,  
  
    overall_percentage NUMERIC,  
  
    year_of_passing INT  );


Note :- Here we can store multiple records per student/user

### This table is designed for multiple records per student

Example:

| student_id | education_level | year | percentage |
| --- | --- | --- | --- |
| S1 | 10th | 2020 | 85 |
| S1 | 12th | 2022 | 88 |
| S1 | Graduation | 2025 | 75 |



# **2** . **Parent_profile**

**Stores**:
  **Parent personal + financial + support capability info**
Used for:
*   financial guidance agent
*   college affordability
*   scholarship suggestions
## 2.1 Parent Dashboard



    CREATE TABLE parent_profile (

    parent_id UUID PRIMARY KEY,

    user_id UUID UNIQUE REFERENCES users(user_id),
    
    full_name VARCHAR(150),

    phone VARCHAR(20),
 
    email VARCHAR(255),

    occupation VARCHAR(100),

    annual_income NUMERIC,

    highest_education VARCHAR(100),

    city VARCHAR(100),

    state VARCHAR(100),

    willingness_for_loan BOOLEAN,   -- can take education loan

    preferred_budget_range VARCHAR(50), -- low / medium / high

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
2.2 PARENT_CHILD_MAPPING 
-------------------------------


  
    CREATE TABLE parent_child_mapping (  

    id UUID PRIMARY KEY,   

    parent_id UUID REFERENCES parent_profile(parent_id), 
  
    student_id UUID REFERENCES student_profile(student_id),  
    
    relationship_type VARCHAR(50), -- father/mother/guardian  
  
    is_primary BOOLEAN DEFAULT TRUE,  
  
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP  );



🔹 `annual_income`
------------------

**Used for:**  Scholarships + affordability + fee category

* * *

🔹 `willingness_for_loan`
-------------------------

**Used for:** Loan-based roadmap suggestions

* * *

🔹 `preferred_budget_range`
---------------------------

**Used for:** Govt vs Private vs B-category decision

* * *

🔹 `highest_education`
----------------------

**Used for:** Parent awareness level (optional future AI feature)