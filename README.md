# AI Comic Studio
### A Multi-Character Generative AI Pipeline for Visual Storytelling

AI Comic Studio is a collaborative Software Engineering Capstone Project developed at **OSTİM Technical University (2026)**.

The project presents a multi-character generative AI pipeline for visual storytelling. It combines generative image models with an interactive comic creation workspace to support character identity consistency and multi-character scene generation.

---
## Final Project Poster

![AI Comic Studio - Final Academic Poster](poster-1.jpg)

## 1. Problem Definition

Traditional comic creation requires significant artistic skills, time, and financial resources.

Existing generative AI tools face several challenges:

- Maintaining character consistency across multiple scenes.
- Generating multiple distinct characters within a single panel.
- Addressing concept bleeding between characters during image generation.
- Providing an integrated workspace for comic layout and dialogue arrangement.

## 2. Project Objectives

### Zero-Shot Identity

Use **PuLID** and **IP-Adapter** for biometric character identity anchoring without requiring additional model training.

### Spatial Coherence

Leverage the **FLUX.1 Transformer** to address concept bleeding when generating panels containing multiple distinct characters.

### Unified Workspace

Develop an interactive **React/Konva** drag-and-drop canvas for comic layout assembly and speech bubble typesetting.

---

## 3. System Architecture

The project follows a decoupled architecture consisting of three main components:

1. **Frontend:** Next.js / React application.
2. **Backend:** FastAPI backend with SQLite database.
3. **AI Generation Environment:** Headless ComfyUI running on a Google Colab GPU.

The overall architecture connects the frontend, backend, and remote AI generation environment.

### Architecture Workflow

```mermaid
flowchart TD
    A["Creator"] --> B["Next.js / React Frontend"]
    B -->|"HTTP API Requests / Static Files (ngrok when hosted on Colab)"| C["FastAPI Backend"]
    
    C <--> D["SQLite Database"]
    
    C -->|"ComfyUI HTTP API"| E["ComfyUI on Google Colab GPU"]
    
    E --> F["FLUX.1 + PuLID + IP-Adapter + LoRA"]
    F --> G["AI-Generated Comic Images"]
    G --> C
    C --> B
```

### 3.1 Frontend Layer

**Technologies:** Next.js, React, Konva.js

The frontend provides the main interactive workspace for comic creation.

Main components include:

- **Studio Canvas:** Interactive workspace for comic layout and panel arrangement.
- **Character Manager:** Interface for managing character references.
- **Drag-and-Drop Editing:** Visual arrangement of comic elements.
- **Speech Bubble Typesetting:** Adding and arranging dialogue elements.

### 3.2 Backend Layer

**Technology:** Python FastAPI

The backend provides the application and communication layer connecting the frontend with the AI generation environment.

Main components include:

- FastAPI backend and API router.
- SQLite database.
- HTTP POST requests and static file communication.
- Communication with the remote AI generation environment.

### 3.3 AI Generation Layer

**Technologies:** ComfyUI, FLUX.1, PuLID, LoRA

The AI generation environment runs through a headless ComfyUI orchestrator on a Google Colab GPU.

The illustrated generation pipeline includes:

- **ComfyUI:** AI workflow orchestration.
- **FLUX.1:** Generative image inference.
- **PuLID:** Identity-related character conditioning.
- **LoRA:** Model adaptation technique used in the generation workflow.

For the Google Colab deployment, ngrok exposes the FastAPI backend to the frontend. The FastAPI backend communicates with ComfyUI through its HTTP API to submit generation workflows and retrieve generated images.

---

## 4. Technology Stack

| Component | Technology |
|---|---|
| Frontend Framework | Next.js |
| Frontend Library | React |
| Programming Language | TypeScript |
| State Management | Zustand |
| Interactive Canvas | Konva.js |
| Backend Language | Python |
| Backend Framework | FastAPI |
| API Validation | Pydantic |
| Database | SQLite |
| Database ORM | SQLAlchemy |
| AI Workflow Orchestration | ComfyUI |
| Generative Model | FLUX.1 |
| Identity Conditioning | PuLID, IP-Adapter |
| Model Adaptation | LoRA |
| GPU Environment | Google Colab |
| Remote Communication | ngrok, HTTP API |

## 5. System Outputs

The project demonstrates three main system outputs:

### 5.1 Biometric Identity Generation Panel

Demonstrates AI-based character identity generation and reference-based character consistency.

### 5.2 Drag-and-Drop Comic Assembly Canvas

An interactive workspace for arranging comic panels and editing comic elements.

### 5.3 Final AI-Generated Typeset Comic Page

A completed comic page combining AI-generated illustrations, panel layouts, and speech bubbles.

---

## 6. Research Team

| Team Member | Project Role |
|---|---|
| Yousef Elgabry | Full Stack |
| Mahmoud Abdelwahab | Backend / MLOps |
| Khaled Alkhalaf | MLOps |
| Abdallah Elgamasy | MLOps |

### Project Advisor

**Prof. Dr. Meltem Eryılmaz**

Faculty of Engineering  
Department of Software Engineering  
OSTİM Technical University

---

## 7. Project Goal

AI Comic Studio explores how generative AI, identity-conditioning techniques, and interactive web technologies can be combined into a unified platform for multi-character visual storytelling.

The project focuses on addressing character identity consistency, spatial coherence, and the integration of AI-generated images into an interactive comic creation environment.
