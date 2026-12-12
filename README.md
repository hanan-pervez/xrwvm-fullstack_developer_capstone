# Best Cars Dealership Review Portal

A full-stack web application built with Django, React, Node.js/Express, MongoDB, and IBM Cloud Code Engine that allows customers to browse dealership branches across the United States, filter locations by state, read sentiment-analyzed reviews, and submit new reviews.

## Tech Stack & Architecture
- **Django Web App & Proxy (`server/djangoapp`, `server/djangoproj`):** User authentication, SQLite car makes/models, static/dynamic pages, and proxy endpoints (`get_cars/`, `get_dealers/`, `get_dealers/:state`, `dealer/:id`, `review/dealer/:id`, `add_review/`).
- **React Frontend (`server/frontend`):** Interactive UI for login, registration (`Register.jsx`), state-filtered dealership listings, dealer details, and review submission.
- **Dealerships & Reviews Service (`server/database`):** Dockerized Express + MongoDB microservice exposing `/fetchDealers`, `/fetchDealer/:id`, `/fetchReviews`, `/fetchReview/dealer/:id`, and `/insertReview`.
- **Sentiment Analyzer (`server/djangoapp/microservices`):** Deployed on IBM Cloud Code Engine exposing `/analyze/:text` (`positive`, `negative`, `neutral`).

## Running Locally
1. Install Python requirements in `server/` and run `python3 manage.py migrate` followed by `python3 manage.py runserver`.
2. Open `/`, `/about/`, and `/contact/` in the browser.
