# Django Blog API

A simple Django REST API for blog posts. It also uses OpenAI to generate blog content and summarize existing posts.

## Features

- Create, read, update, and delete posts
- Paginated post listing
- Generate a post from a title and tone
- Summarize a post by ID
- Django admin support

## Requirements

- Python 3.12 or later
- PostgreSQL
- OpenAI API key

## Setup

1. Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Copy `.env.example` to `.env`, then add your PostgreSQL and OpenAI values.

4. Run migrations:

```bash
python manage.py migrate
```

5. Start the server:

```bash
python manage.py runserver
```

## Main URLs

- Admin: `http://127.0.0.1:8000/admin/`
- Blog API: `http://127.0.0.1:8000/blog/posts/`
- Get posts by page: `http://127.0.0.1:8000/blog/posts/get_post/?page=1&limit=10`
- Generate a post: `POST http://127.0.0.1:8000/blog/posts/generate/`
- Summarize a post: `POST http://127.0.0.1:8000/blog/posts/<post_id>/summarize/`

Generate-post example:

```json
{
  "title": "Benefits of Django",
  "tone": "friendly"
}
```