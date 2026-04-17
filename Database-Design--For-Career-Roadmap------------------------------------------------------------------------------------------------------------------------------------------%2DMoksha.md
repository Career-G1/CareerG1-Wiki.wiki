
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
  
    year_of_passing INT  
);