
Example 1 — Student Flow (Engineering Profile)
==============================================
Student Flow
------------

    Quiz Submitted
       ↓
    Assessment Agent
       ↓
    Career Matching Agent
       ↓
    Roadmap Agent
       ↓
    Dashboard Output
    

* * *
 Student Completes Quiz
----------------------------------

Incoming payload to Orchestrator:

{  
  "student_id": "S123",  
  "quiz_completed": true,  
  "answers": {...}  
}

* * *

 Agent 6 — Step 1: Detect Flow
--------------------------------

Orchestrator logic:

flow_type = "student"

* * *

 Agent 6 — Step 2: Call Assessment Agent
------------------------------------------

Assessment output:

{  
  "riasec_code": "IRA",  
  "quadrant": "Analytical Thinker",  
  "domain_scores": {  
    "TC": 42,  
    "ED": 40  
  }  
}

Orchestrator stores in context.

* * *

Agent 6 — Step 3: Call Career Matching Agent
-----------------------------------------------

Career agent returns:

{  
  "top_career": "Software Engineer",  
  "confidence": 0.91  
}

* * *

 Agent 5 — Step 4: Generate Roadmap (Template-Based)
------------------------------------------------------

### Internal Template Loaded

{  
  "career": "Software Engineer",  
  "stream": "Science PCM",  
  "degree": "B.Tech Computer Science",  
  "duration_years": 4,  
  "skills": [  
    "Python",  
    "Data Structures",  
    "Git",  
    "Web Development"  
  ],  
  "entrance_exams": ["JEE Main", "State CET"]  
}

Computed:

fit_reason = "Strong match with Analytical Thinker profile"

* * *

 Agent 5 — Step 6: Final Roadmap Output
-----------------------------------------

{  
  "career_title": "Software Engineer",  
  "recommended_stream": "Science PCM",  
  "degree": "B.Tech Computer Science",  
  "duration_years": 4,  
  "skills_to_learn": [  
    "Python",  
    "Data Structures",  
    "Git",  
    "Web Development"  
  ],  
  "fit_reason": "Strong match with Analytical Thinker profile",  
  "confidence": 0.91  
}

* * *

 Agent 6 — Step 7: Return to Dashboard
----------------------------------------

Student dashboard shows roadmap.




Example 2 — Parent Flow 
===============================================
Parent Flow
-----------

    Marks Entered
       ↓
    Eligibility Agent
       ↓
    Financial Agent
       ↓
    Roadmap Agent
       ↓
    Parent Dashboard

* * *

Parent Enters Marks
-------------------------------

{  
  "student_id": "S555",  
  "biology": 89,  
  "science": 86,  
  "math": 62,  
  "parent_income": 300000  
}

* * *

 Agent 6 — Step 1: Detect Flow
--------------------------------

flow_type = "parent"

* * *

 Agent 6 — Step 2: Call Eligibility Agent
-------------------------------------------

Output:

{  
  "eligible_streams": ["Healthcare", "Life Sciences"],  
  "marks_strength": "Biology Strong"  
}

* * *

 Agent 6 — Step 3: Call Financial Agent
-----------------------------------------

Output:

{  
  "affordability": "Govt colleges strongly recommended",  
  "estimated_budget_band": "Low–Moderate"  
}

* * *

 Agent 5 — Step 4: Load Career Template
-----------------------------------------

Template:

{  
  "career": "B.Sc Nursing",  
  "stream": "Science PCB",  
  "degree": "B.Sc Nursing",  
  "duration_years": 4,  
  "skills": [  
    "Patient Care",  
    "Basic Anatomy",  
    "Clinical Skills"  
  ]  
}




{  
  "marks_strength": "Biology Strong",  
  "affordability": "Govt colleges strongly recommended"  
}

* * *

 Agent 5 — Step 6: Final Roadmap
----------------------------------

{  
  "career_title": "B.Sc Nursing",  
  "recommended_stream": "Science PCB",  
  "degree": "B.Sc Nursing",  
  "duration_years": 4,  
  "skills_to_learn": [  
    "Patient Care",  
    "Basic Anatomy",  
    "Clinical Skills"  
  ],  
  "fit_reason": "Strong biology performance indicates good healthcare aptitude",  
  "financial_note": "Government colleges are recommended based on current budget."  
}

* * *

Agent 6 — Step 7: Send to Parent Dashboard
---------------------------------------------

Parent sees:
*   Career path
    
*   Duration
    
*   Affordability guidance