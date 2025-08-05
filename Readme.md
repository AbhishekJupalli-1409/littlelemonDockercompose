# Project Setup: React Vite Frontend & Django Backend

This project uses Docker Compose to orchestrate a React (Vite) frontend and a Django backend. Both services are containerized for easy deployment and development.

## Services

### Backend
- **Framework:** Django
- **Image:** `abhishek610/littlelemonproject:backend`
- **Port:** 8000 (exposed as 8000)

### Frontend
- **Framework:** React (Vite)
- **Image:** `abhishek610/littlelemonproject:frontend`
- **Port:** 80 (exposed as 5173)
- **Depends on:** Backend

## Getting Started

1. **Install Docker & Docker Compose**
   - [Docker Installation Guide](https://docs.docker.com/get-docker/)

2. **Clone the repository**
   ```sh
   git clone https://github.com/AbhishekJupalli-1409/littlelemonDockercompose.git
   cd projcomposetest
   ```

3. **Start the services**
   ```sh
   docker-compose up
   ```
   - This will start both the backend and frontend containers.

4. **Access the applications**
   - **Frontend:** [http://localhost:5173](http://localhost:5173)
   - **Backend:** [http://localhost:8000](http://localhost:8000)

## Stopping the Services
```sh
docker-compose down
```

## Notes
- Make sure ports 5173 and 8000 are free on your machine.
- The frontend will not work until the backend is running.

## Customization
- To update code, rebuild the images or update the Docker Compose file as needed.

---
For more details, see the `docker-compose.yml` file.
