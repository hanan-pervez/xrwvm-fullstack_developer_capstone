# National Car Dealership Review Portal

A full-stack web application built with Django, React, Node.js/Express, and MongoDB that lets users browse dealership branches by state, read sentiment-analyzed reviews, and submit new reviews.

## Architecture Overview
- **Django Web & Proxy (`server/djangoapp`):** Handles authentication, SQLite car makes/models, dynamic pages, and proxy endpoints (`get_cars/`, `get_dealers/`, `get_dealers/:state`, `dealer/:id`, `review/dealer/:id`, `add_review/`).
- **Dealerships & Reviews Service (Express + MongoDB):** Dockerized service exposing `/fetchDealers`, `/fetchDealer/:id`, `/fetchReviews`, `/fetchReview/dealer/:id`, and `/insertReview`.
- **Sentiment Analyzer (Code Engine):** Exposes `/analyze/:text` returning `positive`, `negative`, or `neutral`.

## Local Setup
1. Create and activate a virtual environment, then install dependencies from `requirements.txt`.
2. Run migrations: `python manage.py makemigrations` and `python manage.py migrate`.
3. Start the server: `python manage.py runserver`.
