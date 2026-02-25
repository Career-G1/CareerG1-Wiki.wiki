Example 1 — Student Flow (Engineering Profile)[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=example-1-%E2%80%94-student-flow-(engineering-profile))
=================================================================================================================================================================================================

Student Flow[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=student-flow)
---------------------------------------------------------------------------------------------------------------------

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

Student Completes Quiz[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=student-completes-quiz)
-----------------------------------------------------------------------------------------------------------------------------------------

Incoming payload to Orchestrator:
{  
"student_id": "S123",  
"quiz_completed": true,  
"answers": {...}  
}

* * *

Agent 6 — Step 1: Detect Flow[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-1%3A-detect-flow)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

Orchestrator logic:
flow_type = "student"

* * *

Agent 6 — Step 2: Call Assessment Agent[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-2%3A-call-assessment-agent)
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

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

Agent 6 — Step 3: Call Career Matching Agent[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-3%3A-call-career-matching-agent)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Career agent returns:
{  
"top_career": "Software Engineer",  
"confidence": 0.91  
}

* * *

Agent 5 — Step 4: Generate Roadmap (Template-Based)[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-5-%E2%80%94-step-4%3A-generate-roadmap-(template-based))
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Internal Template Loaded[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=internal-template-loaded)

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

Agent 5 — Step 6: Final Roadmap Output[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-5-%E2%80%94-step-6%3A-final-roadmap-output)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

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

Agent 6 — Step 7: Return to Dashboard[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-7%3A-return-to-dashboard)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Student dashboard shows roadmap.

Example 2 — Parent Flow[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=example-2-%E2%80%94-parent-flow)
===================================================================================================================================================

Parent Flow[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=parent-flow)
-------------------------------------------------------------------------------------------------------------------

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

Parent Enters Marks[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=parent-enters-marks)
-----------------------------------------------------------------------------------------------------------------------------------

{  
"student_id": "S555",  
"biology": 89,  
"science": 86,  
"math": 62,  
"parent_income": 300000  
}

* * *

Agent 6 — Step 1: Detect Flow[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-1%3A-detect-flow)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

flow_type = "parent"

* * *

Agent 6 — Step 2: Call Eligibility Agent[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-2%3A-call-eligibility-agent)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Output:
{  
"eligible_streams": ["Healthcare", "Life Sciences"],  
"marks_strength": "Biology Strong"  
}

* * *

Agent 6 — Step 3: Call Financial Agent[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-3%3A-call-financial-agent)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Output:
{  
"affordability": "Govt colleges strongly recommended",  
"estimated_budget_band": "Low–Moderate"  
}

* * *

Agent 5 — Step 4: Load Career Template[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-5-%E2%80%94-step-4%3A-load-career-template)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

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

Agent 5 — Step 6: Final Roadmap[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-5-%E2%80%94-step-6%3A-final-roadmap)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------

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

Agent 6 — Step 7: Send to Parent Dashboard[](https://dev.azure.com/Careerg1/CareerG1/_wiki/wikis/CareerG1.wiki/26/ADK-Examples?anchor=agent-6-%E2%80%94-step-7%3A-send-to-parent-dashboard)
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Parent sees:
*   Career path
    
*   Duration
    
*   Affordability guidance