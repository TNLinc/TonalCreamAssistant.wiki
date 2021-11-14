# CV service
We decided to use Flask for a CV service because it is lightweight and synchronous (CV is a cpu-bound task).

Service logic now use [Fabric](https://refactoring.guru/ru/design-patterns/factory-method) pattern and [Cain of responsibility](https://refactoring.guru/ru/design-patterns/chain-of-responsibility) pattern.

We add swagger to have easy access to the routes. Now this service only has one route, which takes an image and return color of face skin (using OpenCV [see](https://github.com/KochankovID/TonalCreamAssistant/wiki/Face-recognition)).

We are going to add more routes to this service and tests.

# Admin panel
We decided to use Django as a service for the admin panel because it has the most customizable and useful admin panel. ~~We will add mock-data generation in this service in the future.~~

To generate mock data run `python manage.py gen_data`
***

# Vendor service
We decided to use FastApi as one of the fastest and useful framework. As ORM we used a new library called SQL models. It contains sqlalchemy and pydantic model in one model.

With this service you can:
* get vendor info by id
* get all vendors
* get product info by id
* get all products
* get products by color

This server has API specification (check another Wiki page called [Vendor API](https://github.com/KochankovID/TonalCreamAssistant/wiki/Vendor-API))

***

# Nginx
In the current configuration, Nginx serves static files from Django admin and acts like a proxy server for it. But it'll change in the future (for security reasons).

***

# PostgreSQL
We created a separate Dockerfile for the DB and SQL scheme files. The reason for that is that we want to create or DB as the container starts. And we want to upload this configuration to the docker hub.

You can check [ER diagram](https://github.com/KochankovID/TonalCreamAssistant/wiki/ER-diagram)