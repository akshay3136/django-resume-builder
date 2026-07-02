

A Django web application for managing job applications and generating tailored resumes and cover letters. Built with Python and Django, using SQLite for local development and the Django admin interface for content management.


About the Project

This app lets you create a separate, tailored resume for each job application — keeping your work history, education, skills, and cover letter specific to each role rather than maintaining one generic resume. All content is managed through Django's built-in admin panel, and resumes can be viewed and printed directly from the browser.

Originally authored by Eoghan Hulbert. This fork fixes several issues found in the original repo: missing dependencies, a variable-shadowing bug in the university view, and three missing templates (employer.html, university.html, skill.html) that were referenced in views but never committed to the codebase.


Features


Create multiple resumes, each tailored to a specific job application
Manage all resume content via Django's admin panel — no manual coding required
Three resume layout options: full resume, alternative layout, and plain/stripped version
Cover letter builder with structured paragraph prompts (intro, body paragraphs, closing)
Track application status (open/rejected) per resume
Sections supported: profile header, contact details, objective/summary, core skills, categorised skills, work history, education, certifications/courses, awards, and portfolio links
Employer logo upload support via Django's media file handling
Dynamic templates — sections only appear if content has been added



Tech Stack


Python 3.12
Django 6.x
SQLite (default local database — no setup required)
Bootstrap (frontend styling via CDN)
Pillow (image handling for employer logos)
django-admin-interface + django-colorfield (enhanced admin UI)
django-ckeditor (rich text editing in admin)



project structure 

Django-Resume-Builder/
├── Portal/                  # Project-level config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── Resume/                  # Main app
│   ├── models.py            # All data models
│   ├── views.py             # View functions
│   ├── urls.py              # URL routing
│   ├── admin.py             # Admin panel config
│   ├── templates/
│   │   ├── global/
│   │   │   └── navigation.html   # Base layout
│   │   ├── resume/
│   │   │   ├── resume.html       # Full resume layout
│   │   │   ├── plain.html        # Stripped layout
│   │   │   └── cover.html        # Cover letter layout
│   │   ├── employer/
│   │   │   └── employer.html     # Work history list (added in this fork)
│   │   ├── university/
│   │   │   └── university.html   # Education list (added in this fork)
│   │   └── skills/
│   │       └── skill.html        # Skill detail view (added in this fork)
│   └── static/
└── manage.py