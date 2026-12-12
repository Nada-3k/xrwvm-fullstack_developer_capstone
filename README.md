# xrwvm-fullstack_developer_capstone

## Project name: Best Cars Dealership - Full-Stack Developer Capstone

**Repository name:** xrwvm-fullstack_developer_capstone

A responsive web application for **Best Cars**, a national car retailer in the U.S.
Visitors can browse the dealership branches across the country, filter them by state,
and read the reviews customers have left for each dealer. Registered users can log in
and post their own review, and every review is run through a sentiment analyzer.

## Tech stack

- **Django** (Python) - main web app, user authentication, car makes/models (SQLite)
- **React** - Login, Register, Dealers, Dealer details and Post Review pages
- **Node.js + Express + MongoDB** - dealers and reviews API (Dockerized)
- **Flask + NLTK** - sentiment analyzer microservice deployed on IBM Cloud Code Engine
- **Docker, Kubernetes, IBM Cloud Code Engine** - deployment
- **GitHub Actions** - CI linting for Python and JavaScript

## Project structure

```
server/
  djangoapp/              Django app (views, models, REST calls)
  djangoapp/microservices Flask sentiment analyzer
  djangoproj/             Django project settings and URLs
  database/               Node/Express + MongoDB API
  frontend/               React app and static pages (About, Contact, Home)
```
