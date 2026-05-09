📘 UI → Backend → Database Flow Documentation
=============================================

This document explains:
*   ✅ what happens on UI
*   ✅ what API gets called
*   ✅ what backend does
*   ✅ which table stores data
*   ✅ how data flows end-to-end

* * *

**🏁 COMPLETE FLOW OVERVIEW**

    Frontend UI
    ↓
    API Request
    ↓
    Backend Service / Agent
    ↓
    Database Tables
    ↓
    Results Returned
    ↓
    Dashboard UI

* * *

**USER REGISTRATION FLOW**

* * *

Student Registration
=======================

* * *

UI SIDE
=======

Student opens:

    /student/register

Form fields:
*   Full Name
*   Email
*   Password
*   Gender
*   Class
*   Stream
*   School
*   City
*   Interests

* * *

Example UI Input
================

    Name: SravyaEmail: sravya@gmail.comClass: 12thStream: Science

* * *

FRONTEND API CALL
=================

    POST /api/student/register

* * *

Payload Sent
============

    {  "full_name": "Sravya",  "email": "sravya@gmail.com",  "password": "123456",  "gender": "Female",  "current_class": "12th",  "stream": "Science",  "school_name": "ABC College",  "city": "Hyderabad",  "interests": "Coding,AI"}

* * *

BACKEND FLOW
============

Backend performs:

* * *

Step 1 → Create Login Account
-----------------------------

Stores into:

    users

* * *

SQL
---

    INSERT INTO users (    user_id,    email,    password_hash,    role)VALUES (    'U1',    'sravya@gmail.com',    'hashed_password',    'student');

* * *

Step 2 → Create Student Profile
-------------------------------

Stores into:

    student_profile

* * *

SQL
---

    INSERT INTO student_profile (    student_id,    user_id,    full_name,    gender,    current_class,    stream,    school_name,    city,    interests)VALUES (    'S1',    'U1',    'Sravya',    'Female',    '12th',    'Science',    'ABC College',    'Hyderabad',    'Coding,AI');

* * *

  Final Result
==============

Student account created successfully.

* * *

 PARENT REGISTRATION FLOW
============================

* * *

UI SIDE
=======

Parent opens:

    /parent/register

* * *

Form Fields
===========

*   Name
*   Email
*   Occupation
*   Income
*   Budget Preference
*   Loan Willingness

* * *

FRONTEND API
============

    POST /api/parent/register

* * *

Payload
=======

    {  "full_name": "Ramesh",  "email": "ramesh@gmail.com",  "occupation": "Teacher",  "annual_income": 600000,  "preferred_budget_range": "medium",  "willingness_for_loan": true}

* * *

BACKEND FLOW
============

* * *

Step 1 → Create Login
---------------------

Stored in:

    users

role:

    parent

* * *

Step 2 → Create Parent Profile
------------------------------

Stored in:

    parent_profile

* * *

SQL
---

    INSERT INTO parent_profile (    parent_id,    user_id,    full_name,    occupation,    annual_income,    preferred_budget_range)VALUES (    'P1',    'U2',    'Ramesh',    'Teacher',    600000,    'medium');

* * *
PARENT-STUDENT LINKING FLOW
===============================

* * *

UI SIDE
=======

Parent clicks:

    "Add Child"

* * *

Parent Enters
=============

    Student Email / Invite Code

Example:

    sravya@gmail.com

* * *

FRONTEND API
============

    POST /api/parent/link-child

* * *

Payload
=======

    {  "parent_id": "P1",  "student_email": "sravya@gmail.com",  "relationship_type": "Father"}

* * *

BACKEND FLOW
============

* * *

Step 1 → Find Student
---------------------

Backend searches:

    SELECT sp.student_idFROM student_profile spJOIN users uON sp.user_id = u.user_idWHERE u.email = 'sravya@gmail.com';

* * *

Step 2 → Create Mapping
-----------------------

Stored into:

    parent_child_mapping

* * *

SQL
---

    INSERT INTO parent_child_mapping (    id,    parent_id,    student_id,    relationship_type)VALUES (    'PCM1',    'P1',    'S1',    'Father');

* * *

Final Result
==============

Parent and student now connected.

* * *

STUDENT ACADEMIC RECORD FLOW
================================

* * *

UI SIDE
=======

Student enters:
*   10th marks
*   12th marks
*   Board
*   Year

* * *

FRONTEND API
============

    POST /api/student/academic-record

* * *

Payload
=======

    {  "student_id": "S1",  "education_level": "12th",  "board": "State",  "maths_score": 95,  "science_score": 90,  "overall_percentage": 91}

* * *

BACKEND FLOW
============

Stored into:

    student_academic_records

* * *

ASSESSMENT FLOW
===================

* * *

UI SIDE
=======

Student clicks:

    "Start Assessment"

* * *

FRONTEND API
============

    POST /api/assessment/start

* * *

BACKEND FLOW
============

Creates record in:

    assessments

* * *

SQL
---

    INSERT INTO assessments (    assessment_id,    student_id,    status,    started_at)VALUES (    'A1',    'S1',    'in_progress',    NOW());

* * *

QUESTIONS DISPLAY FLOW
======================

* * *

Backend Fetches
===============

From:

    questions_masterquestion_options

* * *

UI Example
==========

    Q1. Do you enjoy solving technical problems?○ Yes○ No

* * *

STUDENT ANSWER FLOW
===================

* * *

FRONTEND API
============

    POST /api/assessment/answer

* * *

Payload
=======

    {  "assessment_id": "A1",  "question_id": 1,  "option_id": 2}

* * *

BACKEND STORES
==============

Into:

    student_answers

* * *

SQL
===

    INSERT INTO student_answers (    answer_id,    assessment_id,    question_id,    option_id)VALUES (    'ANS1',    'A1',    1,    2);

* * *

SCORE CALCULATION FLOW
==========================

* * *

BACKEND LOGIC
=============

Backend joins:

    student_answers    ↓questions_master    ↓question_options

* * *

Calculates
==========

    TC = 12BM = 8HS = 5

Then generates:

    RIASEC = IRAQuadrant = Analytical Thinker

* * *

STORES INTO
===========

    assessment_results

* * *

SQL
===

    INSERT INTO assessment_results (    result_id,    assessment_id,    student_id,    riasec_code,    quadrant,    total_score)VALUES (    'R1',    'A1',    'S1',    'IRA',    'Analytical Thinker',    72);

* * *

CAREER RECOMMENDATION FLOW
==============================

* * *

BACKEND CAREER AGENT
====================

Reads:

    assessment_results

Matches:
*   RIASEC
*   scores
*   domains

* * *

Example Careers
===============

    Software EngineerData ScientistAI Engineer

* * *

STORES INTO
===========

    career_recommendations

* * *

SQL
===

    INSERT INTO career_recommendations (    recommendation_id,    result_id,    career_id,    match_score,    rank)VALUES (    'CR1',    'R1',    'C1',    92,    1);

* * *

ROADMAP FLOW
================

* * *

BACKEND ROADMAP ENGINE
======================

Reads:

    career_recommendations

Fetches roadmap from:

    career_roadmap_templateroadmap_steps

* * *

Example UI Output
=================

    Step 1 → Choose PCMStep 2 → Complete B.TechStep 3 → Learn DSAStep 4 → Build Projects

* * *

STORES INTO
===========

    user_roadmap

* * *

DASHBOARD FLOW
==================

* * *

Student Dashboard
====================

Frontend calls:

    GET /api/student/dashboard

* * *

Backend Fetches
===============

    student_profile -> assessment_result -> scareer_recommendations -> user_roadmap
***
**🏁 FINAL END-TO-END FLOW**
===========================
***
UI Forms
    ↓
Frontend API Calls
    ↓
Backend Services / Agents
    ↓
Database Tables
    ↓
Assessment Intelligence
    ↓
Career Recommendation
    ↓
Roadmap Generation
    ↓
Dashboard Display