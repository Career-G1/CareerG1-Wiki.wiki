This database is designed to:
=============================

*   ✅ users (login & authentication)
*   ✅ student + parent registration
*   ✅ parent-student linking
*   ✅ academic + interests tracking
*   ✅ assessment + answers
*   ✅ scoring + results
*   ✅ career recommendation
*   ✅ roadmap generation

* * *

**1. Authentication Layer**

* * *

1.1 USERS (Authentication Table)
================================

Purpose
-------

Stores all platform login accounts.
Supports:
*   Student login
*   Parent login
*   Admin login
This is the central authentication table.

* * *



    CREATE TABLE users (  
    
    user_id UUID PRIMARY KEY,

    email VARCHAR(255) UNIQUE NOT NULL,

    password_hash TEXT NOT NULL,

    role VARCHAR(20)

    CHECK (role IN ('student','parent','admin')),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP );

* * *

Example
-------

| user_id | email | role |
| --- | --- | --- |
| U1 | sravya@gmail.com | student |
| U2 | ramesh@gmail.com | parent |

* * *

# **2. Student Module**

* * *

2.1 STUDENT_PROFILE (Main Student Table)
========================================

Purpose
-------

Stores all student personal details.
Used for:
*   student dashboard
*   assessment system
*   career recommendations
*   roadmap generation

This is the main student identity table.

* * *



    CREATE TABLE student_profile ( 
     
    student_id UUID PRIMARY KEY,

    user_id UUID UNIQUE

    REFERENCES users(user_id),

    full_name VARCHAR(150),

    gender VARCHAR(20),

    date_of_birth DATE,

    current_class VARCHAR(50),
    -- 10th / 12th / graduation

    stream VARCHAR(50),
    -- Science / Commerce / Arts

    school_name VARCHAR(255),

    college_name VARCHAR(255),

    pincode TEXT,

    city VARCHAR(100),

    state VARCHAR(100),

    interests TEXT,

    hobbies TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP );

* * *

Example
-------

| student_id | name | class | stream |
| --- | --- | --- | --- |
| S1 | Sravya | 12th | Science |

* * *

2.2 STUDENT_ACADEMIC_RECORDS
============================

Purpose
-------

Stores all academic marks.
Supports multiple records per student.
Used for:
*   eligibility checks
*   stream recommendations
*   financial planning
*   parent dashboard

* * *



    CREATE TABLE student_academic_records (
    
    record_id UUID PRIMARY KEY,

    student_id UUID  REFERENCES student_profile(student_id),

    education_level VARCHAR(50),
    -- 10th / 12th / diploma / graduation

    board VARCHAR(50),
    -- CBSE / ICSE / State

    maths_score NUMERIC,

    science_score NUMERIC,

    biology_score NUMERIC,

    english_score NUMERIC,

    social_score NUMERIC,

    overall_percentage NUMERIC,

    year_of_passing INT

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP );

* * *

Example
-------

| student_id | level | percentage |
| --- | --- | --- |
| S1 | 10th | 85 |
| S1 | 12th | 88 |

* * *

2.3 STUDENT_INTERESTS
=====================

Purpose
-------

Stores student interests separately.
Used for:
*   career matching
*   recommendation engine
*   roadmap personalization

* * *

* * *

3. Parent Module
================

* * *

3.1 PARENT_PROFILE
==================

Purpose
-------

Stores parent personal + financial details.
Used for:
*   financial guidance
*   affordability checks
*   scholarship suggestions
*   parent dashboard

* * *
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

    willingness_for_loan BOOLEAN,

    preferred_budget_range VARCHAR(50),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);


* * *

Important Fields
----------------

### `annual_income`

Used for:
*   scholarship eligibility
*   affordability calculation

* * *

### `willingness_for_loan`

Used for:
*   loan recommendations
*   EMI planning

* * *

### `preferred_budget_range`

Used for:
*   Govt / Private / B-category suggestions

* * *

3.2 PARENT_CHILD_MAPPING
========================

Purpose
-------

Links parent accounts with student accounts.
This table acts as a bridge between:

    parent_profile ↔ student_profile

Supports:
*   one parent → many students
*   one student → multiple parents/guardians

* * *

   CREATE TABLE parent_child_mapping (

    id UUID PRIMARY KEY,

    parent_id UUID REFERENCES parent_profile(parent_id),

    student_id UUID REFERENCES student_profile(student_id),

    relationship_type VARCHAR(50),

    is_primary BOOLEAN DEFAULT TRUE,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);


* * *

Example
=======

| parent | student | relationship |
| --- | --- | --- |
| Ramesh | Sravya | Father |
| Lakshmi | Sravya | Mother |