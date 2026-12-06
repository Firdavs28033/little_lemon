# Little Lemon API

A Django REST Framework project for a restaurant menu, shopping cart, and orders. The project uses Djoser for authentication.

## Run locally

Use Python 3.11 and install Pipenv before running these commands. The app imports Djoser, which is missing from the committed Pipfile, so install it in the local environment after syncing the lockfile.

```bash
pipenv sync
pipenv run python -m pip install djoser
pipenv run python manage.py migrate
pipenv run python manage.py runserver
```

| Route | Resource |
| --- | --- |
| `/api/categories` | Categories |
| `/api/menu-items` | Menu items |
| `/api/cart/menu-items` | Cart items |
| `/api/orders` | Orders |
| `/auth/token/login/` | Authentication token |

For routes that require authentication, include the header `Authorization: Token <token>`.
