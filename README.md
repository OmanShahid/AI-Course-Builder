# AI Course Builder (Full Stack)

This repository contains a full-stack Course Builder project:

- `fyp/`: Django backend (courses, quizzes, assignments, progress tracking)
- `fyp/templates/`: Built-in Django template frontend UI

## What This Project Does

Course Builder is an academic course delivery platform where users can organize learning content and users can complete it in a guided way.

It helps you:

- Build structured courses with weekly and daily outlines
- Generate and manage course content with AI-assisted workflows
- Deliver quizzes and assignments for each course module
- Track learner progress and course completion
- Manage submissions and review outcomes from a central dashboard

Typical flow:

1. User creates a course and outline.
2. Course content is prepared and published by week/day.
3. Users enroll, study content, and submit quizzes/assignments.
4. Progress and results are tracked over time.

## Why We Built This

Many academic teams and users face the same issues:

- Course material is scattered across documents, slides, and chat groups
- There is no single place to track learning progress week by week
- Quiz and assignment handling is often manual and time-consuming
- Users do not always get a clear learning path from start to finish

Course Builder was created to solve these problems by combining course planning, content delivery, and assessment tracking in one platform. The goal is to save user time, improve consistency in course structure, and give users a clearer and more measurable learning journey.

## Detailed Project Scope

### 1) Course Design and Organization

- Create complete course structures using weekly and daily breakdowns
- Keep course content organized so learners always know what to study next
- Maintain a reusable structure for future course batches

### 2) Learning Experience for Users

- Access course content in a guided sequence
- Complete assessments linked to specific modules
- View progress and completion status over time

### 3) Assessment Workflow

- Attach quizzes and assignments to relevant weeks or topics
- Collect assignment submissions in a centralized way
- Support evaluation and performance tracking

### 4) User and Admin Productivity

- Reduce repetitive setup work for course delivery
- Manage content and assessments from one dashboard
- Improve visibility into learner engagement and outcomes

### 5) AI-Assisted Content Support

- Support AI-based workflows for generating or refining course-related content
- Speed up outline and material preparation for users
- Help maintain consistency across modules

### 6) Full-Stack Architecture

- Django backend handles business logic, data models, and core workflows
- Built-in Django templates provide the user interface layer
- Database-backed structure supports persistent course, quiz, and assignment data

## YouTube Lecture Integration

The platform also supports recommended YouTube lectures for course topics.

How it works:

1. For a lesson topic, the backend builds an educational search query.
2. It calls the YouTube Data API to fetch relevant embeddable videos.
3. It extracts a valid video URL and thumbnail.
4. The selected lecture link is attached to lesson content for learners.

Key behavior:

- Prioritizes educational/tutorial-style results
- Filters for embeddable and syndicated videos
- Avoids duplicates when multiple topics are processed
- Includes YouTube thumbnail extraction for better UI display

Required environment variable:

- `YOUTUBE_API_KEY` in `fyp/.env`

Related backend implementation is in `fyp/coursebuilder/views.py` (YouTube search, ID parsing, and thumbnail helpers).

## Example Use Cases

- A course creator creates a 12-week course with weekly objectives and assessments.
- Users follow day-by-day material, submit assignments, and complete quizzes.
- The course creator reviews submissions and monitors completion trends.
- Program coordinators use outcome data to improve future course iterations.

## Repository Structure

- `requirements.txt`: Python dependencies for backend
- `fyp/`: Django project and app code
- `fyp/templates/`: Server-rendered frontend templates
- `frontend/`: Optional/legacy UI prototype files

## Prerequisites

- Python 3.8+

## Backend Setup (Django)

1. Move into the backend directory:
```bash
cd fyp
```

2. Create and activate a virtual environment:
```bash
python -m venv venv
# Windows PowerShell
venv\Scripts\Activate.ps1
```

3. Install dependencies:
```bash
pip install -r ../requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. (Optional) Create an admin user:
```bash
python manage.py createsuperuser
```

6. Start backend server:
```bash
python manage.py runserver
```

Backend runs at: http://127.0.0.1:8000/

## Frontend Setup (Django Templates)

No separate frontend server is required.

After running:

```bash
python manage.py runserver
```

the frontend pages are rendered directly through Django templates from `fyp/templates/`.

## Notes

- Backend and frontend run together in the same Django application.
- No React/Vite runtime is required for the main app UI.
- Existing module-specific docs are available in:
  - `fyp/README.md`
  - `frontend/README.md` (prototype/legacy UI reference)
