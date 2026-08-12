# AI-POWERED RECRUITMENT AUTOMATION SYSTEM

### Built using n8n + Google Workspace + Groq

Create approximately **12–14 slides**. The presentation should look like a real software/AI automation project presentation suitable for a college evaluation, internship portfolio, or technical demonstration.

Do not make it look like a generic business presentation. Focus on the actual system architecture, workflows, automation, AI processing, and implementation.

---

## SLIDE 1 – TITLE

Title:
**AI-Powered Recruitment Automation System**

Subtitle:
**Automating the Complete Recruitment Lifecycle Using n8n, Google Workspace & Groq**

Include:

* n8n
* Google Workspace
* Groq
* AI Recruitment Automation

Add a clean professional technology-themed visual.

---

## SLIDE 2 – PROBLEM STATEMENT

Explain the problems with traditional recruitment:

* Manual resume screening is time-consuming
* Recruiters must manually organize candidate information
* Interview scheduling requires repetitive communication
* Offer-letter processing is manual
* Recruitment data is difficult to track
* Generating recruitment reports manually takes time

Show a simple comparison:

**Traditional Recruitment**
Manual → Slow → Repetitive → Error-prone

versus

**Automated Recruitment**
Automated → Faster → Consistent → Data-driven

---

## SLIDE 3 – PROJECT OBJECTIVE

Explain that the project aims to build an automated recruitment pipeline that:

1. Captures candidate applications
2. Stores candidate information
3. Downloads and processes resumes
4. Uses AI to evaluate resumes
5. Generates candidate recommendations
6. Automates interview scheduling
7. Sends interview notifications
8. Automates offer-letter processing
9. Maintains recruitment records
10. Generates recruitment analytics

Emphasize:

**Goal: Reduce repetitive HR work while improving recruitment workflow efficiency.**

---

## SLIDE 4 – TECHNOLOGY STACK

Create a visual architecture showing three major technologies.

### n8n

Workflow automation and orchestration

### Google Workspace

* Google Sheets
* Google Drive
* Gmail
* Google Meet

### Groq

AI/LLM processing for resume evaluation

Also show:

**JavaScript**
Used for recruitment analytics and metric calculations.

Make n8n the central automation layer.

---

## SLIDE 5 – SYSTEM ARCHITECTURE

Create a clean architecture diagram.

Show:

**Candidate**
↓
**Google Workspace**
↓
**n8n Automation Layer**
↓
**Groq AI**
↓
**n8n Decision Logic**
↓
**Google Workspace**
↓
**Candidate / HR Team**

Show Google Sheets as the central recruitment database.

The architecture should contain five major workflows:

1. Candidate Registration
2. Resume AI Evaluation
3. Interview Scheduling & Notifications
4. Offer Letter Automation
5. Recruitment Analytics

Use arrows to show how candidate data moves through the system.

---

## SLIDE 6 – WORKFLOW 1: CANDIDATE REGISTRATION

Show this exact workflow:

**Candidate Application**
→ Google Sheets Trigger
→ Download Resume from Google Drive
→ Prepare Candidate Data
→ Generate Candidate ID
→ Set Status = Applied
→ Save Candidate to Google Sheets
→ Send Application Confirmation through Gmail

Explain that the candidate's information and resume details are stored in the central Candidates database.

Mention that the registration workflow generates fields such as Candidate ID, Status, Applied Date and Resume File ID.

---

## SLIDE 7 – WORKFLOW 2: AI RESUME EVALUATION

Make this one of the most important slides.

Show:

**Candidate Resume**
↓
Google Drive
↓
Extract Text from PDF
↓
**Groq AI**
↓
Resume Evaluation
↓
AI Score + Recommendation + Reason
↓
Google Sheets

Explain:

The AI receives the candidate's resume and the position being applied for.

Groq evaluates the resume and returns structured information:

* Score
* Recommendation
* Reason

Then n8n updates the candidate record and marks the candidate as **Reviewed**.

Use an AI/brain visual around Groq.

---

## SLIDE 8 – AI DECISION & SHORTLISTING

Show a decision tree.

**AI Recommendation**

├── Shortlisted
│   ↓
│   Interview Scheduling

├── Shortlisted with improvement
│   ↓
│   Interview Scheduling

├── Waitlisted
│   ↓
│   Store in Google Sheets

└── Rejected
↓
Store candidate outcome

Explain that n8n's conditional/IF logic controls which candidates proceed to the next stage.

Do not claim that the system makes final hiring decisions autonomously. Present it as an automated screening/recommendation workflow.

---

## SLIDE 9 – WORKFLOW 3: INTERVIEW SCHEDULING

Show:

**Google Sheets Candidate Update**
→ n8n Trigger
→ Recommendation Check
→ Shortlisted Candidate
→ Set Interview Details
→ Gmail Interview Invitation
→ Update Google Sheets

Interview details include:

* Interview Date
* Interview Time
* Interview Mode
* Interviewer

Show **Google Meet** as the interview mode.

Explain that the workflow automatically communicates interview information to shortlisted candidates.

---

## SLIDE 10 – WORKFLOW 4: OFFER LETTER AUTOMATION

Show:

**Interview Scheduled**
↓
**Interview Result**
↓
Decision: **Selected?**

YES:
→ Offer Letter
→ Google Drive
→ Gmail
→ Candidate
→ Update Offer Status

NO:
→ Update Candidate Record

Show that the successful candidate receives the offer information through Gmail and the offer details are stored in Google Sheets.

---

## SLIDE 11 – WORKFLOW 5: RECRUITMENT ANALYTICS

Show:

**Google Sheets – Candidate Database**
↓
Get Candidate Records
↓
JavaScript Processing
↓
Recruitment Metrics
↓
Google Sheets – Analytics

Show the metrics:

* Total Applications
* Shortlisted Candidates
* Waitlisted Candidates
* Interviews Scheduled
* Offers Made
* Rejected Candidates
* Average AI Score

Create a simple dashboard-style visual.

---

## SLIDE 12 – COMPLETE RECRUITMENT LIFECYCLE

Create one large horizontal flow:

**APPLICATION**
↓
**REGISTRATION**
↓
**RESUME PROCESSING**
↓
**GROQ AI SCREENING**
↓
**RECOMMENDATION**
↓
**INTERVIEW**
↓
**INTERVIEW RESULT**
↓
**OFFER / REJECTION**
↓
**ANALYTICS**

Under the workflow show:

**Google Workspace = Data + Storage + Communication**

**n8n = Automation + Orchestration**

**Groq = AI Resume Evaluation**

---

## SLIDE 13 – BENEFITS & IMPACT

Show the major benefits:

### Automation

Reduces repetitive HR tasks.

### AI-Assisted Screening

Quickly evaluates resumes against the applied position.

### Centralized Data

Candidate information is maintained in Google Sheets.

### Automated Communication

Gmail handles application, interview and offer notifications.

### Better Tracking

Candidate status can be tracked throughout the recruitment lifecycle.

### Analytics

Recruitment metrics can be generated automatically.

Do not invent numerical claims such as "90% faster" unless actual project measurements are provided.

---

## SLIDE 14 – CONCLUSION & FUTURE SCOPE

### Conclusion

The project demonstrates an end-to-end recruitment automation system using:

**n8n + Google Workspace + Groq**

It connects candidate registration, AI resume evaluation, interview scheduling, offer processing and recruitment analytics into one automated workflow ecosystem.

### Future Scope

Mention possible future improvements:

* Calendar-based interview availability
* More advanced resume/job-description matching
* Automated interview reminders
* Recruiter dashboard
* Candidate status notifications
* Additional analytics and reporting
* Human approval checkpoints for important hiring decisions

End with:

**Thank You**

and a small line:

**AI + Automation + Recruitment**

---

# DESIGN REQUIREMENTS

Use a professional **dark/modern technology aesthetic** with clean layouts.

Use visual elements such as:

* n8n workflow diagrams
* AI/Groq visual
* Google Workspace icons
* Database diagrams
* Decision diamonds
* Arrows
* Process flows
* Dashboard-style analytics
* Minimal icons

Use consistent typography and spacing.

Keep each slide concise:

* Maximum 5–7 major bullet points
* Prefer diagrams and visual workflows over paragraphs
* Use short technical explanations
* Highlight important technologies with visual emphasis

Use consistent terminology throughout:

**n8n**
**Google Sheets**
**Google Drive**
**Gmail**
**Google Meet**
**Groq AI**
**AI Score**
**Recommendation**
**Candidate ID**
**Recruitment Analytics**

The presentation must clearly demonstrate that **n8n is the automation/orchestration engine, Google Workspace provides data/storage/communication services, and Groq provides AI-based resume evaluation.**

Do not add technologies that are not part of the project.

Make the final presentation look like a **real implemented AI automation project**, not a theoretical concept.
