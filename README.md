# Back-end-Development-Capstone

The main Django web application for the Back-End Development Capstone project. It ties together the band's web experience—home, navigation, songs, pictures, and concerts—and connects with backend microservices and cloud deployments across IBM Code Engine, OpenShift, Docker, and Kubernetes.

## Features

* **Band Web Application:** Home page, navigation bar, and band content served by Django.
* **Songs & Lyrics Experience:** `/songs` view with song listings and an interactive modal dialog (such as the lyrics modal).
* **Photos & Concerts Views:** Dedicated pages displaying picture entries and upcoming or past concert information.
* **Microservice & Cloud Integration:** Designed to work alongside the Flask Pictures and Songs services and deploy via Docker and Kubernetes.

## Project Structure

```text
Back-end-Development-Capstone/
├── manage.py              # Django management script
├── requirements.txt       # Python and Django dependencies
├── Dockerfile             # Container image definition for deployment
├── deployment.yaml        # Kubernetes deployment/service manifest(s)
├── capstone/              # Django project settings and root URLs
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── app/                   # Main Django application (views, templates, models)
    ├── __init__.py
    ├── models.py
    ├── views.py
    ├── urls.py
    └── templates/
