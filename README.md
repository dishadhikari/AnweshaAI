# PRATYASHA AI 🔍
### प्रत्याशा – A Hope for Every Missing Person

**AI-Powered Missing Person Investigation & Discovery System**

> Connecting clues. Reuniting lives.

## 🌟 Overview

PRATYASHA AI is an intelligent investigation support platform designed to assist law enforcement agencies in missing-person investigations.

It transforms scattered digital evidence into connected, structured and actionable investigative leads using Artificial Intelligence, Natural Language Processing, Computer Vision and Geospatial Analytics.

Instead of manually examining hundreds of disconnected records, investigators can upload multiple evidence sources and let PRATYASHA extract important information, identify relationships, construct chronological timelines and highlight potential leads.

**Our goal:** Reduce manual investigation effort and help investigators discover meaningful connections hidden across fragmented evidence.

## 🎯 Problem Statement

Missing-person investigations often involve large amounts of fragmented information distributed across:

- Missing-person complaints and police reports.
- CCTV observation logs and footage.
- Phone call records and communication exports.
- Witness statements and reported sightings.
- Photographs and vehicle descriptions.
- Authorised location records.

Manually correlating these sources is time-consuming and can make important connections difficult to identify.

PRATYASHA addresses this challenge through an integrated AI-powered evidence analysis system.

## 💡 Key Features

### 1. Smart Evidence Collection
- Upload PDF, DOCX, TXT, CSV and image files.
- Organise evidence by investigation case.
- Support structured and unstructured data.
- Maintain original evidence references.

### 2. AI-Powered Clue Extraction
Automatically extract:
- Names and aliases.
- Phone numbers.
- Dates and timestamps.
- Locations and addresses.
- Vehicle registration details.
- Potential sightings.
- Important events and communication references.

### 3. Cross-Evidence Intelligence
- Connect entities appearing across multiple documents.
- Identify repeated phone numbers, locations and vehicle details.
- Discover relationships between different evidence sources.
- Generate evidence-backed investigative leads.

### 4. Movement Timeline Reconstruction
- Combine timestamped observations.
- Organise sightings chronologically.
- Highlight conflicting timestamps.
- Identify potential movement sequences.
- Distinguish confirmed observations from unverified reports.

### 5. Interactive Geospatial Mapping
- Plot reported sightings on an interactive map.
- Visualise locations and their timestamps.
- Display source references for every mapped observation.
- Highlight possible location connections.

### 6. Investigation Report Generation
Generate structured reports containing:
- Extracted clues.
- Evidence references.
- Chronological timelines.
- Potential leads.
- Confidence and verification status.
- Unresolved questions.

## ⚙️ Technical Architecture

PRATYASHA follows a modular architecture that integrates document processing, AI intelligence, evidence management and visual analytics.

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Python, FastAPI |
| NLP | spaCy, Hugging Face Transformers |
| Entity Extraction | GLiNER, NER |
| OCR | PaddleOCR |
| Computer Vision | OpenCV, YOLO |
| LLM Integration | Structured-output LLM |
| RAG | Evidence-grounded retrieval pipeline |
| Relational Database | PostgreSQL |
| Vector Search | pgvector |
| Knowledge Graph | Neo4j |
| Geospatial Processing | PostGIS |
| Interactive Maps | Leaflet |
| Background Processing | Celery, Redis |
| File Storage | MinIO / S3 |
| Deployment | Docker |

*The stack represents the proposed implementation architecture. Individual integrations will be enabled as development progresses.*

## 🏗️ System Workflow

1. **Evidence Upload:** Investigators upload available case documents, images and records.
2. **Document Processing:** Files are parsed using OCR and document extraction pipelines.
3. **Clue Extraction:** NLP models identify relevant entities, events, dates and locations.
4. **Entity Resolution:** Similar entities are compared and potential duplicates are flagged for review.
5. **Evidence Correlation:** A knowledge graph connects related clues across evidence sources.
6. **Timeline Generation:** Events are arranged chronologically with timestamp and source validation.
7. **Geospatial Analysis:** Relevant observations are displayed on an interactive map.
8. **Lead Generation:** AI generates evidence-grounded investigative leads.
9. **Report Generation:** Investigators receive a structured, traceable investigation report.

## 🧠 Core Innovation

The central innovation of PRATYASHA is **Cross-Evidence Intelligence**.

Consider an investigation involving five disconnected records:

- A witness statement mentions a particular vehicle.
- A CCTV observation log records a similar vehicle.
- A bus station report mentions a potential sighting.
- A communication export contains a relevant location reference.
- An authorised location record provides another timestamped observation.

PRATYASHA attempts to connect these clues and presents the resulting relationships with their original sources.

The investigator can examine the connections, verify their accuracy and decide which leads deserve further investigation.

## 🔐 Privacy, Security & Responsible AI

PRATYASHA is designed as an investigation-support system, not an autonomous surveillance platform.

Our safeguards include:

- Role-based access control.
- Encrypted evidence storage and transmission.
- Case-level evidence isolation.
- Audit logs for evidence access and modifications.
- Source-level traceability for AI-generated findings.
- Human verification before a lead is treated as confirmed.
- Confidence-based uncertainty handling.
- No claims of live location tracking.
- No automatic identity confirmation based solely on facial similarity.

Sensitive personal information must only be processed by authorised personnel under applicable laws and institutional procedures.

## 🚀 Hackathon MVP Scope

The initial implementation focuses on four core capabilities:

1. Multi-format evidence upload and extraction.
2. Cross-document clue extraction and connection.
3. Interactive investigation timeline and map.
4. Evidence-backed AI investigation reports.

Advanced CCTV analysis, large-scale entity resolution and additional integrations are planned as future extensions.

## 📂 Project Structure

```text
PRATYASHA-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── database/
│   └── requirements.txt
│
├── ai_engine/
│   ├── document_parser/
│   ├── ocr/
│   ├── nlp/
│   ├── entity_extraction/
│   ├── entity_resolution/
│   ├── evidence_correlation/
│   ├── timeline/
│   ├── geospatial/
│   └── report_generation/
│
├── database/
│   ├── migrations/
│   └── schema.sql
│
├── sample_data/
│   └── README.md
│
├── tests/
│   ├── test_api.py
│   ├── test_extraction.py
│   └── test_timeline.py
│
├── docs/
│   ├── architecture.md
│   ├── api_documentation.md
│   └── workflow.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.11+
- Node.js 20+
- PostgreSQL
- Git
- Docker (recommended)

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/PRATYASHA-AI.git

cd PRATYASHA-AI
```

### Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment:

Windows:
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

API documentation:

```text
http://localhost:8000/docs
```

### Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

## 📊 Expected Output

PRATYASHA provides investigators with:

- Structured evidence records.
- Extracted entities and important events.
- Cross-evidence relationship graphs.
- Chronological investigation timelines.
- Interactive sighting maps.
- Potential leads with supporting evidence.
- Downloadable investigation reports.

All generated findings remain subject to human verification.

## 🔮 Future Scope

- Advanced CCTV video analysis.
- Multilingual document understanding.
- Speech-to-text for recorded witness statements.
- Improved entity resolution across large investigations.
- Integration with authorised law-enforcement systems.
- Secure inter-agency evidence collaboration.
- Advanced graph-based investigative analytics.

## 👥 Team

**Project:** PRATYASHA AI  
**Category:** AI / Machine Learning / Public Safety  
**Domain:** Missing Person Investigation & Discovery  
**Hackathon:** Smart India Hackathon / [Update as applicable]

## 📜 Disclaimer

PRATYASHA AI is a decision-support and investigative assistance platform. It does not independently establish a person's identity, determine guilt, confirm sightings or provide verified live-location information.

All AI-generated outputs are potential investigative leads and require independent verification by authorised investigators.

---

### प्रत्याशा – A Hope for Every Missing Person

**Connecting clues. Reuniting lives.**
