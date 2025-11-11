
# Django Docker Deployment Workflow

Step-by-step guide to setup and run this Django app with Docker either as a **Developer** or a **Client**.

## Prerequisites

-   Docker Desktop installed
    
-   Docker Hub account (for development machine only)
    

## 👨‍💻 For Development Machine (Building & Pushing Image)

### Step 1: Install Docker

1.  Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop "null")
    
2.  Verify installation:
    
    ```
    docker --version
    
    ```
    

### Step 2: Login to Docker Hub

```
docker login

```

Enter your Docker Hub username (`lawrens16`) and password.

### Step 3: Build the Docker Image

This uses your local `docker-compose.yml` (with the `build: .` line) to create the image.

```
docker-compose build

```

### Step 4: Tag the Image

Tag your new local image (`my-django-app:latest`) for Docker Hub.

```
docker tag my-django-app:latest lawrens16/django-app:latest

```

### Step 5: Push to Docker Hub

```
docker push lawrens16/django-app:latest

```

### Step 6: Run Locally (Optional)

This is for testing your _development_ setup.

```
docker-compose up -d

```

Access the app at: https://www.google.com/search?q=http://localhost:8000

### Step 7: Stop the Application

```
docker-compose down

```

## 🖥️ For Client Machine (Pulling & Running Image)

### Step 1: Install Docker

1.  Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop "null")
    
2.  Verify installation:
    
    ```
    docker --version
    
    ```
    

### Step 2: Create Project Folder

Create a new, empty folder and navigate into it:

```
mkdir psusphere_docker
cd psusphere_docker

```

### Step 3: Create `docker-compose.yml`

In your `psusphere_docker` folder, create a new file named `docker-compose.yml` and paste the following content.

**`docker-compose.yml`**

```
# This is the "Client" compose file
# It pulls the pre-built image from Docker Hub.

services:
  web:
    # Pulls your image from Docker Hub
    image: lawrens16/django-app:latest
    
    command: sh -c "python manage.py migrate && python manage.py runserver 0.0.0.0:8000"
    ports:
      - "8000:8000"
    volumes:
      # Creates a persistent named volume for the database
      - django_data:/app
    environment:
      - DEBUG=1
      - USE_SQLITE=true
      - DJANGO_ALLOWED_HOSTS=localhost 127.0.0.1 [::1]

volumes:
  django_data:

```

### Step 4: Pull and Run the Application

This command downloads the image and starts the container.

```
docker-compose up -d

```

### Step 5: Access the Application

Open your browser and go to: [**http://localhost:8000**](https://www.google.com/search?q=http://localhost:8000 "null")

### Step 6: Create Admin User (First Time Only)

```
docker-compose exec web python manage.py createsuperuser

```

Follow the prompts to create your admin account.

### Step 7: View Logs (Optional)

```
docker-compose logs -f web

```

Press `Ctrl + C` to exit logs.

### Step 8: Stop the Application

```
docker-compose down

```

## 🔄 Updating the Application

### On Development Machine:

1.  Make your code changes.
    
2.  Rebuild the image:
    
    ```
    docker-compose build
    
    ```
    
3.  Re-tag the image for Docker Hub:
    
    ```
    docker tag my-django-app:latest lawrens16/django-app:latest
    
    ```
    
4.  Push the new version:
    
    ```
    docker push lawrens16/django-app:latest
    
    ```
    

### On Client Machine:

1.  Pull the latest version:
    
    ```
    docker-compose pull
    
    ```
    
2.  Restart the application (this applies the new image):
    
    ```
    docker-compose down
    docker-compose up -d
    
    ```
    
3.  Run migrations (if you changed your database models):
    
    ```
    docker-compose exec web python manage.py migrate
    
    ```
    

## 🧰 Useful Commands

Command

Description

`docker-compose up -d`

Start the application in background

`docker-compose down`

Stop the application

`docker-compose logs -f web`

View application logs

`docker-compose ps`

Check running containers

`docker-compose exec web python manage.py migrate`

Run database migrations

`docker images`

List all Docker images

`docker ps`

List running containers

`docker system prune`

Clean up unused images, containers, etc.