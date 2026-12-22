# Reviewly API

A FastAPI backend for reviewing music albums. Users can sign up, post reviews with a rating and optional image or video, and mark other reviews as helpful.

## Tech stack

- Python, FastAPI, Uvicorn
- SQLAlchemy 1.4 with SQLite (default; a PostgreSQL URL is left commented in `database.py`)
- JWT auth (`fastapi-jwt-auth`), `passlib`/`bcrypt` for password hashing
- Pillow for image handling

## Project structure

```
reviewly_app/
├── main.py          # FastAPI app and router registration
├── database.py      # SQLAlchemy engine and session
├── models.py        # User, Review, UserHelpful
├── schemas.py       # Pydantic schemas
├── crud.py          # Database operations
├── utils.py
└── routers/         # authentication, review, user
static/              # Uploaded review images and videos
requirements.txt
```

## Getting started

### Environment variables

Create a `.env` file in this folder:

```
SECRET_KEY=change-me
authjwt_secret_key=change-me-too
```

### Install and run

```bash
python -m venv myvenv
source myvenv/bin/activate      # Windows: myvenv\Scripts\activate
pip install -r requirements.txt
uvicorn reviewly_app.main:app --reload
```

Tables are created automatically on startup in a local `reviewly.db` SQLite file. Interactive docs are at <http://127.0.0.1:8000/docs>.

## API

| Method | Path | Description |
| --- | --- | --- |
| POST | `/auth/signup` | Create an account |
| POST | `/auth/login` | Log in and receive tokens |
| POST | `/auth/logout` | Log out |
| GET | `/user/profile` | Get the current user's profile |
| POST | `/review/post_review` | Post a review |
| POST | `/review/review_image` | Upload an image for a review |
| POST | `/review/review_video` | Upload a video for a review |
| POST | `/review/helpful` | Mark a review as helpful |
| GET | `/review/all_reviews` | List all reviews |
| GET | `/review/most_helpful_reviews` | List the most helpful reviews |

## Data model

- **User**: first_name, last_name, email (unique), password, image
- **Review**: review text, rating, image, video, helpful count, date_created
- **UserHelpful**: links a user to a review they marked helpful

## Notes

- `.env`, `reviewly.db` and the virtualenv are git-ignored.
