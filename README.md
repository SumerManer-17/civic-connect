# CivicSense – AI‑Powered Smart Civic Issue Reporting System

CivicSense is an AI‑driven web platform designed to improve how urban and rural local bodies manage civic complaints. The system enables citizens to report real‑world civic issues using live image capture and location tagging, while Artificial Intelligence verifies, classifies, and prioritizes complaints to help authorities respond faster and more effectively.

---

## Problem Statement

Municipal authorities receive a large volume of civic complaints through inefficient and unverified platforms. Fake, duplicate, and low‑priority complaints consume administrative resources, while critical issues remain unresolved due to lack of prioritization. Existing systems also fail to track recurring problem areas, resulting in delayed responses and poor resource allocation.

---

## Solution Overview

CivicSense provides an intelligent, automated complaint management system that:
- Verifies complaint authenticity using AI
- Detects fake and duplicate submissions
- Classifies issue types automatically
- Assigns severity and priority levels
- Clusters similar complaints
- Supports data‑driven civic planning

---

## Key Features

### Citizen Portal
- Live camera‑based issue reporting
- Automatic location detection using OpenStreetMap
- Interactive map with draggable marker
- Simple and accessible reporting interface
- Complaint submission status tracking

### Authority Dashboard
- Verified complaint feed with image preview
- Issue type classification
- Severity and priority indicators
- Duplicate complaint clustering
- Filters by issue type and severity
- Status updates for resolution tracking

### AI Capabilities (MVP)
- AI‑based image verification
- Fake and proxy complaint detection
- Automatic severity & priority scoring
- Duplicate complaint clustering
- Predictive analytics for recurring civic issues

---

## System Architecture (High Level)

Citizen Web App  
→ Backend API  
→ AI Processing Service  
→ Database  
→ Authority Dashboard

---

## Tech Stack

### Frontend
- React.js
- Tailwind CSS
- Leaflet.js (OpenStreetMap integration)

### Backend
- Node.js
- Express.js

### Database
- PostgreSQL / MongoDB

### AI & Image Processing
- Python
- CNN‑based image classification
- OpenCV
- PyTorch / TensorFlow (mocked in MVP)

### Authentication & Security
- JWT‑based authentication
- Role‑based access (Citizen / Authority)

---

## MVP Scope

✔ AI‑based complaint verification  
✔ Fake and duplicate complaint detection  
✔ Severity and priority scoring  
✔ Complaint clustering  
✔ Intelligent prioritization (not first‑come based)  
✔ Interactive maps and dashboards  

---

## Social Impact

- Faster resolution of high‑risk civic issues  
- Reduced administrative workload  
- Better planning through data insights  
- Improved transparency and public trust  
- Practical application of AI for social good  

---

## How to Run (Prototype)

```bash
# Install dependencies
npm install

# Start frontend
npm start

# Start backend
node server.js
