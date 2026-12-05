# BrightPath Student Portal (Week 14: Django Templates)

## Run it
1. `python -m venv venv`
2. Windows: `venv\Scripts\activate` / macOS or Linux: `source venv/bin/activate`
3. `pip install -r requirements.txt`
4. `python manage.py migrate`
5. `python manage.py runserver`
6. Open http://127.0.0.1:8000/ (also /about/ and /contact/)

## Build it from scratch, step by step
1. Create the project and app: `django-admin startproject config .` then `python manage.py startapp portal`
2. In `config/settings.py`, add `"portal"` to `INSTALLED_APPS` and set `"DIRS": [BASE_DIR / "templates"]`
3. In the same file set `STATIC_URL = "static/"` and `STATICFILES_DIRS = [BASE_DIR / "static"]`
4. Create `templates/base.html` with the header, navigation, footer and an empty content block
5. Create `static/css/style.css`
6. Put `{% load static %}` first in `base.html` and link the CSS with `{% static 'css/style.css' %}`
7. Create `home.html`, `about.html`, `contact.html`; each starts with `{% extends 'base.html' %}`
8. Add the views in `portal/views.py`, the routes in `portal/urls.py`, and include them in `config/urls.py`
9. Run the server and open all three pages
10. Test: change the header text in `base.html`, save, refresh all three pages, then change it back

## If something goes wrong
- No styling: check `STATICFILES_DIRS`, the folder `static/css/`, and `{% load static %}`; then hard refresh (Ctrl+F5)
- TemplateDoesNotExist: check `DIRS` and the file names
- Header change not showing: save the file, wait a few seconds, refresh
