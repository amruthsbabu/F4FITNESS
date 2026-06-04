# F4FITNESS

A Django-based fitness management project for user profiles, trainer plans, workouts, diet plans, supplements, attendance, and session management.

## Features
- User and trainer profile management
- Workout and diet plan management
- Supplement/product browsing and orders
- Attendance and session tracking
- Admin dashboard
- Chatbot / AI answer support via Gemini API

## Tech Stack
- Python 3.13
- Django 5.1
- SQLite
- HTML / CSS / JavaScript
- OpenCV, NumPy, Pillow
- Google Generative AI SDK

## Prerequisites
- Python 3.11 or 3.12 recommended for optional face-recognition extras
- Windows PowerShell

## Setup
1. Create a virtual environment
   ```powershell
   python -m venv venv
   ```
2. Activate it
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
3. Install dependencies
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Apply database migrations
   ```powershell
   python manage.py migrate
   ```
5. Start the development server
   ```powershell
   python manage.py runserver
   ```

## Project Structure
- `f4fitness/` — Django project settings and URL routing
- `fitapp/` — models, views, forms, and app logic
- `templates/` — HTML templates for the frontend UI
- `static/` — CSS, JS, and image assets
- `media/` — uploaded images and files

## Verification
The project has been verified with:
```powershell
python manage.py check
```
This returns `System check identified no issues (0 silenced).`

## Notes
- The project uses SQLite by default.
- Optional face-recognition packages are not included in the main install list because they may require a compatible build environment.
- The chatbot feature depends on the `google-generativeai` package in `requirements.txt`.
