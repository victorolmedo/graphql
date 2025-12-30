HackerNews GraphQL API
A Django-based GraphQL API clone of HackerNews, built using Graphene-Django and JSON Web Tokens (JWT) for authentication.

Getting Started
Prerequisites
Python 3.10+

Django 6.0

Graphene-Django

Installation
Clone the repository: git clone https://github.com/victorolmedo/graphql.git  cd graphql_lab1

Set up a virtual environment: python -m venv venv source venv/bin/activate # On Windows: venv\Scripts\activate

Install dependencies: pip install django graphene-django django-graphql-jwt

Configuration Fixes (Django 6.0+ Compatibility)
Because Django 6.0 has removed deprecated translation functions, a "Monkey Patch" is required in settings.py to ensure compatibility with django-graphql-jwt. Add this to the top of your settings.py:

import django from django.utils import translation

Compatibility fix for ugettext_lazy removal in Django 4.0+
if not hasattr(translation, 'ugettext_lazy'): translation.ugettext_lazy = translation.gettext_lazy

Required Apps
Ensure your INSTALLED_APPS in settings.py includes the following:

graphene_django

links

users

Authentication
This project uses JWT. To perform mutations that require a user (like createLink), you must pass a valid token in the HTTP headers.

1. Obtain a Token
Run the following mutation in GraphiQL: mutation { tokenAuth(username: "your_username", password: "your_password") { token } }

2. Authorize Requests
In the HTTP Headers section of your GraphQL client, add: { "Authorization": "JWT <your_token_here>" }

API Examples
Create a Link (Requires Authentication)
If you attempt this without a token, you will receive a "Cannot assign AnonymousUser" error because the posted_by field requires a User instance.

mutation { createLink( url: "https://github.com/yourprofile", description: "My Profile" ) { id url postedBy { username } } }

Query All Links
query { links { id url description postedBy { username } } }

Project Structure Note: Your main schema is located at hackernews/schema.py and is registered in settings.py under the GRAPHENE dictionary.

GRAPHENE = { 'SCHEMA': 'hackernews.schema.schema', 'MIDDLEWARE': [ 'graphql_jwt.middleware.JSONWebTokenMiddleware', ], }