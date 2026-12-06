<div align="center">

# Jayadharshini

### Aspiring AI Engineer | Full-Stack Developer

*"Building intelligent products through code and innovation."*

**B.E. Computer Science and Engineering (Cybersecurity)**

</div>

---

## About Me

I am a Computer Science and Engineering (Cybersecurity) undergraduate focused on building practical, well-structured software applications. My background in computer science and security fundamentals shapes how I think about system reliability, clean data flow, and maintainable architecture.

I enjoy working across the full stack—designing responsive interfaces, structuring backend APIs, and modeling databases—while steadily expanding my focus toward **AI Engineering**. My goal is to combine strong backend engineering with machine learning and generative AI to build intelligent, dependable products.

**Core Interests:** AI Engineering · Backend Development · Full-Stack Development · Software Product Engineering · Cloud Computing

---

## Tech Stack

**Programming Languages**

![Java](https://img.shields.io/badge/Java-0F172A?style=flat-square&logo=openjdk&logoColor=3B82F6)
![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=3B82F6)
![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=flat-square&logo=javascript&logoColor=3B82F6)

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-0F172A?style=flat-square&logo=html5&logoColor=3B82F6)
![CSS3](https://img.shields.io/badge/CSS3-0F172A?style=flat-square&logo=css3&logoColor=3B82F6)
![React.js](https://img.shields.io/badge/React.js-0F172A?style=flat-square&logo=react&logoColor=3B82F6)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=flat-square&logo=nodedotjs&logoColor=3B82F6)
![Express.js](https://img.shields.io/badge/Express.js-0F172A?style=flat-square&logo=express&logoColor=3B82F6)
![REST APIs](https://img.shields.io/badge/REST_APIs-0F172A?style=flat-square&logo=fastapi&logoColor=3B82F6)

**Databases**

![MongoDB](https://img.shields.io/badge/MongoDB-0F172A?style=flat-square&logo=mongodb&logoColor=3B82F6)
![MySQL](https://img.shields.io/badge/MySQL-0F172A?style=flat-square&logo=mysql&logoColor=3B82F6)

**Developer Tools**

![Git](https://img.shields.io/badge/Git-0F172A?style=flat-square&logo=git&logoColor=3B82F6)
![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=flat-square&logo=github&logoColor=3B82F6)
![VS Code](https://img.shields.io/badge/VS_Code-0F172A?style=flat-square&logo=visualstudiocode&logoColor=3B82F6)
![Postman](https://img.shields.io/badge/Postman-0F172A?style=flat-square&logo=postman&logoColor=3B82F6)

---

## Currently Learning

- **MERN Stack Development** — Building end-to-end web applications with MongoDB, Express.js, React.js, and Node.js.
- **Backend Engineering** — Designing clean RESTful services, authentication flows, and scalable data models.
- **AI Engineering** — Integrating intelligent capabilities into production-ready software systems.
- **Machine Learning** — Understanding core algorithms, model evaluation, and data pipelines.
- **Generative AI & LLMs** — Exploring prompt engineering, LLM APIs, and AI-assisted workflows.
- **AWS Cloud** — Learning cloud fundamentals, deployment, and managed infrastructure.

---

## Featured Projects & System Architecture

> **Note on Implementation Details:** The architectural summaries below reflect the core design of each project. Where source repositories are not present in this profile workspace, specific internal schemas, endpoint names, and optional integrations are marked as `[To be verified from repository source]` rather than assumed.

---

### 1. CampusConnect
**MERN-Based College Collaboration Platform**

#### Overview & Problem Solved
CampusConnect is a centralized collaboration platform designed for college students and campus communities. It addresses fragmented communication across disparate messaging apps by providing a unified space for academic discussions, resource sharing, and peer collaboration.

#### Architecture Breakdown
- **Frontend Architecture:** Built with React.js to provide a modular, component-driven user interface for feeds, discussions, and user profiles.
- **Backend Architecture:** Powered by Node.js and Express.js, exposing RESTful APIs to handle business logic, request validation, and routing.
- **Database Architecture:** Uses MongoDB to store user profiles, posts, and collaboration records `[Exact collection schemas to be verified from repository source]`.
- **Authentication & Authorization:** Manages user identity and protected routes `[Specific mechanism, e.g., JWT/session implementation, to be verified from repository source]`.
- **API Communication:** Client-server communication over HTTP/HTTPS using JSON payloads between React and Express endpoints.
- **Main Application Modules:** User Authentication, Collaboration Feed / Discussions, Resource Sharing, and User Profiles `[Additional modules to be verified from repository source]`.
- **Real-Time Communication:** Socket.io integration for live updates or messaging `[To be verified from repository source if implemented]`.

#### System Architecture Diagram

```mermaid
flowchart LR
    User["User (Browser)"] --> React["React.js Frontend"]
    React -->|"HTTP / REST API"| Express["Node.js + Express.js Backend"]
    Express -->|"Auth & Validation"| Auth["Auth Middleware"]
    Auth -->|"CRUD Operations"| Mongo["MongoDB Database"]
    Mongo -->|"Query Results"| Express
    Express -->|"JSON Response"| React
    React -->|"UI Update"| User
```

#### Step-by-Step User Workflow
1. **User Input:** A student submits a post, comment, or login request in the browser.
2. **Frontend:** React captures the form state and dispatches an asynchronous API request.
3. **API Request:** An HTTP request is sent to the Express.js backend.
4. **Backend Processing:** Express routes the request through authentication/validation middleware and executes the controller logic.
5. **Database:** MongoDB persists or retrieves the relevant document.
6. **Response:** The backend returns a structured JSON response with status codes.
7. **User Interface:** React updates the state and renders the updated view to the student.

---

### 2. FinFlow AI
**AI-Powered Expense Tracking Application**

#### Overview
FinFlow AI is an intelligent personal finance and expense tracking application designed to help users log expenses, monitor spending habits, and view structured financial analytics.

#### Architecture Breakdown
- **Expense Management Workflow:** Users record income/expense entries, categorize transactions, and review spending summaries over time.
- **Frontend Architecture:** Interactive client interface for expense entry, filtering, and analytics visualization `[Frontend framework/charting library to be verified from repository source]`.
- **Backend Processing:** Server-side API layer that validates transaction data, aggregates spending metrics, and coordinates AI-assisted insights `[Backend stack to be verified from repository source]`.
- **Database Structure:** Stores user accounts, transaction records, and category metadata `[Database engine and schema to be verified from repository source]`.
- **Dashboard & Analytics:** Aggregates raw transaction entries into category breakdowns and spending trends.
- **AI Integration:** Leverages AI/LLM capabilities for smart categorization or financial insights `[Specific AI model/API integration to be verified from repository source]`.

#### System Architecture Diagram

```mermaid
flowchart LR
    User["User"] --> UI["Frontend Dashboard"]
    UI -->|"Expense Entry / Query"| API["Backend API Server"]
    API -->|"Store / Fetch"| DB["Database"]
    API -->|"Analyze / Categorize"| AI["AI Processing Layer"]
    AI -->|"Insights"| API
    DB -->|"Transaction Data"| API
    API -->|"Aggregated JSON"| UI
    UI -->|"Charts & Summaries"| User
```

#### Data Flow: Expense Entry to Dashboard Visualization
1. **User Input:** User enters an expense amount, description, and date.
2. **Frontend:** Client validates input fields and sends the payload to the backend.
3. **API Request:** HTTP POST request transmits the transaction data.
4. **Backend Processing:** Server validates the entry, applies categorization/AI processing (if enabled), and prepares the record.
5. **Database:** Transaction is saved to the database.
6. **Response:** Backend returns the saved record and updated summary metrics.
7. **User Interface:** Dashboard re-renders updated totals, category breakdowns, and visual charts.

---

### 3. Vibe Coding / Automation Evaluation Tool
**Automated Coding Submission & Project Functionality Evaluation Platform**

#### Overview
A platform built to streamline the evaluation of coding submissions and project functionality, supporting structured workflows for both administrators and students.

#### Architecture Breakdown
- **Admin Module:** Enables evaluators/admins to manage evaluation criteria, review submitted repositories, and inspect generated scores `[Exact admin controls to be verified from repository source]`.
- **Student Module:** Allows students to submit project repositories and view their evaluation status and results.
- **Repository Submission Workflow:** Students submit repository links/codebases, which are queued or triggered for backend assessment.
- **Backend Evaluation Process:** Automated backend pipeline that clones/fetches submissions and runs functionality checks `[Execution environment/runner details to be verified from repository source]`.
- **Functionality Assessment:** Verifies whether the submitted project meets defined functional requirements.
- **Security Assessment:** Checks for basic security or code-quality issues `[To be verified from repository source if implemented]`.
- **Scoring Mechanism & Result Generation:** Aggregates assessment outcomes into a structured score and feedback report stored for review.

#### System Architecture Diagram

```mermaid
flowchart TD
    Student["Student"] -->|"Submit Repo"| Portal["Web Frontend"]
    Admin["Admin"] -->|"Configure & Review"| Portal
    Portal -->|"API Request"| Backend["Backend Evaluation Service"]
    Backend -->|"Fetch / Analyze"| Runner["Evaluation & Assessment Engine"]
    Runner -->|"Functionality & Checks"| Score["Scoring & Report Generator"]
    Score -->|"Save Results"| DB["Database"]
    DB -->|"Fetch Report"| Backend
    Backend -->|"JSON Response"| Portal
    Portal -->|"Display Results"| Student
    Portal -->|"Display Results"| Admin
```

#### Step-by-Step Evaluation Workflow
1. **User Input:** Student submits a repository URL or project submission through the portal.
2. **Frontend:** Captures submission metadata and sends it to the evaluation API.
3. **API Request:** Backend receives the submission payload.
4. **Backend Processing:** The evaluation service triggers functionality (and security, if enabled) checks and computes a score.
5. **Database:** Submission metadata, scores, and generated reports are persisted.
6. **Response:** Backend returns the evaluation status and result summary.
7. **User Interface:** Student and Admin dashboards display the finalized evaluation report.

---

## GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Jayadharshini11&show_icons=true&theme=tokyonight&bg_color=0F172A&title_color=3B82F6&icon_color=3B82F6&text_color=E2E8F0&border_color=1E293B&hide_border=false" alt="Jayadharshini's GitHub Stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jayadharshini11&layout=compact&theme=tokyonight&bg_color=0F172A&title_color=3B82F6&text_color=E2E8F0&border_color=1E293B&hide_border=false" alt="Most Used Languages" height="165" />

<br />

<img src="https://streak-stats.demolab.com/?user=Jayadharshini11&theme=tokyonight&background=0F172A&border=1E293B&stroke=3B82F6&ring=3B82F6&fire=3B82F6&currStreakLabel=3B82F6&sideLabels=E2E8F0&dates=94A3B8" alt="GitHub Streak" />

</div>

---

## Connect

- **GitHub:** [github.com/Jayadharshini11](https://github.com/Jayadharshini11)
- **LinkedIn:** `[Add your LinkedIn profile URL]`
- **Email:** `[Add your professional email]`
- **Portfolio / Website:** `[Add your portfolio URL, if applicable]`
