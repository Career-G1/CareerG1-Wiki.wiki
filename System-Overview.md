### **You have two dashboards**

### **Student Dashboard**

*   Student logs in
    
*   Takes your **20-question Career Discovery Quiz**
    
*   Quiz outputs:
    *   **Domain Scores** → (TC, BM, HS, CD, ED, MC)
        
    *   **RIASEC type**
        
    *   **Quadrant category**
        
    *   **Recommended career roadmap**
        
    *   **Time-to-complete qualification (years)**
        
    *   **Required skills**
        

* * *

### **Parent Dashboard**

*   Parent enters **marks**, board (CBSE/ICSE/State), class (after 12 and Graduation )
    
*   System outputs:
    *   **Career stream suggestions** (Science / Commerce / Arts / Vocational)
        
    *   **Career roadmap based on marks**
        
    *   **Financial guidance**:
        *   Govt colleges vs Pvt colleges (B-Category seats)
            
        *   Scholarships (India-specific)
            
        *   Loans + EMI friendly options
            
        *   Hostel/transport cost
            
    *   **What parents can support** (based on income)
        

* * *

 **2. Your Quiz → Domain → RIASEC Mapping**
============================================

Your 20 questions already map to **6 domains**:

| Domain Code | Meaning | Linked RIASEC Types |
| --- | --- | --- |
| **TC** | Technical | Investigative (I), Realistic (R) |
| **BM** | Business/Management | Enterprising (E), Conventional (C) |
| **HS** | Healthcare | Social (S), Investigative (I) |
| **CD** | Creative/Design | Artistic (A) |
| **ED** | Engineering/Development | Realistic (R), Investigative (I) |
| **MC** | Marketing/Communication | Enterprising (E), Social (S), Artistic (A) |

So after the quiz:
*   You calculate each domain score (0–50)
    
*   Convert domain → RIASEC weights
    
*   Pick top 2 or 3 RIASEC letters  
    Example:
    *   Technical 42 → I
        
    *   Engineering 40 → R
        
    *   Creative 20 → A  
        → Student RIASEC code = **IRA**
        

* * *

**3. How Your Quadrant System Works**
=======================================

Based on domain + RIASEC scores:

### **Quadrant 1 – Analytical Thinker**

High: TC, BM, ED  
RIASEC: I, R, C  
→ Data, Engineering, Research Careers

### **Quadrant 2 – Creative Builder**

High: CD, MC  
RIASEC: A, S  
→ Design, Media, UX, Branding Careers

### **Quadrant 3 – Social Helper**

High: HS, MC  
RIASEC: S, E  
→ Healthcare, Teaching, HR, Counseling

### **Quadrant 4 – Practical Doer**

High: ED, TC  
RIASEC: R  
→ Technician, Engineering, Operations
You will map students like this:  
**Quadrant = Highest Domain Pair + RIASEC score cluster**

* * *

**4. Final Career Roadmap Generation Logic**
==============================================

For every student, generate:

### **Step 1: Choose the Education Stream (after 10th or  after 12 and Graduation)**

Examples:
*   Engineering → **Science (PCM)**
    
*   Finance → **Commerce (Math optional)**
    
*   Design → **Arts / Any stream**
    
*   Marketing → **Any stream + communication skills**
    
*   Healthcare → **Science (PCB)**
    

### **Step 2: Show the Academic Time Duration**

Examples:
*   **B.Tech** → 4 years
    
*   **BBA** → 3 years
    
*   **MBBS** → 5.5 years
    
*   **B.Sc Nursing** → 4 years
    
*   **BA Design** → 4 years
    
*   **Mass Communication** → 3 years
    
You will include this in the roadmap.

* * *

### **Step 3: Show Career Path (with steps)**

Example for Software Engineer:
1.  Class 11–12: Science (PCM)
    
2.  B.Tech CSE – 4 years
    
3.  Learn DSA, Full Stack
    
4.  Internships
    
5.  GitHub Profile
    
6.  Apply for developer roles
    

* * *

### **Step 4: Show Skill Roadmap**

Based on quadrant + RIASEC.
Technical (I/R):
*   Python
    
*   Algorithms
    
*   Cloud
    
*   APIs
    
Creative (A):
*   UI/UX tools
    
*   Figma
    
*   Typography
    
Business (E/C):
*   Excel
    
*   Marketing Analytics
    
*   Strategy
    
Healthcare (S):
*   Patient care
    
*   Anatomy basics
    

* * *

 **5. Parent Dashboard → How Marks Influence Path**
====================================================

Parents enter:
*   Maths %
    
*   Science %
    
*   English %
    
*   Languages
    
*   Social Studies
    
*   Class
    

### **System Outputs:**

Example:
*   If Maths > 85 & Science > 80 → suggest **Engineering/Data**
    
*   If Bio > 85 → suggest **Healthcare**
    
*   If English > 80 & Social > 75 → suggest **Humanities/Legal/Marketing**
    
*   If Art/Design marks high → suggest **Creative**
    
You combine:
*   Parent marks (Enter percentage/ Marks for after 10+12)
    
*   Student RIASEC
    
*   Student domain scores
    
Final career roadmap is intersection of all three.

* * *

**6. Financial Guidance Model (India Specific)**
==================================================

### **You must include these in parent output:**

### **1. Govt Seats**

*   Merit-based
    
*   Low fees (₹10k–₹80k per year)
    

### **2. Private College A Category**

*   Tuition ~₹80k–₹2L/year
    

### **3. B-Category Seats (Management Quota)**

*   Higher cost (₹3L–₹5L/year)
    
*   Needed when:
    *   Student rank is low
        
    *   Marks are average
        
    *   Want top colleges without entrance score
        

### **4. Scholarships**

Show these:
*   National Scholarship Portal (NSP)
    
*   EAMCET/TSICET rank scholarships
    
*   JEE rank scholarships
    
*   State-level backward class scholarships
    
*   Income-based scholarships (<₹2L/yr income)
    

### **5. Loans & EMI**

Suggest:
*   SBI Education Loan
    
*   HDFC Credila
    
*   Govt interest subsidy scheme
    

* * *

**7. Free LLM + Qdrant Integration (Simple Explanation)**
===========================================================

### **Your Flow:**

1.  Student takes quiz
    
2.  Domain → RIASEC → Quadrant
    
3.  Convert the entire result into text
    
4.  Send text as embeddings into Qdrant
    
5.  Query similar profiles
    
6.  Retrieve top 10 career matches
    
7.  Free LLM generates final roadmap
    

### **Free LLMs you can use**

*   **Llama 3.1 8B (free on Ollama)**
    
*   **Gemma 2B/7B (free)**
    
*   **Mistral 7B**
    
LLM Tasks:
*   Analyze quiz
    
*   Interpret marks
    
*   Generate a personalized roadmap
    
*   Build financial guidance
    
*   Explain duration of study
    

* * *

**8. End-to-End System Flow (Very Clear)**
============================================

### **Student Side**

1.  Login
    
2.  Take 20-question assessment
    
3.  Domain scores + RIASEC generated
    
4.  Quadrant assigned
    
5.  Qdrant fetch top career matches
    
6.  LLM generates career roadmap
    
7.  Show:
    *   Degree path (with years)
        
    *   Skills to learn
        
    *   Courses to take
        
    *   Job opportunities
        

* * *

### **Parent Side**

1.  Enter marks + income
    
2.  System generates:
    *   Stream suggestion
        
    *   Career possibilities
        
    *   Govt vs Private vs B-cat options
        
    *   Scholarships
        
    *   State/city college recommendations
        
3.  Shows roadmap that fits:
    *   Budget
        
    *   Student interests
        
    *   Student ability