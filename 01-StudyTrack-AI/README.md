
# StudyTrack AI

### Agentic AI-Based Personalized Exam Preparation Assistant

## Overview

StudyTrack AI is an intelligent examination preparation
assistant built using n8n and Google Gemini AI.

It generates personalized study schedules based on the
student's syllabus, exam date and available study hours.

The system sends daily email reminders, collects student
feedback using dynamic checkboxes and adapts the remaining
study schedule according to the student's progress.

## Features

- Personalized AI-generated study schedules
- Automatic daily email reminders
- Dynamic checkbox-based progress tracking
- Adaptive AI rescheduling
- Google Sheets persistent memory
- Study deadline management
- Duplicate email prevention
- Daily and overall progress calculation

## System Architecture

```mermaid
flowchart TD
    A[Student Registration] --> B[AI Planning Agent]
    B --> C[Google Sheets]
    C --> D[Scheduled Daily Workflow]
    D --> E[Adaptive AI Agent]
    E --> F[Gmail Daily Reminder]
    F --> G[Student Progress Form]
    G --> H[Update Progress]
    H --> C
```

## Workflows

### 1. Study Plan Generator

Collects student details, generates a personalized study
schedule, stores it in Google Sheets and sends a
confirmation email.

### 2. Daily Study Reminder

Retrieves student progress, analyzes pending topics,
reschedules tasks and sends daily study targets.

### 3. Progress Tracker

Generates dynamic checkboxes, records completed topics
and updates student progress in Google Sheets.

## Agentic AI Behavior

| Behavior | Implementation |
|----------|----------------|
| Goal Understanding | Understands exam preparation requirements |
| Planning | Generates personalized study schedules |
| Reasoning | Prioritizes remaining topics |
| Tool Calling | Uses calculator and connected services |
| Memory | Stores progress in Google Sheets |
| Observation | Analyzes completed and pending tasks |
| Adaptability | Modifies future schedules |
| Autonomy | Sends scheduled reminders |

## Technology Stack

- n8n
- Google Gemini
- Google Sheets
- Gmail
- JavaScript
- HTML and CSS
- JSON

## Setup Instructions

1. Import the three workflow JSON files into n8n.
2. Configure Google Gemini credentials.
3. Configure Google Sheets credentials.
4. Configure Gmail credentials.
5. Create the required Google spreadsheet.
6. Update the Progress Tracker production URL.
7. Set the timezone to Asia/Kolkata.
8. Test and publish all three workflows.

## Future Enhancements

- Daily AI-generated study material
- Automated MCQ assessments
- Multiple examination management
- Personalized learning resources
- Student analytics dashboard

## Author

Gaddala Shanmukh Sai

## Project Status

Core workflows implemented and individually tested.
Final end-to-end integration and deployment testing
are in progress.
