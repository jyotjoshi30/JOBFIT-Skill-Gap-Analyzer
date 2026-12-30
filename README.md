# 🎯 JOBFIT: Job–Resume Matching & Skill-Gap Analysis System

A candidate-side requirement-analysis, weighted skill-matching, and personalized learning roadmap system developed as a 4-member B.Tech CSE Minor Project (Group 11) at **Navrachana University, Vadodara**.

---

### 📌 Business Problem
Students and fresh graduates struggle to evaluate how closely their skills align with unstructured job descriptions—especially when the same competency appears under multiple aliases (e.g., `JS`, `JavaScript`, `ECMAScript`). Existing keyword checkers miss skill variants, recruiter ATS tools offer no candidate feedback, and generic course catalogs ignore skills the candidate already holds or prerequisite learning order.

---

### 🧑‍💼 My Role: Business Analyst & Project Documentation Lead
* **Requirements Engineering (IEEE Std 830 / ISO/IEC/IEEE 29148):** Co-authored the complete **40-page System Analysis & Project Report**, defining Functional Requirements across 8 modules (`M1–M8`), 14 Non-Functional Requirements (`NFR-01` to `NFR-14`), Acceptance Criteria (`T-01` to `T-09`), Risk Register, and Requirements Traceability Matrix.
* **Process & System Modeling:** Designed the **End-to-End Workflow**, **DFD Level 0 & Level 1**, **UML Use-Case Specifications (`UC-01` to `UC-10`)**, and conceptual data models.
* **Explainable Scoring & Roadmap Logic:** Specified deterministic rules for weighted skill coverage, prerequisite dependency closure, heuristic priority scoring, and staged learning roadmaps.

---

### ⚙️ Implemented 8-Module Functional Workflow (`M1–M8`)
1. **M1 – Resume Input & Text Extraction:** Accepts text-based `.pdf`, `.docx`, `.txt` (up to 5 MB), or pasted text with Unicode normalization and validation.
2. **M2 – Skill Extraction & Canonical Normalization:** Maps detected phrases and aliases against a curated knowledge base (`37 canonical skills`) and lets candidates review, add, or remove detected skills before matching.
3. **M3 – Job Selection & Requirement Extraction:** Supports 4 curated job profiles or custom pasted job descriptions, separating **Required** vs. **Preferred** skills.
4. **M4 – Explainable Weighted Match Scoring:** Computes a transparent coverage score weighting **Required skills at 1.0** and **Preferred skills at 0.5**:
   $$\text{Match Score} = \frac{(1.0 \times |C \cap R|) + (0.5 \times |C \cap P|)}{(1.0 \times |R|) + (0.5 \times |P|)} \times 100$$
5. **M5 – Skill-Gap & Prerequisite Closure Analysis:** Identifies missing required/preferred skills plus implicit missing prerequisite skills.
6. **M6 – Heuristic Skill Prioritization:** Ranks gaps using base weights (`Required = 100`, `Prerequisite = 60`, `Preferred = 40`) plus `+25` points per dependent missing skill unlocked.
7. **M7 – Prerequisite-Aware Topological Roadmap:** Orders missing skills into 3 stages (**Core Foundations**, **Core Competencies**, **Advanced & Specialization**) so prerequisites always precede dependent skills.
8. **M8 – Learning Resource Mapping & Duration Estimation:** Maps gaps to a curated catalogue (`74 learning resources`) and estimates study weeks from resource hours, difficulty weights, and weekly study hours.

---

### 📂 Project Documentation
* [`docs/JOBFIT_Project_Report.pdf`](docs/JOBFIT_Project_Report.pdf) — Complete 40-page Project & IEEE SRS Report (Requirements, DFDs, UML Use Cases, Architecture, Testing Matrix, Risk Register, and Traceability Matrix).

---

### 🖼️ System Workflow & Architecture Diagrams
![JOBFIT End-to-End Workflow](screenshots/jobfit_workflow.png)
![JOBFIT UML Use-Case Diagram](screenshots/jobfit_usecase.png)
![JOBFIT System Architecture](screenshots/jobfit_architecture.png)

### 🖥️ Live Prototype Interface
![JOBFIT Resume Upload & Target Job Selection](screenshots/jobfit_ui_upload.png)
![JOBFIT Weighted Match Score & Readiness Summary](screenshots/jobfit_ui_score.png)
![JOBFIT Skill Gap Report & 3-Stage Learning Roadmap](screenshots/jobfit_ui_roadmap.png)
