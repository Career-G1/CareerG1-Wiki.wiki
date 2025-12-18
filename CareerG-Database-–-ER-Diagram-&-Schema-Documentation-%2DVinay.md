   # Database Schema & ER Diagrams  
   
    
  
    
    ## ER Diagram (Logical View)
    
    ```mermaid
    erDiagram
        USERS ||--o{ STUDENT_PROFILES : "has"
        STUDENT_PROFILES ||--o{ TEST_SESSIONS : "completes"
        TEST_SESSIONS ||--o{ TEST_RESULTS : "generates"
        QUESTIONS ||--o{ QUESTION_OPTIONS : "has"
        QUESTIONS ||--o{ STUDENT_ANSWERS : "answered_in"
        TEST_SESSIONS ||--o{ STUDENT_ANSWERS : "contains"
        QUESTION_OPTIONS ||--o{ STUDENT_ANSWERS : "selected_as"
        TEST_RESULTS ||--o{ CAREER_RECOMMENDATIONS : "produces"
        CAREER_FIELDS ||--o{ CAREER_RECOMMENDATIONS : "recommended_in"
    

* * *

1. USERS Table
--------------

**Purpose:** Store all platform users (students, parents, counselors, admins)

    CREATE TABLE users (
        user_id INT PRIMARY KEY AUTO_INCREMENT,
        email VARCHAR(255) UNIQUE NOT NULL,
        password_hash VARCHAR(255) NOT NULL,
        full_name VARCHAR(255) NOT NULL,
        user_type ENUM('student', 'parent', 'counselor', 'admin') DEFAULT 'student',
        phone VARCHAR(20),
        date_of_birth DATE,
        profile_image_url VARCHAR(500),
        gender ENUM('male', 'female', 'other', 'prefer_not_to_say'),
        email_verified_at TIMESTAMP NULL,
        last_login_at TIMESTAMP NULL,
        timezone VARCHAR(50) DEFAULT 'UTC',
        is_active BOOLEAN DEFAULT TRUE,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
        deleted_at TIMESTAMP NULL
    );
    

**Relationships**
*   1 User → 1 Student Profile (One-to-One)
    

* * *

2. STUDENT_PROFILES Table
-------------------------

**Purpose:** Store student-specific academic and personal details

    CREATE TABLE student_profiles (
        student_id INT PRIMARY KEY AUTO_INCREMENT,
        user_id INT UNIQUE NOT NULL,
        current_education_level ENUM(
            'high_school',
            'undergraduate',
            'graduate',
            'working_professional'
        ),
        stream VARCHAR(100),
        year_of_study INT,
        interests TEXT,
        location VARCHAR(255),
        FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
    );
    

**Fields**
*   `student_id` – Primary Key
    
*   `user_id` – Foreign Key to `users`
    
*   `current_education_level` – Academic level
    
*   `stream` – Science / Commerce / Arts
    
*   `year_of_study` – Academic year
    
*   `interests` – Comma-separated interests
    
*   `location` – City/Region
    
**Relationships**
*   1 Student Profile → Many Test Sessions
    

* * *

3. QUESTIONS Table
------------------

**Purpose:** Store the 20 psychological assessment questions

    CREATE TABLE questions (
        question_id INT PRIMARY KEY AUTO_INCREMENT,
        question_text TEXT NOT NULL,
        sort_order INT DEFAULT 0,
        is_active BOOLEAN DEFAULT TRUE
    );
    

**Relationships**
*   1 Question → Many Question Options
    

* * *

4. QUESTION_OPTIONS Table
-------------------------

**Purpose:** Store answer options with weightages

    CREATE TABLE question_options (
        option_id INT PRIMARY KEY AUTO_INCREMENT,
        question_id INT NOT NULL,
        option_text VARCHAR(500) NOT NULL,
        option_value CHAR(1) NOT NULL, -- A, B, C, D
        weightage DECIMAL(5,2) NOT NULL, -- 1.0 to 4.0
        sort_order INT DEFAULT 0,
        FOREIGN KEY (question_id) REFERENCES questions(question_id) ON DELETE CASCADE
    );
    

### Sample Data (Question 1)

| option_id | option_value | option_text | weightage | sort_order |
| --: | --- | --- | --: | --: |
| 1 | A | Always teams | 4.0 | 1 |
| 2 | B | Mostly teams | 3.0 | 2 |
| 3 | C | Both equally | 2.0 | 3 |
| 4 | D | Prefer alone | 1.0 | 4 |
**Scoring Logic**
*   Higher weight = higher score
    
*   Total score = sum of all selected option weightages
    
*   Score Range: **20 – 80**
    

* * *

5. TEST_SESSIONS Table
----------------------

**Purpose:** Track each test attempt

    CREATE TABLE test_sessions (
        session_id INT PRIMARY KEY AUTO_INCREMENT,
        student_id INT NOT NULL,
        started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        completed_at TIMESTAMP NULL,
        status ENUM('in_progress', 'completed', 'abandoned') DEFAULT 'in_progress',
        total_duration_seconds INT,
        FOREIGN KEY (student_id) REFERENCES student_profiles(student_id)
    );
    

**Workflow**
1.  Test starts → `in_progress`
    
2.  Test completed → `completed`
    
3.  Results generated → `test_results`
    

* * *

6. STUDENT_ANSWERS Table
------------------------

**Purpose:** Store student answers per question per session

    CREATE TABLE student_answers (
        answer_id INT PRIMARY KEY AUTO_INCREMENT,
        session_id INT NOT NULL,
        question_id INT NOT NULL,
        selected_option_id INT NOT NULL,
        answered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        UNIQUE KEY unique_session_question (session_id, question_id),
        FOREIGN KEY (session_id) REFERENCES test_sessions(session_id) ON DELETE CASCADE,
        FOREIGN KEY (question_id) REFERENCES questions(question_id),
        FOREIGN KEY (selected_option_id) REFERENCES question_options(option_id)
    );
    

### Sample Data

| Question | Selected Option | Option Value | Weightage |
| --- | --- | --- | --- |
| Q1 | option_id:1 | A | 4.0 |
| Q2 | option_id:6 | B | 3.0 |
| … | … | … | … |
| Q20 | option_id:80 | C | 2.0 |
**Total Score Example:** `65.0`

* * *

7. TEST_RESULTS Table
---------------------

**Purpose:** Store calculated test scores and summaries

    CREATE TABLE test_results (
        result_id INT PRIMARY KEY AUTO_INCREMENT,
        session_id INT UNIQUE NOT NULL,
        student_id INT NOT NULL,
        total_score DECIMAL(10,2) NOT NULL,
        result_summary TEXT,
        generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (session_id) REFERENCES test_sessions(session_id),
        FOREIGN KEY (student_id) REFERENCES student_profiles(student_id)
    );
    

### Score Interpretation

| Score Range | Career Type |
| --- | --- |
| 20–35 | Practical / Technical |
| 36–50 | Balanced / Administrative |
| 51–65 | Creative / Social |
| 66–80 | Leadership / Entrepreneurial |

* * *

8. CAREER_FIELDS Table
----------------------

**Purpose:** Master list of career options

    CREATE TABLE career_fields (
        career_id INT PRIMARY KEY AUTO_INCREMENT,
        career_name VARCHAR(200) NOT NULL,
        description TEXT,
        required_score_range VARCHAR(50), -- e.g., "20-35"
        education_requirements TEXT,
        industry VARCHAR(100)
    );
    

### Sample Careers

| career_id | career_name | score_range | industry |
| --: | --- | --- | --- |
| 1 | Software Engineer | 51–65 | Technology |
| 2 | Data Analyst | 36–50 | Technology |
| 3 | Psychologist | 66–80 | Healthcare |
| 4 | Marketing Manager | 51–65 | Business |
| 5 | Civil Engineer | 20–35 | Engineering |

* * *

9. CAREER_RECOMMENDATIONS Table
-------------------------------

**Purpose:** Map test results to career suggestions

    CREATE TABLE career_recommendations (
        recommendation_id INT PRIMARY KEY AUTO_INCREMENT,
        result_id INT NOT NULL,
        career_id INT NOT NULL,
        match_percentage DECIMAL(5,2) NOT NULL,
        reasoning TEXT,
        recommended_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (result_id) REFERENCES test_results(result_id),
        FOREIGN KEY (career_id) REFERENCES career_fields(career_id)
    );
    

* * *

Complete System Workflow
------------------------

1.  **Student Signup**
    *   Record created in `users`
        
    *   Profile created in `student_profiles`
        
2.  **Student Takes Test**
    *   New entry in `test_sessions`
        
    *   Answers stored in `student_answers`
        
3.  **Result Generation**
    *   Score calculated
        
    *   Stored in `test_results`
        
    *   Career matches inserted into `career_recommendations`
        
4.  **Result Viewing**
    *   Student views score
        
    *   Sees ranked career recommendations with reasoning
        

* * *