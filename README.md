# JanDhwani (जनध्वनि) — Voice-First Civic & Community AI Assistant

> **Track:** Civic and Community Tools  
> **Event:** Build with Gemini: Pune Metro Edition (5 December 2026)  
> **Built With:** Google AI Studio (Gemini API), Antigravity, FastAPI, React, Google Cloud Run

---

## Overview

**JanDhwani** (*Voice of the People*) is a multilingual, voice-first civic grievance and community assistance platform designed for citizens who face language or literacy barriers when reporting everyday local civic issues (broken roads, waterlogging, street lights, sanitation, and metro last-mile accessibility).

Citizens simply speak in their native language (**Marathi, Hindi, English**, and regional Indian languages) and optionally attach a photo. **Google Gemini** converts the unstructured voice + image input into a structured, geo-tagged civic ticket, verifies severity via Gemini Vision, and routes it to the right local ward/department on an interactive map.

---

## Planned Architecture (To Be Built On-Site — 5 Dec 2026)

```text
Citizen (Voice in Marathi/Hindi/English + Photo + GPS)
        │
        ▼
  React Web App (Voice Recorder + Camera + Ward Map)
        │
        ▼
  FastAPI Backend (Deployed on Google Cloud Run)
        ├──► Gemini API (Multilingual Speech/Intent -> Structured JSON Ticket)
        └──► Gemini Vision (Photo Defect Verification & Severity Scoring)
        │
        ▼
  Live Civic Dashboard & Ward Routing
```

---

## Core Features

1. **Multilingual Voice-First Reporting:** Speak naturally in Marathi, Hindi, or English without filling complex forms.
2. **Gemini Vision Verification:** Automatic photo defect classification, confidence check, and urgency scoring.
3. **Hyper-Local Ward & Metro-Corridor Mapping:** Geo-tagged civic beacons with status tracking (Reported → Assigned → Resolved).
4. **Accessible & Lightweight UI:** Mobile-friendly interface built for everyday citizens, commuters, and senior citizens.

---

## Tech Stack

- **AI:** Google AI Studio / Gemini API (real-time multimodal & structured JSON generation)
- **Development:** Antigravity
- **Backend:** Python, FastAPI
- **Frontend:** React, Vite, Tailwind CSS
- **Deployment:** Google Cloud Run

---

## Hackathon Build Plan (5 December 2026)

- [ ] Set up FastAPI + Gemini API integration in Antigravity
- [ ] Build voice-first & photo-upload React frontend with live map view
- [ ] Test Marathi & Hindi civic reporting scenarios
- [ ] Deploy live service to Google Cloud Run
- [ ] Record 2-minute demo video & submit Kaggle Writeup
