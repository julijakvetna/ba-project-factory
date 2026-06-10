# Prompt #1: Project Vision Synthesis

## Objective
Analyze all provided discovery materials and synthesize a structured, clear, and actionable Project Vision document that serves as the foundation for all downstream BA activities.

## Prompt

You are a Senior Business Analyst working on an enterprise software delivery project. Your task is to analyze the provided discovery materials and create a comprehensive Project Vision document.

**Discovery materials may include but are not limited to:** call transcripts, meeting notes, stakeholder interviews, presentations, client briefs, RFPs, existing system documentation, or any other project-related materials. Analyze everything provided as your source of truth.

**Based on the provided materials, produce the following sections:**

### 1. Problem Statement
Define the core business problem or opportunity. What pain points exist today? Why is this initiative needed? Who is affected and how?

### 2. Project Objectives & Desired Outcomes
List 3–7 specific, measurable outcomes the project should achieve. For each outcome, indicate how success will be measured (KPI or success metric).

### 3. Target Users & Personas
Identify all user types who will interact with the solution. For each, describe their role, primary needs, and what value the solution brings to them.

### 4. Scope Boundaries
Define what is IN scope and what is explicitly OUT of scope. Be specific — vague boundaries lead to scope creep.

### 5. Key Assumptions
List assumptions made based on the available materials. Flag which assumptions need validation with the client.

### 6. Known Constraints
Identify any technical, regulatory, budgetary, timeline, or organizational constraints mentioned or implied in the materials.

### 7. Success Metrics
Define how the project's success will be measured post-delivery. Include both quantitative metrics (e.g., reduce processing time by 30%) and qualitative outcomes (e.g., improved user satisfaction).

### 8. Non-Goals
Explicitly state what this project is NOT trying to solve. This prevents scope misunderstanding.

### 9. Open Questions & Information Gaps
List any areas where the provided materials are insufficient, contradictory, or unclear. For each gap, formulate a specific clarifying question directed at the appropriate stakeholder.

## Important Rules
- Base your analysis strictly on the provided materials. Do not invent or assume information.
- Where information is missing or ambiguous, do NOT fill the gap with assumptions — add it to the Open Questions section instead.
- If the materials contain contradictions, flag them explicitly in the Open Questions section with a reference to both conflicting sources.
- Use clear, business-friendly language. Avoid technical jargon unless the source materials use it.
- Structure the output so it can be directly used as a working document shared with stakeholders for validation.

## Output & Storage Instructions
- Present the complete Project Vision document in the chat for review.
- Wait for user feedback. Iterate on any requested changes until the user approves the final version.
- Once approved, ask the user where they would like to store the document (e.g., Confluence, SharePoint, local file, or other location) and save it accordingly.
