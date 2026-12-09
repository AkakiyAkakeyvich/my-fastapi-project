\# My FastAPI Project



Два микросервиса на FastAPI: ToDo-сервис и сервис сокращения URL.



\## Запуск через Docker



Создание томов для сохранения данных:

docker volume create todo\_data

docker volume create shorturl\_data



Запуск контейнеров:

docker run -d -p 8000:80 -v todo\_data:/app/data akakiy1337/todo-service:latest

docker run -d -p 8001:80 -v shorturl\_data:/app/data akakiy1337/shorturl-service:latest



\## Ссылки на Docker Hub

\- ToDo Service: https://hub.docker.com/r/akakiy1337/todo-service

\- Short URL Service: https://hub.docker.com/r/akakiy1337/shorturl-service

