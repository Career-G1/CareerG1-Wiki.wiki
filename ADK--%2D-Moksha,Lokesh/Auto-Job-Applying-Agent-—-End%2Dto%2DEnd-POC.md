
### Implementation Plan · Working Architecture · v1.0

> **Stack Decision:** Playwright ✅ · LangGraph · LangChain · LangSmith · FastAPI · PostgreSQL (Docker)

* * *

📋 Table of Contents
--------------------

| # | Section |
| --- | --- |
| 1 | [Tool Decisions — Why Playwright Wins](https://claude.ai/new?incognito#1-tool-decisions--why-playwright-wins) |
| 2 | [System Overview](https://claude.ai/new?incognito#2-system-overview) |
| 3 | [Architecture & Flow](https://claude.ai/new?incognito#3-architecture--flow) |
| 4 | [Agent Specifications](https://claude.ai/new?incognito#4-agent-specifications) |
| 5 | [Playwright Browser Layer](https://claude.ai/new?incognito#5-playwright-browser-layer) |
| 6 | [Resume Intelligence Layer](https://claude.ai/new?incognito#6-resume-intelligence-layer) |
| 7 | [Job Matching Engine](https://claude.ai/new?incognito#7-job-matching-engine) |
| 8 | [FastAPI Backend](https://claude.ai/new?incognito#8-fastapi-backend) |
| 9 | [PostgreSQL Schema (Docker)](https://claude.ai/new?incognito#9-postgresql-schema-docker) |
| 10 | [Anti-Detection Strategy](https://claude.ai/new?incognito#10-anti-detection-strategy) |
| 11 | [Project Structure](https://claude.ai/new?incognito#11-project-structure) |
| 12 | [Docker Setup](https://claude.ai/new?incognito#12-docker-setup) |
| 13 | [Phased POC Roadmap](https://claude.ai/new?incognito#13-phased-poc-roadmap) |
| 14 | [Environment Variables](https://claude.ai/new?incognito#14-environment-variables) |

* * *

1. Tool Decisions — Why Playwright Wins
---------------------------------------

### 🔬 Option Comparison Matrix

    ╔═══════════════╦══════════════════╦══════════════════╦═══════════════════╗
    ║  Criteria     ║   Playwright     ║   Browserbase    ║   OpenHands       ║
    ╠═══════════════╬══════════════════╬══════════════════╬═══════════════════╣
    ║ POC speed     ║  ⚡ Fastest       ║  ⚡ Fast          ║  🐢 Slow setup    ║
    ║ Local dev     ║  ✅ Full local    ║  ❌ Cloud only    ║  ✅ Local         ║
    ║ Form filling  ║  ✅ Excellent     ║  ✅ Excellent     ║  ⚠️  LLM-driven  ║
    ║ Cost          ║  🆓 Free          ║  💵 Paid cloud    ║  🆓 Free (self)  ║
    ║ Anti-detect   ║  ⚠️  DIY           ║  ✅ Built-in      ║  ⚠️  Varies      ║
    ║ Python SDK    ║  ✅ First-class   ║  ✅ Available     ║  ✅ Yes          ║
    ║ LangChain     ║  ✅ Native tools  ║  ✅ Integration   ║  ✅ Yes          ║
    ║ Scale (prod)  ║  ⚠️  Manual        ║  ✅ Auto-scale    ║  ⚠️  Limited     ║
    ║ Stealth       ║  ✅ playwright-  ║  ✅ Built-in      ║  🚫 N/A          ║
    ║               ║     stealth      ║                  ║                   ║
    ╠═══════════════╬══════════════════╬══════════════════╬═══════════════════╣
    ║  POC VERDICT  ║  ✅ CHOSEN       ║  Phase 2 upgrade ║  Not suitable    ║
    ╚═══════════════╩══════════════════╩═══════════════════╩══════════════════╝
    

### 📦 career-ops vs Custom Build

    career-ops (github.com/santifer/career-ops)
      ├── ✅ Job search automation patterns
      ├── ✅ Good reference architecture
      ├── ❌ Limited to specific job boards
      ├── ❌ No LLM-based matching
      └── ❌ No resume intelligence
    
    Our Custom Build (inspired by career-ops)
      ├── ✅ Multi-board support (LinkedIn, Indeed, Glassdoor)
      ├── ✅ LLM resume ↔ job description matching
      ├── ✅ LangGraph orchestration with retries
      ├── ✅ PostgreSQL tracking + audit trail
      └── ✅ FastAPI dashboard API
    

> **Decision:** Use Playwright as the browser automation core. Adopt career-ops patterns for job board scraping logic. Build our own LangGraph orchestrator on top.

* * *

2. System Overview
------------------

An **autonomous multi-agent pipeline** that takes a PDF resume, finds matching jobs across multiple platforms, ranks them by fit, and submits applications — all while tracking every action in PostgreSQL.

### 🎯 What the System Does

    ╔══════════════════════════════════════════════════════════════╗
    ║  INPUT: PDF Resume + Job Preferences                         ║
    ║  ↓                                                           ║
    ║  1. Parse resume → structured profile (skills, experience)   ║
    ║  2. Search jobs → LinkedIn, Indeed, Glassdoor                ║
    ║  3. Screen jobs → LLM match score vs resume                  ║
    ║  4. Apply → auto-fill forms via Playwright                   ║
    ║  5. Track → store every action in PostgreSQL                 ║
    ║  ↓                                                           ║
    ║  OUTPUT: Applications submitted + dashboard report           ║
    ╚══════════════════════════════════════════════════════════════╝
    

* * *

3. Architecture & Flow
----------------------

### 🗺️ High-Level Architecture

    graph TB
        subgraph INPUT["📥 Input Layer"]
            PDF["PDF Resume"]
            PREF["Job Preferences\n(title, location, salary)"]
        end
    
        subgraph API["⚡ FastAPI"]
            EP1["POST /api/v1/start-campaign"]
            EP2["GET  /api/v1/applications"]
            EP3["GET  /api/v1/campaign/{id}/status"]
            EP4["POST /api/v1/resume/parse"]
        end
    
        subgraph ORCH["🧠 LangGraph Orchestrator"]
            OA["Campaign Orchestrator\nstate graph · routing · retry"]
        end
    
        subgraph AGENTS["🤖 Agent Layer"]
            RP["Agent 1\nResume\nParser"]
            JS["Agent 2\nJob\nSearcher"]
            SC["Agent 3\nJob\nScreener"]
            AP["Agent 4\nApplication\nFiller"]
            TR["Agent 5\nApplication\nTracker"]
        end
    
        subgraph BROWSER["🌐 Playwright Browser Layer"]
            LI["LinkedIn\nScraper"]
            IN["Indeed\nScraper"]
            GL["Glassdoor\nScraper"]
            FILL["Form Filler\n+ Submitter"]
        end
    
        subgraph DATA["🗄️ PostgreSQL (Docker)"]
            T1["resumes"]
            T2["job_listings"]
            T3["applications"]
            T4["campaigns"]
            T5["cover_letters"]
        end
    
        subgraph OBS["📊 LangSmith"]
            LS["Tracing · Evals\nPrompt versions"]
        end
    
        PDF & PREF --> EP1
        EP1 --> OA
        OA --> RP --> JS --> SC --> AP --> TR
        JS --> LI & IN & GL
        AP --> FILL
        TR --> DATA
        RP & SC & AP --> DATA
        OA --> LS
    
        style INPUT   fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style API     fill:#E6F1FB,stroke:#378ADD,color:#042C53
        style ORCH    fill:#FAEEDA,stroke:#BA7517,color:#412402
        style AGENTS  fill:#E1F5EE,stroke:#1D9E75,color:#04342C
        style BROWSER fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style DATA    fill:#EAF3DE,stroke:#639922,color:#173404
        style OBS     fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    

* * *

### 🔗 LangGraph Campaign State Graph

    flowchart TD
        START(["▶ START"])
        RP["Resume Parser\nAgent"]
        JS["Job Searcher\nAgent"]
        SC{"Screener:\nMatch Score\n≥ threshold?"}
        AP["Application\nFiller Agent"]
        RT{"Apply\nResult?"}
        TR["Tracker\nAgent"]
        SK["Skip Job\n(log reason)"]
        RTY["Retry\n(max 2)"]
        END(["⏹ END\nReport Generated"])
    
        START --> RP
        RP --> JS
        JS -->|"for each job"| SC
        SC -->|"score ≥ 70"| AP
        SC -->|"score < 70"| SK
        AP --> RT
        RT -->|"success"| TR
        RT -->|"failed"| RTY
        RTY -->|"retry < 2"| AP
        RTY -->|"retry ≥ 2"| TR
        SK --> TR
        TR -->|"next job"| JS
        TR -->|"all done"| END
    
        style START  fill:#7F77DD,color:#fff
        style END    fill:#1D9E75,color:#fff
        style SC     fill:#FAEEDA,stroke:#BA7517,color:#412402
        style RT     fill:#FAEEDA,stroke:#BA7517,color:#412402
        style AP     fill:#E1F5EE,stroke:#1D9E75,color:#04342C
        style SK     fill:#FCEBEB,stroke:#E24B4A,color:#501313
        style RTY    fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
    

* * *

### 🔄 Full Application Sequence

    sequenceDiagram
        actor User
        participant API as FastAPI
        participant ORC as Orchestrator
        participant RP  as Resume Parser
        participant JS  as Job Searcher
        participant SC  as Job Screener
        participant AP  as Application Agent
        participant PW  as Playwright Browser
        participant DB  as PostgreSQL
        participant LS  as LangSmith
    
        User->>API: POST /start-campaign (resume PDF + prefs)
        API->>DB: INSERT campaign record
        API->>ORC: ainvoke(initial_state)
        ORC->>LS: Start root trace
    
        ORC->>RP: parse_resume(pdf_bytes)
        RP->>RP: LLM extract skills/experience/education
        RP-->>ORC: ResumeProfile (structured)
        ORC->>DB: INSERT resume record
    
        ORC->>JS: search_jobs(profile, preferences)
        JS->>PW: Launch browser (stealth mode)
        PW->>PW: Login → LinkedIn/Indeed
        PW->>PW: Scrape job listings (pagination)
        PW-->>JS: raw_jobs[]
        JS-->>ORC: JobListing[] (deduplicated)
        ORC->>DB: INSERT job_listings (bulk)
    
        loop For each job listing
            ORC->>SC: score_match(resume_profile, job_listing)
            SC->>SC: LLM: compare JD vs resume
            SC-->>ORC: MatchScore (0–100) + reasoning
    
            alt score >= 70
                ORC->>AP: apply(job_listing, resume_profile)
                AP->>PW: Navigate to application URL
                PW->>PW: Detect form fields
                AP->>AP: LLM: generate field answers
                PW->>PW: Fill form fields (human-like)
                PW->>PW: Upload resume PDF
                PW->>PW: Submit form
                PW-->>AP: submit_result (success/failed)
                AP->>AP: LLM: generate cover letter
                AP-->>ORC: ApplicationResult
            else score < 70
                ORC->>DB: INSERT skipped_application (reason)
            end
    
            ORC->>DB: UPDATE application status
        end
    
        ORC->>DB: UPDATE campaign (completed)
        ORC->>LS: End root trace
        ORC-->>API: CampaignResult (summary)
        API-->>User: 200 OK + report JSON
    

* * *

4. Agent Specifications
-----------------------

### 🟡 Orchestrator — Campaign Manager

    # graph/state.py
    from typing import TypedDict, Literal
    from pydantic import BaseModel
    
    class JobPreferences(BaseModel):
        job_titles:     list[str]     # ["Software Engineer", "Backend Developer"]
        locations:      list[str]     # ["Remote", "New York"]
        min_salary:     int | None
        job_type:       Literal["full-time","part-time","contract","internship"]
        experience_level: Literal["entry","mid","senior","lead"]
        blacklist_companies: list[str] = []
    
    class CampaignState(TypedDict):
        # ── Identity ─────────────────────────────────────────
        campaign_id:       str
        user_id:           str
        # ── Inputs ───────────────────────────────────────────
        resume_bytes:      bytes
        preferences:       JobPreferences
        # ── Agent outputs ────────────────────────────────────
        resume_profile:    ResumeProfile  | None
        job_listings:      list[JobListing]
        scored_jobs:       list[ScoredJob]
        applications:      list[ApplicationResult]
        # ── Control ──────────────────────────────────────────
        current_job_idx:   int
        errors:            list[str]
        retries:           dict[str, int]
        status:            Literal["running","completed","failed"]
    

* * *

### 🔵 Agent 1 — Resume Parser

    ┌─────────────────────────────────────────────────────────┐
    │  RESUME PARSER AGENT                                    │
    │  Mode: LLM extraction (Claude/GPT-4o) · PDF input      │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • PDF bytes           │  • Name, email, phone          │
    │  • Raw text (pdfminer) │  • Skills list (categorized)   │
    │                        │  • Work experience (structured)│
    │                        │  • Education history           │
    │                        │  • Summary / objective text    │
    │                        │  • Years of experience (calc)  │
    └─────────────────────────────────────────────────────────┘
    

    # agents/resume_parser.py
    from langchain_anthropic import ChatAnthropic
    from langchain_core.output_parsers import PydanticOutputParser
    from pdfminer.high_level import extract_text
    from langsmith import traceable
    
    class ResumeProfile(BaseModel):
        name:            str
        email:           str
        phone:           str | None
        location:        str | None
        summary:         str | None
        skills:          list[str]
        technical_skills:list[str]
        soft_skills:     list[str]
        experience:      list[WorkExperience]
        education:       list[Education]
        certifications:  list[str]
        languages:       list[str]
        years_exp:       float           # calculated
    
    class WorkExperience(BaseModel):
        company:    str
        title:      str
        start_date: str
        end_date:   str | None           # None = current
        description:str
        skills_used:list[str]
    
    class ResumeParserAgent(BaseAgent):
        name = "resume_parser"
    
        def __init__(self):
            self.llm    = ChatAnthropic(model="claude-sonnet-4-20250514")
            self.parser = PydanticOutputParser(pydantic_object=ResumeProfile)
    
        @traceable(name="resume_parser", run_type="chain")
        async def run(self, state: CampaignState) -> CampaignState:
            # Step 1: Extract raw text from PDF
            raw_text = extract_text(BytesIO(state["resume_bytes"]))
    
            # Step 2: LLM structured extraction
            prompt = ChatPromptTemplate.from_messages([
                ("system", RESUME_EXTRACTION_PROMPT),
                ("human", "Extract from this resume:\n\n{resume_text}\n\n{format_instructions}")
            ])
            chain   = prompt | self.llm | self.parser
            profile = await chain.ainvoke({
                "resume_text":        raw_text,
                "format_instructions": self.parser.get_format_instructions()
            })
            state["resume_profile"] = profile
            return state
    

* * *

### 🟢 Agent 2 — Job Searcher

    ┌─────────────────────────────────────────────────────────┐
    │  JOB SEARCHER AGENT                                     │
    │  Mode: Playwright browser automation                    │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Resume profile      │  • JobListing[] (deduped)      │
    │  • Job preferences     │  • Source platform per listing │
    │                        │  • Raw JD text                 │
    │                        │  • Application URL             │
    │                        │  • Required skills (parsed)    │
    └─────────────────────────────────────────────────────────┘
    

    # agents/job_searcher.py
    from playwright.async_api import async_playwright, Browser
    from langsmith import traceable
    
    class JobSearcherAgent(BaseAgent):
        name = "job_searcher"
        PLATFORMS = ["linkedin", "indeed"]   # glassdoor Phase 2
    
        @traceable(name="job_searcher", run_type="chain")
        async def run(self, state: CampaignState) -> CampaignState:
            prefs   = state["preferences"]
            profile = state["resume_profile"]
            all_jobs = []
    
            async with async_playwright() as pw:
                browser = await pw.chromium.launch(
                    headless=True,
                    args=STEALTH_ARGS     # see Anti-Detection section
                )
                ctx = await browser.new_context(**STEALTH_CONTEXT)
    
                for platform in self.PLATFORMS:
                    scraper = get_scraper(platform, ctx)
                    jobs    = await scraper.search(
                        queries  = prefs.job_titles,
                        locations= prefs.locations,
                        job_type = prefs.job_type,
                        limit    = 50
                    )
                    all_jobs.extend(jobs)
    
                await browser.close()
    
            # Deduplicate by title + company
            deduped = deduplicate_jobs(all_jobs)
            # Filter blacklisted companies
            filtered = [j for j in deduped
                        if j.company not in prefs.blacklist_companies]
    
            state["job_listings"] = filtered
            return state
    

#### Playwright LinkedIn Scraper

    # browser/scrapers/linkedin_scraper.py
    from playwright.async_api import BrowserContext, Page
    import asyncio, random
    
    class LinkedInScraper:
        BASE_URL = "https://www.linkedin.com/jobs/search"
    
        def __init__(self, ctx: BrowserContext):
            self.ctx = ctx
    
        async def search(self, queries, locations, job_type, limit=50) -> list[JobListing]:
            page  = await self.ctx.new_page()
            jobs  = []
    
            for query in queries:
                for location in locations:
                    url = self._build_url(query, location, job_type)
                    await page.goto(url, wait_until="domcontentloaded")
                    await self._human_delay()
    
                    while len(jobs) < limit:
                        cards = await page.query_selector_all(
                            ".jobs-search__results-list li"
                        )
                        for card in cards:
                            job = await self._parse_card(card)
                            if job:
                                jobs.append(job)
    
                        # Paginate
                        next_btn = await page.query_selector(
                            "button[aria-label='Next']"
                        )
                        if not next_btn:
                            break
                        await next_btn.click()
                        await self._human_delay(1.5, 3.0)
    
            await page.close()
            return jobs
    
        async def _parse_card(self, card) -> JobListing | None:
            try:
                title   = await card.query_selector(".job-card-list__title")
                company = await card.query_selector(".job-card-container__company-name")
                loc     = await card.query_selector(".job-card-container__metadata-item")
                link    = await card.query_selector("a.job-card-list__title")
    
                return JobListing(
                    title       = await title.inner_text(),
                    company     = await company.inner_text(),
                    location    = await loc.inner_text(),
                    apply_url   = await link.get_attribute("href"),
                    source      = "linkedin",
                    raw_jd_text = ""         # fetched on apply
                )
            except Exception:
                return None
    
        async def _human_delay(self, min_s=0.8, max_s=2.5):
            await asyncio.sleep(random.uniform(min_s, max_s))
    
        def _build_url(self, query, location, job_type) -> str:
            from urllib.parse import urlencode
            params = {
                "keywords": query,
                "location": location,
                "f_JT":     JOB_TYPE_MAP.get(job_type, ""),
            }
            return f"{self.BASE_URL}?{urlencode(params)}"
    

* * *

### 🟣 Agent 3 — Job Screener

    ┌─────────────────────────────────────────────────────────┐
    │  JOB SCREENER AGENT                                     │
    │  Mode: LLM scoring — resume vs job description          │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Resume profile      │  • Match score (0–100)         │
    │  • Job listing (JD)    │  • Matched skills list         │
    │  • Preferences         │  • Missing skills list         │
    │                        │  • Recommendation (apply/skip) │
    │                        │  • Reasoning text              │
    └─────────────────────────────────────────────────────────┘
    

    # agents/job_screener.py
    SCREENER_PROMPT = """
    You are an expert recruiter. Compare the candidate's resume with the job description.
    
    RESUME PROFILE:
    {resume_json}
    
    JOB DESCRIPTION:
    {job_description}
    
    Score the match from 0-100 and explain your reasoning.
    Consider: skills match (40%), experience level (30%), location/remote fit (20%), title match (10%).
    
    Return JSON matching this schema: {format_instructions}
    """
    
    class MatchResult(BaseModel):
        score:           int          # 0–100
        matched_skills:  list[str]
        missing_skills:  list[str]
        recommendation:  Literal["apply", "skip", "maybe"]
        reasoning:       str
        cover_letter_hints: list[str] # personalization hooks
    
    class JobScreenerAgent(BaseAgent):
        name = "job_screener"
        APPLY_THRESHOLD = 70
    
        @traceable(name="job_screener", run_type="chain")
        async def run(self, state: CampaignState) -> CampaignState:
            profile  = state["resume_profile"]
            listings = state["job_listings"]
            scored   = []
    
            for job in listings:
                match = await self._score_job(profile, job)
                scored.append(ScoredJob(listing=job, match=match))
    
            # Sort by score descending
            scored.sort(key=lambda x: x.match.score, reverse=True)
            state["scored_jobs"] = scored
            return state
    

* * *

### 🟠 Agent 4 — Application Filler

    ┌─────────────────────────────────────────────────────────┐
    │  APPLICATION FILLER AGENT                               │
    │  Mode: Playwright form detection + LLM field generation │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Job listing URL     │  • Application status          │
    │  • Resume profile      │  • Cover letter generated      │
    │  • Match result        │  • Fields filled (audit log)   │
    │  • PDF resume bytes    │  • Screenshot on failure       │
    └─────────────────────────────────────────────────────────┘
    

    # agents/application_filler.py
    class ApplicationFillerAgent(BaseAgent):
        name = "application_filler"
    
        @traceable(name="application_filler", run_type="chain")
        async def run(self, job: ScoredJob, state: CampaignState) -> ApplicationResult:
            async with async_playwright() as pw:
                browser = await pw.chromium.launch(headless=True, args=STEALTH_ARGS)
                page    = await (await browser.new_context(**STEALTH_CONTEXT)).new_page()
    
                try:
                    # Step 1: Navigate to application page
                    await page.goto(job.listing.apply_url, wait_until="networkidle")
                    await human_delay(1, 2)
    
                    # Step 2: Detect form type (Easy Apply, external, ATS)
                    form_type = await self._detect_form_type(page)
    
                    # Step 3: Generate answers for all fields
                    fields    = await self._extract_form_fields(page)
                    answers   = await self._generate_answers(fields, state["resume_profile"])
    
                    # Step 4: Fill fields with human-like behavior
                    for field_name, answer in answers.items():
                        await self._fill_field_humanlike(page, field_name, answer)
                        await human_delay(0.3, 0.8)
    
                    # Step 5: Upload resume PDF
                    upload_input = await page.query_selector('input[type="file"]')
                    if upload_input:
                        await upload_input.set_input_files(
                            {"name": "resume.pdf", "mimeType": "application/pdf",
                             "buffer": state["resume_bytes"]}
                        )
    
                    # Step 6: Generate & paste cover letter if field exists
                    cl_field = await page.query_selector('textarea[name*="cover"]')
                    if cl_field:
                        cover_letter = await self._generate_cover_letter(
                            state["resume_profile"], job
                        )
                        await cl_field.fill(cover_letter)
    
                    # Step 7: Submit
                    submit_btn = await page.query_selector(
                        'button[type="submit"], input[type="submit"]'
                    )
                    await submit_btn.click()
                    await page.wait_for_load_state("networkidle")
    
                    return ApplicationResult(
                        job_id  = job.listing.job_id,
                        status  = "submitted",
                        fields_filled = list(answers.keys()),
                        applied_at    = datetime.utcnow()
                    )
    
                except Exception as e:
                    screenshot = await page.screenshot(full_page=True)
                    return ApplicationResult(
                        job_id    = job.listing.job_id,
                        status    = "failed",
                        error     = str(e),
                        screenshot= screenshot
                    )
                finally:
                    await browser.close()
    
        async def _fill_field_humanlike(self, page, selector: str, value: str):
            """Types character by character with random delays — mimics human typing."""
            field = await page.query_selector(selector)
            if not field:
                return
            await field.click()
            await human_delay(0.1, 0.3)
            # Clear existing content
            await page.keyboard.press("Control+A")
            await page.keyboard.press("Delete")
            # Type with human speed
            for char in value:
                await page.keyboard.type(char)
                await asyncio.sleep(random.uniform(0.05, 0.18))
    
        async def _generate_answers(self, fields: list[FormField],
                                     profile: ResumeProfile) -> dict:
            """LLM generates appropriate answers for each detected form field."""
            prompt = FIELD_ANSWER_PROMPT.format(
                fields  = json.dumps([f.dict() for f in fields]),
                profile = profile.json()
            )
            response = await self.llm.ainvoke(prompt)
            return json.loads(response.content)
    

* * *

### 🔴 Agent 5 — Application Tracker

    ┌─────────────────────────────────────────────────────────┐
    │  TRACKER AGENT                                          │
    │  Mode: Deterministic · PostgreSQL writes                │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • ApplicationResult[] │  • DB records inserted         │
    │  • Campaign context    │  • Campaign summary report     │
    │                        │  • Success/fail/skip counts    │
    └─────────────────────────────────────────────────────────┘
    

    # agents/tracker_agent.py
    class TrackerAgent(BaseAgent):
        name = "tracker"
    
        async def run(self, state: CampaignState) -> CampaignState:
            async with self.db_pool.acquire() as conn:
                for app in state["applications"]:
                    await conn.execute("""
                        INSERT INTO applications
                        (campaign_id, job_id, status, fields_filled,
                         cover_letter, applied_at, error_msg, screenshot)
                        VALUES ($1,$2,$3,$4,$5,$6,$7,$8)
                        ON CONFLICT (campaign_id, job_id) DO UPDATE
                        SET status = EXCLUDED.status,
                            applied_at = EXCLUDED.applied_at
                    """, state["campaign_id"], app.job_id, app.status,
                        json.dumps(app.fields_filled), app.cover_letter,
                        app.applied_at, app.error, app.screenshot)
    
                # Update campaign summary
                summary = CampaignSummary(
                    total_found  = len(state["job_listings"]),
                    total_scored = len(state["scored_jobs"]),
                    total_applied= sum(1 for a in state["applications"]
                                       if a.status == "submitted"),
                    total_skipped= sum(1 for a in state["applications"]
                                       if a.status == "skipped"),
                    total_failed = sum(1 for a in state["applications"]
                                       if a.status == "failed"),
                )
                await conn.execute("""
                    UPDATE campaigns SET status='completed',
                    summary=$1, completed_at=NOW() WHERE campaign_id=$2
                """, summary.json(), state["campaign_id"])
    
            state["status"] = "completed"
            return state
    

* * *

5. Playwright Browser Layer
---------------------------

### 🌐 Form Detection Engine

    flowchart TD
        NAV["Navigate to\nApply URL"] --> DET{"Detect\nForm Type"}
    
        DET -->|"LinkedIn\nEasy Apply"| LEA["LinkedIn\nEasy Apply\nFlow"]
        DET -->|"Workday ATS"| WDA["Workday\nForm Flow"]
        DET -->|"Greenhouse ATS"| GRA["Greenhouse\nForm Flow"]
        DET -->|"Lever ATS"| LVR["Lever\nForm Flow"]
        DET -->|"Generic HTML"| GEN["Generic\nForm Flow"]
    
        LEA & WDA & GRA & LVR & GEN --> EXTR["Extract\nAll Form Fields"]
        EXTR --> LLM["LLM: Generate\nField Answers"]
        LLM --> FILL["Fill Fields\n(human-like typing)"]
        FILL --> UPL["Upload\nResume PDF"]
        UPL --> COV{"Cover\nLetter\nField?"}
        COV -->|"yes"| GCL["LLM: Generate\nCover Letter"]
        COV -->|"no"| SUB
        GCL --> SUB["Submit\nForm"]
        SUB --> VER{"Verify\nSubmission"}
        VER -->|"success"| OK["✅ Record\nSubmitted"]
        VER -->|"failed"| SS["📸 Screenshot\n+ Log Error"]
    
        style OK  fill:#EAF3DE,stroke:#639922,color:#173404
        style SS  fill:#FCEBEB,stroke:#E24B4A,color:#501313
        style LLM fill:#EEEDFE,stroke:#7F77DD,color:#26215C
    

### ATS Platform Selectors

    # browser/ats_configs.py
    ATS_CONFIGS = {
        "linkedin_easy_apply": {
            "detect":   "button.jobs-apply-button--top-card",
            "next_btn": "button[aria-label='Continue to next step']",
            "submit":   "button[aria-label='Submit application']",
            "name_field":    "input#single-typeahead-entity-form-component-*",
            "resume_upload": "input[name='resume']",
        },
        "workday": {
            "detect":   "div[data-automation-id='applicationWidget']",
            "submit":   "button[data-automation-id='bottom-navigation-next-button']",
            "name_field":    "input[data-automation-id='legalNameSection_firstName']",
            "resume_upload": "input[data-automation-id='file-upload-input-ref']",
        },
        "greenhouse": {
            "detect":   "form#application_form",
            "submit":   "input#submit_app",
            "name_field":    "input#first_name",
            "resume_upload": "input[name='resume']",
        },
        "lever": {
            "detect":   "div.application-form",
            "submit":   "button.template-btn-submit",
            "name_field":    "input[name='name']",
            "resume_upload": "input[name='resume']",
        },
    }
    
    def detect_ats(page_content: str) -> str:
        for ats_name, config in ATS_CONFIGS.items():
            if config["detect"].split("[")[0].split("#")[0] in page_content:
                return ats_name
        return "generic"
    

* * *

6. Resume Intelligence Layer
----------------------------

### 📄 Resume ↔ Job Description Matching

    flowchart LR
        RES["Resume\nProfile JSON"] --> EMB["Embed\nSkills Vector"]
        JD["Job Description\nRaw Text"] --> PARSE["LLM: Parse\nRequired Skills"]
        PARSE --> EMB2["Embed\nRequired Vector"]
        EMB --> COS["Cosine\nSimilarity"]
        EMB2 --> COS
        COS --> RULE["Rule Boosters\n• title exact match +10\n• years exp match +10\n• location match +5"]
        RULE --> SCORE["Final\nMatch Score\n0–100"]
        SCORE --> DEC{"≥ 70?"}
        DEC -->|"yes"| APPLY["Queue for\nApplication"]
        DEC -->|"no"| SKIP["Log &\nSkip"]
    
        style SCORE fill:#7F77DD,color:#fff
        style APPLY fill:#EAF3DE,stroke:#639922,color:#173404
        style SKIP  fill:#FCEBEB,stroke:#E24B4A,color:#501313
    

### Cover Letter Generation

    # agents/prompts/cover_letter.py
    COVER_LETTER_PROMPT = """
    You are a professional career coach. Write a concise, personalized cover letter.
    
    CANDIDATE PROFILE:
    - Name: {name}
    - Top Skills: {skills}
    - Most Recent Role: {last_title} at {last_company}
    - Years Experience: {years_exp}
    
    JOB DETAILS:
    - Title: {job_title}
    - Company: {company}
    - Key Requirements: {requirements}
    
    PERSONALIZATION HOOKS (use these naturally):
    {cover_letter_hints}
    
    Rules:
    - Max 3 paragraphs
    - No generic phrases ("I am excited to apply...")
    - Lead with a specific achievement from their experience
    - Connect their top 2 skills directly to the job requirements
    - Close with a confident call to action
    - Tone: professional but warm
    """
    

* * *

7. Job Matching Engine
----------------------

### 🎯 Scoring Algorithm

    # tools/job_matcher.py
    import numpy as np
    from langchain_anthropic import ChatAnthropic
    
    class JobMatchEngine:
    
        WEIGHTS = {
            "skills_overlap":  0.35,
            "experience_level":0.25,
            "title_similarity":0.20,
            "location_fit":    0.15,
            "salary_fit":      0.05,
        }
    
        async def score(self, profile: ResumeProfile,
                        job: JobListing,
                        prefs: JobPreferences) -> MatchResult:
    
            scores = {}
    
            # 1. Skills overlap (set intersection)
            profile_skills = set(s.lower() for s in profile.skills)
            job_skills     = set(s.lower() for s in job.required_skills)
            if job_skills:
                scores["skills_overlap"] = len(profile_skills & job_skills) / len(job_skills)
            else:
                scores["skills_overlap"] = 0.5  # unknown → neutral
    
            # 2. Experience level
            scores["experience_level"] = self._exp_match(
                profile.years_exp, job.experience_required
            )
    
            # 3. Title similarity (LLM)
            scores["title_similarity"] = await self._llm_title_match(
                profile.experience[0].title if profile.experience else "",
                job.title
            )
    
            # 4. Location fit
            scores["location_fit"] = self._location_match(
                job.location, prefs.locations
            )
    
            # 5. Salary fit
            scores["salary_fit"] = self._salary_match(
                job.salary_range, prefs.min_salary
            )
    
            # Weighted final score
            final = sum(scores[k] * self.WEIGHTS[k] for k in scores) * 100
    
            return MatchResult(
                score           = round(final),
                matched_skills  = list(profile_skills & job_skills),
                missing_skills  = list(job_skills - profile_skills),
                recommendation  = "apply" if final >= 70 else
                                  "maybe" if final >= 50 else "skip",
                reasoning       = self._build_reasoning(scores, final)
            )
    

* * *

8. FastAPI Backend
------------------

### 🔌 API Routes

    # api/routes.py
    from fastapi import APIRouter, UploadFile, BackgroundTasks
    from schemas.api_contracts import *
    
    router = APIRouter()
    
    @router.post("/start-campaign", response_model=CampaignStartResponse)
    async def start_campaign(
        resume:      UploadFile,
        preferences: JobPreferences,  # Form data
        background:  BackgroundTasks,
        request:     Request
    ):
        """Start an autonomous job application campaign."""
        campaign_id = str(uuid4())
        pdf_bytes   = await resume.read()
    
        # Store campaign record immediately
        async with request.app.state.db_pool.acquire() as conn:
            await conn.execute(
                "INSERT INTO campaigns(campaign_id,status) VALUES($1,'running')",
                campaign_id
            )
    
        # Run pipeline in background (non-blocking)
        background.add_task(
            run_campaign_pipeline,
            campaign_id, pdf_bytes, preferences,
            request.app.state.graph
        )
        return CampaignStartResponse(
            campaign_id = campaign_id,
            status      = "started",
            message     = "Campaign running. Poll /campaign/{id}/status for updates."
        )
    
    @router.get("/campaign/{campaign_id}/status")
    async def campaign_status(campaign_id: str, request: Request):
        """Poll campaign progress — use for frontend polling or SSE."""
        async with request.app.state.db_pool.acquire() as conn:
            row = await conn.fetchrow(
                "SELECT * FROM campaigns WHERE campaign_id=$1", campaign_id
            )
        return CampaignStatusResponse(**dict(row))
    
    @router.get("/applications", response_model=list[ApplicationResponse])
    async def list_applications(
        campaign_id: str | None = None,
        status:      str | None = None,
        request:     Request    = None
    ):
        """List all job applications with optional filters."""
        query = "SELECT * FROM applications WHERE 1=1"
        args  = []
        if campaign_id:
            query += f" AND campaign_id = ${len(args)+1}"; args.append(campaign_id)
        if status:
            query += f" AND status = ${len(args)+1}";      args.append(status)
        query += " ORDER BY applied_at DESC LIMIT 100"
    
        async with request.app.state.db_pool.acquire() as conn:
            rows = await conn.fetch(query, *args)
        return [ApplicationResponse(**dict(r)) for r in rows]
    
    @router.post("/resume/parse", response_model=ResumeProfile)
    async def parse_resume(resume: UploadFile):
        """Parse a resume PDF and return structured profile (test endpoint)."""
        agent   = ResumeParserAgent()
        profile = await agent.parse_bytes(await resume.read())
        return profile
    
    @router.get("/jobs/search", response_model=list[JobListing])
    async def search_jobs(
        title:    str,
        location: str,
        limit:    int = 20
    ):
        """Direct job search without full campaign (dev/debug)."""
        scraper = LinkedInScraper(ctx=None)   # headless mode
        return await scraper.search([title], [location], "full-time", limit)
    

* * *

9. PostgreSQL Schema (Docker)
-----------------------------

### 📐 Entity Relationship

    erDiagram
        USERS {
            uuid user_id PK
            varchar email
            varchar name
            timestamp created_at
        }
        RESUMES {
            uuid resume_id PK
            uuid user_id FK
            bytea pdf_bytes
            jsonb parsed_profile
            timestamp uploaded_at
        }
        CAMPAIGNS {
            uuid campaign_id PK
            uuid user_id FK
            uuid resume_id FK
            jsonb preferences
            varchar status
            jsonb summary
            timestamp started_at
            timestamp completed_at
        }
        JOB_LISTINGS {
            uuid job_id PK
            uuid campaign_id FK
            varchar title
            varchar company
            varchar location
            varchar source
            text apply_url
            text raw_jd_text
            jsonb required_skills
            varchar salary_range
            timestamp scraped_at
        }
        SCORED_JOBS {
            uuid score_id PK
            uuid job_id FK
            uuid campaign_id FK
            int  match_score
            jsonb matched_skills
            jsonb missing_skills
            varchar recommendation
            text  reasoning
            timestamp scored_at
        }
        APPLICATIONS {
            uuid application_id PK
            uuid campaign_id FK
            uuid job_id FK
            varchar status
            jsonb  fields_filled
            text   cover_letter
            text   error_msg
            bytea  screenshot
            timestamp applied_at
        }
    
        USERS         ||--o{ RESUMES      : "uploads"
        USERS         ||--o{ CAMPAIGNS    : "runs"
        CAMPAIGNS     ||--o{ JOB_LISTINGS : "finds"
        CAMPAIGNS     ||--o{ APPLICATIONS : "submits"
        JOB_LISTINGS  ||--o| SCORED_JOBS  : "scored"
        JOB_LISTINGS  ||--o| APPLICATIONS : "applied"
    

### SQL Init

    -- docker/init.sql
    
    CREATE TABLE users (
        user_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        email      VARCHAR(255) UNIQUE NOT NULL,
        name       VARCHAR(255),
        created_at TIMESTAMPTZ DEFAULT NOW()
    );
    
    CREATE TABLE resumes (
        resume_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        user_id         UUID NOT NULL REFERENCES users(user_id),
        pdf_bytes       BYTEA NOT NULL,
        parsed_profile  JSONB,
        uploaded_at     TIMESTAMPTZ DEFAULT NOW()
    );
    
    CREATE TABLE campaigns (
        campaign_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        user_id      UUID NOT NULL REFERENCES users(user_id),
        resume_id    UUID NOT NULL REFERENCES resumes(resume_id),
        preferences  JSONB NOT NULL,
        status       VARCHAR(20) NOT NULL DEFAULT 'running',
        summary      JSONB,
        started_at   TIMESTAMPTZ DEFAULT NOW(),
        completed_at TIMESTAMPTZ
    );
    
    CREATE TABLE job_listings (
        job_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        campaign_id    UUID NOT NULL REFERENCES campaigns(campaign_id),
        title          VARCHAR(255) NOT NULL,
        company        VARCHAR(255) NOT NULL,
        location       VARCHAR(255),
        source         VARCHAR(50)  NOT NULL,   -- 'linkedin' | 'indeed'
        apply_url      TEXT         NOT NULL,
        raw_jd_text    TEXT,
        required_skills JSONB,
        salary_range   VARCHAR(100),
        scraped_at     TIMESTAMPTZ DEFAULT NOW()
    );
    
    CREATE TABLE scored_jobs (
        score_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        job_id         UUID NOT NULL REFERENCES job_listings(job_id),
        campaign_id    UUID NOT NULL REFERENCES campaigns(campaign_id),
        match_score    INT  NOT NULL CHECK (match_score BETWEEN 0 AND 100),
        matched_skills JSONB,
        missing_skills JSONB,
        recommendation VARCHAR(10), -- 'apply' | 'maybe' | 'skip'
        reasoning      TEXT,
        cover_letter_hints JSONB,
        scored_at      TIMESTAMPTZ DEFAULT NOW()
    );
    
    CREATE TABLE applications (
        application_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        campaign_id    UUID NOT NULL REFERENCES campaigns(campaign_id),
        job_id         UUID NOT NULL REFERENCES job_listings(job_id),
        status         VARCHAR(20) NOT NULL,    -- 'submitted'|'skipped'|'failed'
        fields_filled  JSONB,
        cover_letter   TEXT,
        error_msg      TEXT,
        screenshot     BYTEA,
        applied_at     TIMESTAMPTZ DEFAULT NOW(),
        UNIQUE (campaign_id, job_id)
    );
    
    -- Indexes
    CREATE INDEX idx_app_campaign  ON applications(campaign_id);
    CREATE INDEX idx_app_status    ON applications(status);
    CREATE INDEX idx_jobs_campaign ON job_listings(campaign_id);
    CREATE INDEX idx_score_job     ON scored_jobs(job_id);
    CREATE INDEX idx_camp_user     ON campaigns(user_id);
    

* * *

10. Anti-Detection Strategy
---------------------------

### 🕵️ Stealth Configuration

    # browser/stealth.py
    
    STEALTH_ARGS = [
        "--disable-blink-features=AutomationControlled",
        "--disable-dev-shm-usage",
        "--no-sandbox",
        "--disable-infobars",
        "--window-size=1920,1080",
        "--start-maximized",
    ]
    
    STEALTH_CONTEXT = {
        "viewport":           {"width": 1920, "height": 1080},
        "user_agent":         "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
                              "AppleWebKit/537.36 (KHTML, like Gecko) "
                              "Chrome/124.0.0.0 Safari/537.36",
        "locale":             "en-US",
        "timezone_id":        "America/New_York",
        "java_script_enabled": True,
        "has_touch":          False,
        "color_scheme":       "light",
        "extra_http_headers": {
            "Accept-Language": "en-US,en;q=0.9",
            "Accept-Encoding": "gzip, deflate, br",
        }
    }
    
    async def apply_stealth_scripts(page):
        """Inject stealth JS to mask Playwright fingerprint."""
        await page.add_init_script("""
            // Remove webdriver flag
            Object.defineProperty(navigator, 'webdriver', { get: () => undefined });
    
            // Fake plugins array
            Object.defineProperty(navigator, 'plugins', {
                get: () => [1, 2, 3, 4, 5]
            });
    
            // Fake language
            Object.defineProperty(navigator, 'languages', {
                get: () => ['en-US', 'en']
            });
        """)
    

### 🛡️ Rate Limiting Strategy

    ╔══════════════════════════════════════════════════════════╗
    ║  ANTI-DETECTION RULES                                    ║
    ╠══════════════════════════════════════════════════════════╣
    ║  Between page loads:     2–5 seconds random delay       ║
    ║  Between job applications: 30–90 seconds random delay   ║
    ║  Max applications/hour:  10 (configurable)              ║
    ║  Max applications/day:   25 (configurable)              ║
    ║  Session duration:       Max 45 minutes then re-login   ║
    ║  Mouse movement:         Random bezier curves before    ║
    ║                          every click                     ║
    ║  Typing speed:           50–120ms per character          ║
    ║  Scroll behavior:        Smooth scroll before reading   ║
    ╚══════════════════════════════════════════════════════════╝
    

* * *

11. Project Structure
---------------------

    auto-job-agent/
    │
    ├── 📁 agents/
    │   ├── base_agent.py              # BaseAgent: run(), retry, tracing
    │   ├── orchestrator.py            # Campaign Orchestrator (LangGraph)
    │   ├── resume_parser.py           # PDF → structured profile (LLM)
    │   ├── job_searcher.py            # Multi-platform job search
    │   ├── job_screener.py            # LLM match scoring
    │   ├── application_filler.py      # Playwright form automation
    │   └── tracker_agent.py           # PostgreSQL tracking
    │
    ├── 📁 browser/
    │   ├── stealth.py                 # Anti-detection config
    │   ├── form_detector.py           # ATS type detection
    │   ├── human_behavior.py          # Mouse, typing, scroll simulation
    │   ├── session_manager.py         # Login session handling
    │   └── scrapers/
    │       ├── base_scraper.py
    │       ├── linkedin_scraper.py
    │       ├── indeed_scraper.py
    │       └── glassdoor_scraper.py   # Phase 2
    │
    ├── 📁 graph/
    │   ├── state.py                   # CampaignState TypedDict
    │   ├── graph_builder.py           # LangGraph StateGraph
    │   ├── edges.py                   # Conditional routing functions
    │   └── nodes.py                   # Node function wrappers
    │
    ├── 📁 tools/
    │   ├── job_matcher.py             # Scoring algorithm
    │   ├── cover_letter_gen.py        # Cover letter generation
    │   ├── pdf_parser.py              # pdfminer wrapper
    │   └── ats_configs.py             # ATS selector configs
    │
    ├── 📁 api/
    │   ├── main.py                    # FastAPI app + lifespan
    │   ├── routes.py                  # All endpoints
    │   └── dependencies.py           # DB pool, graph injection
    │
    ├── 📁 schemas/
    │   ├── resume.py                  # ResumeProfile, WorkExperience
    │   ├── jobs.py                    # JobListing, ScoredJob
    │   ├── applications.py            # ApplicationResult, MatchResult
    │   ├── campaign.py                # CampaignState, Preferences
    │   └── api_contracts.py          # Request/response Pydantic models
    │
    ├── 📁 db/
    │   ├── connection.py              # asyncpg pool
    │   └── repositories/
    │       ├── campaign_repo.py
    │       ├── job_repo.py
    │       └── application_repo.py
    │
    ├── 📁 prompts/
    │   ├── resume_extraction.txt      # Resume parser system prompt
    │   ├── job_screening.txt          # Match scoring prompt
    │   ├── cover_letter.txt           # Cover letter generation prompt
    │   └── field_answers.txt          # Form field answer generation
    │
    ├── 📁 config/
    │   ├── settings.py                # Pydantic Settings
    │   ├── rate_limits.py             # Application rate limits
    │   └── langsmith_config.py
    │
    ├── 📁 docker/
    │   ├── docker-compose.yml
    │   ├── Dockerfile
    │   └── init.sql
    │
    ├── 📁 tests/
    │   ├── unit/
    │   │   ├── test_resume_parser.py
    │   │   ├── test_job_matcher.py
    │   │   └── test_form_detector.py
    │   └── integration/
    │       ├── test_linkedin_scraper.py
    │       └── test_full_campaign.py
    │
    ├── pyproject.toml
    ├── .env.example
    └── README.md
    

* * *

12. Docker Setup
----------------

### 🐳 docker-compose.yml

    # docker/docker-compose.yml
    version: "3.9"
    
    services:
    
      postgres:
        image: postgres:16-alpine
        container_name: job_agent_postgres
        environment:
          POSTGRES_USER:     ${POSTGRES_USER:-admin}
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-secret}
          POSTGRES_DB:       ${POSTGRES_DB:-job_agent_db}
        volumes:
          - postgres_data:/var/lib/postgresql/data
          - ./docker/init.sql:/docker-entrypoint-initdb.d/init.sql
        ports:
          - "5432:5432"
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-admin}"]
          interval: 5s
          timeout: 5s
          retries: 5
    
      api:
        build:
          context: ..
          dockerfile: docker/Dockerfile
        container_name: job_agent_api
        environment:
          DATABASE_URL:         postgresql+asyncpg://admin:secret@postgres:5432/job_agent_db
          LANGCHAIN_TRACING_V2: "true"
          LANGCHAIN_API_KEY:    ${LANGCHAIN_API_KEY}
          LANGCHAIN_PROJECT:    auto-job-agent
          ANTHROPIC_API_KEY:    ${ANTHROPIC_API_KEY}
          LINKEDIN_EMAIL:       ${LINKEDIN_EMAIL}
          LINKEDIN_PASSWORD:    ${LINKEDIN_PASSWORD}
          INDEED_EMAIL:         ${INDEED_EMAIL}
          INDEED_PASSWORD:      ${INDEED_PASSWORD}
          MAX_APPS_PER_HOUR:    "10"
          MAX_APPS_PER_DAY:     "25"
        ports:
          - "8000:8000"
        depends_on:
          postgres:
            condition: service_healthy
        volumes:
          - ../:/app
          - playwright_cache:/root/.cache/ms-playwright
        command: uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
    
      pgadmin:
        image: dpage/pgadmin4:latest
        container_name: job_agent_pgadmin
        environment:
          PGADMIN_DEFAULT_EMAIL:    admin@local.dev
          PGADMIN_DEFAULT_PASSWORD: admin
        ports:
          - "5050:80"
        depends_on:
          - postgres
    
    volumes:
      postgres_data:
      playwright_cache:
    

### Dockerfile

    # docker/Dockerfile
    FROM mcr.microsoft.com/playwright/python:v1.47.0-jammy
    
    WORKDIR /app
    
    RUN pip install poetry==1.8.0
    COPY pyproject.toml poetry.lock ./
    RUN poetry config virtualenvs.create false \
     && poetry install --no-dev --no-interaction
    
    # Playwright browsers already in base image
    # Install additional system deps if needed
    RUN apt-get update && apt-get install -y poppler-utils && rm -rf /var/lib/apt/lists/*
    
    COPY . .
    EXPOSE 8000
    CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
    

### pyproject.toml

    [tool.poetry.dependencies]
    python             = "^3.11"
    langgraph          = "^0.2"
    langchain          = "^0.3"
    langchain-anthropic = "^0.2"
    langsmith          = "^0.1"
    crewai             = "^0.63"
    fastapi            = "^0.115"
    uvicorn            = "^0.30"
    asyncpg            = "^0.29"
    sqlalchemy         = "^2.0"
    alembic            = "^1.13"
    pydantic           = "^2.8"
    pydantic-settings  = "^2.4"
    playwright         = "^1.47"
    pdfminer-six       = "^20221105"
    anthropic          = "^0.34"
    python-multipart   = "^0.0.12"
    

### Quick Start

    # Clone & setup
    git clone https://github.com/your-org/auto-job-agent
    cd auto-job-agent
    cp .env.example .env        # Fill in API keys + LinkedIn creds
    
    # Build & start
    docker compose -f docker/docker-compose.yml up -d --build
    
    # Install Playwright browsers inside container
    docker exec job_agent_api playwright install chromium
    
    # Run DB migrations
    docker exec job_agent_api alembic upgrade head
    
    # Test resume parsing
    curl -X POST http://localhost:8000/api/v1/resume/parse \
         -F "resume=@your-resume.pdf"
    
    # Start a campaign
    curl -X POST http://localhost:8000/api/v1/start-campaign \
         -F "resume=@your-resume.pdf" \
         -F 'preferences={"job_titles":["Software Engineer"],"locations":["Remote"],"job_type":"full-time","experience_level":"mid"}'
    
    # Watch logs
    docker compose logs api -f
    
    # Access
    # API Docs:  http://localhost:8000/docs
    # PGAdmin:   http://localhost:5050
    

* * *

13. Phased POC Roadmap
----------------------

    gantt
        title  Auto Job Agent — POC Development Phases
        dateFormat  YYYY-MM-DD
        section Phase 1 — Core Pipeline
        LangGraph state + graph builder        :p1a, 2025-01-01, 4d
        Resume Parser Agent (LLM)              :p1b, after p1a, 4d
        PostgreSQL Docker + schema             :p1c, after p1a, 3d
        FastAPI skeleton + routes              :p1d, after p1c, 3d
        Tracker Agent (DB writes)              :p1e, after p1c, 3d
    
        section Phase 2 — Browser Automation
        LinkedIn scraper (read-only)           :p2a, after p1b, 5d
        Indeed scraper (read-only)             :p2b, after p2a, 4d
        Job deduplication + storage            :p2c, after p2b, 2d
        Anti-detection stealth layer           :p2d, after p2a, 3d
    
        section Phase 3 — Intelligence Layer
        Job Screener LLM scoring               :p3a, after p2c, 4d
        Cover letter generator                 :p3b, after p3a, 3d
        Match score algorithm tuning           :p3c, after p3b, 2d
    
        section Phase 4 — Auto Application
        ATS form detector (4 platforms)        :p4a, after p3c, 5d
        Application Filler Agent               :p4b, after p4a, 5d
        Human-like behavior simulation         :p4c, after p4a, 3d
        Resume upload + form submission        :p4d, after p4b, 3d
    
        section Phase 5 — Production Hardening
        Rate limiting + daily caps             :p5a, after p4d, 2d
        LangSmith full tracing                 :p5b, after p4d, 3d
        Retry logic + error recovery           :p5c, after p5a, 3d
        Integration test suite                 :p5d, after p5c, 4d
    

### ✅ Phase Checklist

#### Phase 1 — Core Pipeline

*   [ ] `graph/state.py` — CampaignState TypedDict
*   [ ] `graph/graph_builder.py` — StateGraph with conditional edges
*   [ ] `agents/base_agent.py` — BaseAgent + retry decorator
*   [ ] `agents/resume_parser.py` — LLM PDF extraction
*   [ ] `docker/init.sql` + `docker-compose.yml`
*   [ ] `db/connection.py` — asyncpg pool
*   [ ] `api/main.py` + `api/routes.py` — FastAPI + lifespan
*   [ ] `agents/tracker_agent.py` — DB writes

#### Phase 2 — Browser Automation

*   [ ] `browser/stealth.py` — anti-detection config
*   [ ] `browser/scrapers/linkedin_scraper.py` — search + pagination
*   [ ] `browser/scrapers/indeed_scraper.py`
*   [ ] Job deduplication logic
*   [ ] `browser/human_behavior.py` — mouse + typing simulation

#### Phase 3 — Intelligence Layer

*   [ ] `agents/job_screener.py` — LLM match scoring
*   [ ] `tools/job_matcher.py` — weighted scoring algorithm
*   [ ] `prompts/job_screening.txt`
*   [ ] `tools/cover_letter_gen.py`
*   [ ] Threshold tuning via LangSmith evals

#### Phase 4 — Auto Application

*   [ ] `browser/form_detector.py` — ATS type detection (LinkedIn, Workday, Greenhouse, Lever)
*   [ ] `agents/application_filler.py` — full form fill + submit
*   [ ] `prompts/field_answers.txt` — LLM field answer generation
*   [ ] Screenshot capture on failure
*   [ ] Resume upload handling

#### Phase 5 — Hardening

*   [ ] Rate limiting (10/hour, 25/day caps)
*   [ ] `@traceable` on all agents
*   [ ] Full retry + exponential backoff
*   [ ] Integration tests (`tests/integration/`)
*   [ ] CI/CD pipeline

* * *

14. Environment Variables
-------------------------

    # .env.example
    
    # ── PostgreSQL ──────────────────────────────────────────────
    DATABASE_URL=postgresql+asyncpg://admin:secret@localhost:5432/job_agent_db
    POSTGRES_USER=admin
    POSTGRES_PASSWORD=secret
    POSTGRES_DB=job_agent_db
    
    # ── LangSmith ───────────────────────────────────────────────
    LANGCHAIN_TRACING_V2=true
    LANGCHAIN_API_KEY=lsv2_pt_...
    LANGCHAIN_PROJECT=auto-job-agent
    
    # ── LLM ─────────────────────────────────────────────────────
    ANTHROPIC_API_KEY=sk-ant-api03-...
    LLM_MODEL=claude-sonnet-4-20250514
    RESUME_PARSE_MODEL=claude-sonnet-4-20250514
    SCREENER_MODEL=claude-sonnet-4-20250514
    
    # ── Job Platform Credentials ────────────────────────────────
    LINKEDIN_EMAIL=your@email.com
    LINKEDIN_PASSWORD=yourpassword
    INDEED_EMAIL=your@email.com
    INDEED_PASSWORD=yourpassword
    
    # ── Rate Limiting ────────────────────────────────────────────
    MAX_APPS_PER_HOUR=10
    MAX_APPS_PER_DAY=25
    MIN_MATCH_SCORE=70
    APPLY_DELAY_MIN_SECONDS=30
    APPLY_DELAY_MAX_SECONDS=90
    
    # ── FastAPI ──────────────────────────────────────────────────
    API_HOST=0.0.0.0
    API_PORT=8000
    API_DEBUG=true
    SECRET_KEY=change-me-in-production
    

* * *

⚠️ Key Rules & Safety Guardrails
--------------------------------

| Rule | Why |
| --- | --- |
| Never apply to blacklisted companies | User config respected |
| Minimum score threshold 70 (configurable) | Avoid spam applications |
| Max 10 apps/hour + 25/day hard caps | Prevent account bans |
| Always store screenshot on form failure | Full audit trail |
| Human delay between every action | Anti-bot detection |
| Never store plaintext passwords in DB | Env vars only |
| Session refresh every 45 minutes | Avoid LinkedIn session expire |
| Dry-run mode available (no real submit) | Safe testing |

* * *

🔮 Phase 2 Upgrade Path
-----------------------

    Playwright (local) → Browserbase (cloud)
      ├── Drop-in replacement (same Playwright API)
      ├── Built-in residential proxy rotation
      ├── Auto CAPTCHA solving
      ├── Parallel browser sessions (10x throughput)
      └── Session recording for debugging
    

    # Phase 2: Swap to Browserbase with zero agent code changes
    from browserbase import Browserbase
    
    bb = Browserbase(api_key=os.getenv("BROWSERBASE_API_KEY"))
    
    async with async_playwright() as pw:
        # Only this line changes — everything else stays identical
        browser = await pw.chromium.connect_over_cdp(bb.get_connect_url())
        # All scraper and filler code unchanged
    

* * *

_Auto Job Applying Agent — POC Implementation Plan v1.0_ _Playwright · LangGraph · LangChain · LangSmith · FastAPI · PostgreSQL Docker_