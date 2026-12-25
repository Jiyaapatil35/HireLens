# HireLens – AI-Powered Recruitment & Interview Platform

**HireLens** is a full-stack recruitment and interview management platform designed to simplify the hiring process through AI-powered resume screening, intelligent candidate evaluation, HR collaboration, live interviews, and coding assessments.

The platform connects companies, HR professionals, and candidates in a unified environment, making recruitment more organized, efficient, and transparent. It also provides candidates with a dedicated mock interview studio to practice and improve their technical interview skills.



##  Project Overview

HireLens streamlines the complete recruitment lifecycle, from job creation and candidate applications to resume evaluation, interview scheduling, technical assessments, and final hiring decisions.

It combines traditional recruitment workflows with AI-assisted evaluation and real-time communication tools to improve the overall hiring experience.



### Core Workflow

1. **Company Registration:** Companies create accounts and manage their recruitment activities.
2. **Job Management:** Companies create, publish, and manage job openings with detailed requirements.
3. **HR Assignment:** Companies invite HR professionals and assign recruitment responsibilities.
4. **Candidate Applications:** Candidates explore job opportunities and apply with their resumes and profiles.
5. **AI Resume Screening:** Applications are evaluated against job requirements to generate skill-match insights and shortlist recommendations.
6. **Interview Scheduling:** HR professionals schedule individual or batch interviews with candidates.
7. **Live Interviews:** Candidates participate in technical interviews through integrated interview rooms.
8. **AI-Assisted Evaluation:** Interview answers are evaluated using structured rubrics, generating feedback and performance reports.
9. **Final Hiring Decision:** HR and company representatives review reports, record decisions, and release feedback to candidates.



## Key Features

### 1. Role-Based Authentication & Dashboards
- Separate interfaces for Companies, HR Professionals, and Candidates.
- Secure authentication and session management.
- Role-based access control and protected resources.
- Company onboarding and email OTP verification.
- Password recovery and contact verification features.

### 2. Job & Recruitment Management
- Create, edit, publish, unpublish, and close job openings.
- Define job descriptions, required skills, experience, salary, work mode, and interview rounds.
- Manage candidate applications and recruitment stages.
- Assign jobs and candidates to accepted HR professionals.
- Track recruitment progress through dedicated dashboards.

### 3. AI-Powered Resume Screening
- Upload PDF resumes, including scanned documents.
- Extract resume information using PDF parsing and OCR.
- Compare candidate skills and experience against job requirements.
- Generate criterion-based resume matching insights.
- Automatically shortlist candidates based on configurable matching criteria.
- Review evidence supporting individual matching scores.

### 4. HR Management & Interview Scheduling
- Invite HR professionals to join a company.
- Accept or reject HR assignment requests.
- Assign recruitment responsibilities.
- Schedule individual or batch interviews.
- Manage separate schedules for different interview rounds.
- Receive in-app notifications and optional email/SMS notifications.

### 5. Live Interview System
- Real-time interview rooms using WebRTC and Socket.IO.
- Camera and microphone controls.
- Device availability checks before interviews.
- Technical interview questions and answer submission.
- Private interviewer notes.
- Real-time communication and interview session management.

### 6. AI-Assisted Interview Evaluation
- Generate technical interview questions based on job requirements and candidate skills.
- Evaluate answers using structured assessment rubrics.
- Assess technical knowledge, problem-solving ability, and explanation clarity.
- Generate strengths, weaknesses, and improvement suggestions.
- Provide evidence-based assessment reports.
- Allow HR professionals to override AI assessments with human judgment.

### 7. Coding Assessment Environment
- Integrated coding editor powered by Monaco Editor.
- Support for Java, Python 3, and JavaScript.
- Isolated code execution through Judge0.
- Coding questions and test-case evaluation.
- Coding performance reports based on actual execution results.
- Save coding submissions and interview-related snapshots.

### 8. Candidate Mock Interview Studio
- Dedicated private practice environment.
- Technical interview practice using question templates.
- Configurable topics and difficulty levels.
- Coding exercises and answer submissions.
- AI-assisted feedback to help candidates identify improvement areas.

### 9. Interview Reports & Performance Analytics
- Structured interview evaluation reports.
- Technical and problem-solving performance insights.
- Candidate strengths and improvement areas.
- Human hiring decisions with explanations.
- PDF report generation and export.
- Historical performance comparison.
- Controlled report visibility for candidates.

### 10. Optional Interview Monitoring
- Local face-count monitoring using MediaPipe.
- Detection of no-face and multiple-face conditions.
- Consent-based monitoring for hiring interviews.
- Contextual integrity event timelines.
- Optional coding activity snapshots.

Monitoring is designed to provide supporting session evidence, not definitive proof of misconduct. The system does not implement emotion or lie detection.



## Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Real-Time Communication | Socket.IO |
| Video Interviews | WebRTC |
| Code Editor | Monaco Editor |
| Code Execution | Judge0 |
| AI Integration | OpenAI-compatible LLM APIs |
| Speech Recognition | Speech-to-Text API |
| OCR & Document Processing | PDF Parsing, OCR |
| Computer Vision | MediaPipe |
| Testing | Vitest, Automated API and Integration Tests |
| Deployment | Docker, Caddy, Redis, Cloudflare Tunnel |



## Installation & Setup

### Prerequisites

Make sure the following are installed:

- Node.js 24 LTS
- npm
- MongoDB 7.x or MongoDB Atlas
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/hirelens.git
cd hirelens
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create your environment configuration file:
```bash
cp .env.example .env
```
Update the environment variables according to your local setup and required integrations.

### 4. Install Required Assets
```bash
npm run setup:assets
```

### 5. Start MongoDB
Start a local MongoDB instance:
```bash
npm run db:local
```
Alternatively, use MongoDB Atlas or Docker Compose.

### 6. Start the Development Server
```bash
npm run dev
```
Open the application: http://localhost:5173
The frontend runs on port 5173, while the backend API runs on port 4000.
Register your own account to access the platform.

## External Integrations

HireLens supports multiple external services to provide its advanced functionality.

| Integration | Purpose |
|---|---|
| LLM API | Technical question generation and interview evaluation |
| Speech-to-Text API | Convert spoken interview answers into text |
| Judge0 | Secure execution of candidate code |
| WebRTC / TURN | Real-time audio and video communication |
| MediaPipe | Local face-count monitoring |
| SMTP / Email Adapter | Email verification and notifications |
| SMS Provider | Optional SMS notifications |
| MongoDB | Persistent application data |
| Redis | Optional distributed rate limiting and real-time scaling |

**Note:** External integrations require individual configuration and valid API credentials. Some features operate in a limited mode when their respective providers are not configured.



## Testing & Verification

HireLens includes automated tests covering application functionality, backend APIs, database operations, security, and integrations.

Run the following commands:

```bash
npm run typecheck
npm run build
npm test
npm run audit
```

The project has passed **501 automated tests across 48 test files**, along with 28 additional Python decoder/evaluator tests in the documented verification run.

Automated tests validate application logic and provider contracts. They do not independently establish real-world hiring accuracy, physical device reliability, or live third-party service availability.



## Security & Privacy

HireLens includes several security and privacy measures:

- Password hashing and secure session management.
- Role-based and tenant-level access control.
- Protected interview rooms and authorized real-time communication.
- Server-side API credential management.
- Candidate code execution through Judge0.
- Consent-based interview monitoring.
- Controlled access to interview recordings and reports.
- Restricted access to private candidate information.

**Security Note:** API keys and credentials must be stored in server-side environment variables and never exposed through frontend configuration.



## Current Project Status

HireLens is an actively developed full-stack project.

The core recruitment workflow, resume screening, HR assignment, interview management, coding assessments, AI-assisted evaluation, and reporting features have been implemented.

Some production capabilities still require configuration and live verification:

- Production hosting and domain configuration.
- External email and SMS delivery.
- Verified company onboarding.
- Public cross-network WebRTC communication.
- Production Judge0 integration.
- Microphone and camera validation across devices.
- Further validation of AI evaluation quality and optional monitoring.

The application has been validated locally. A fully operational production deployment requires owner-controlled infrastructure and external service accounts.



## Project Objective

The primary objective of HireLens is to build an intelligent, centralized recruitment platform that reduces manual hiring effort, improves candidate evaluation workflows, and makes technical interviews more accessible.

By combining AI-assisted resume screening, structured interview evaluation, real-time communication, and coding assessments, HireLens aims to make recruitment more efficient while keeping important hiring decisions under human control.


*HireLens – Making Recruitment Smarter, Simpler, and More Structured.*
