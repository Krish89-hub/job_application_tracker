# job_application_tracker

The system aims to:
* Be a monitoring software to keep track of all job application information
* Improve organisation and visibility of Job search activities.
* Reduce the risk of missed opportunities, deadlines, interviews, and follow-ups.
* Enable to track application progress from initial interest through to final outcome.
* Provide analytical insights that helps evaluate and improve job search strategy
* (Optional) Store and manage application-related documents such as resumes and cover letters.
* Deliver a secure, user-friendly, and accessible web-based solution.


The system follows a three-tier web application architecture: frontend, backend API, and Database.
* The frontend provides the user interface and allows users to interact with the system through a web browser.
* The backend API received requestfrom the frontend, applies business logic, validate data, manages authentication, and communicates with the database.
* The PostgreSQL database stores user accounts, job applications, company information, application status, and related notes.

This architecture separates presentation, business logic, and data storage, mkaing the system easier to maintain, test, and scale.

Mermaid Architecure Diagram:
```mermaid
flowchart LR
    U[User / Job Seeker] --> B[Web Browser]

    B --> F[Frontend Application<br/>React / HTML / CSS / JavaScript]

    F -->|HTTP requests<br/>GET / POST / PUT / DELETE| API[Backend API<br/>Python FastAPI]

    API --> AUTH[Authentication Logic<br/>Login / Register / Password Check]

    API --> LOGIC[Application Logic<br/>Create, View, Update, Delete Jobs]

    API --> DB[(PostgreSQL Database)]

    DB --> T1[Users Table]
    DB --> T2[Job Applications Table]
    DB --> T3[Companies Table]
    DB --> T4[Notes / Status History Table]

    API --> F
    F --> B
    B --> U
```

