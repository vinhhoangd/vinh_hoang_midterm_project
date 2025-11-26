# Vinh Hoang Midterm Project - Docker Compose


## Prerequisites
* Docker and Docker Compose installed.

## Setup Instructions

1.  Clone this repository:
    ```bash
    git clone [YOUR_GITHUB_REPO_URL_HERE]
    cd vinh_hoang_midterm_project
    ```

2.  Build and run the containers (using port 8086):
    ```bash
    docker compose up -d --build
    ```

3.  Verify the Frontend is running:
    ```bash
    # Use your server's IP address if running on a remote machine
    curl "http://localhost:8086/"
    ```

4.  Test the Backend and Log functionality:
    ```bash
    curl "http://localhost:8086/api/log"
    ```

## Cleanup

To stop and remove all resources (containers, volumes, and images):
```bash
docker compose down --rmi all --volumes

## 2. Commit and Push to GitHub

1.  **Stage All Files:** This adds your `docker-compose.yml`, `backend/`, `frontend/`, `.gitignore`, and `README.md` files to be committed.
    ```bash
    git add .
    ```

2.  **Commit Changes:**
    ```bash
    git commit -m "Final submission: Complete working Docker Compose project"
    ```

3.  **Create Repository on GitHub:** Go to GitHub and create a new empty repository (do not check the boxes for README, license, or gitignore).

4.  **Link and Push:** Follow the instructions GitHub gives you to push your local changes. It will look something like this (you'll need to replace the URL):

    ```bash
    # Link your local repo to the remote GitHub repo
    git remote add origin https://github.com/YourUsername/vinh_hoang_midterm_project.git

    # Push your code
    git push -u origin master 
    ```
