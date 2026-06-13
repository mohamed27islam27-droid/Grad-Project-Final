# Academic Advisor - Graduation Project

This is an AI-powered consultation agent designed to provide personalized academic advising and term plans for students. The system is built using a modern microservices architecture and is fully containerized using Docker.

## System Architecture & Docker Networking

The project is split into three main microservices, all orchestrated via `docker-compose.yml`. They communicate securely within an isolated internal Docker network:

1. **Frontend (`GP_Front-main`)**
   - Built with Next.js (React).
   - Maps to your computer's port `3000`.
   - Communicates with the Backend API securely over HTTP.

2. **Backend API Gateway (`GP_BackEnd-main`)**
   - Built with Node.js and Express.
   - Maps to port `5000`.
   - Handles authentication, business logic, and database connections (MongoDB & Neo4j in the cloud).
   - Internally forwards AI-related requests to the AI Microservice using the internal Docker URL `http://ai:9100`.

3. **AI Microservice (`GP_AI-main`)**
   - Built with Python (FastAPI).
   - Connects to an internally hosted **Ollama** container (at `http://ollama:11434`) to run the `phi` LLM locally.
   - Computes study plans and returns them to the Backend.

---

## How to Run the Project (Docker)

### 1. Prerequisites
You must have **Docker** and **Docker Compose** installed on your machine.
- [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 2. Set Up Environment Variables (CRITICAL)
For security reasons, `.env` files are ignored by Git. Before running the project, you **must** create two `.env` files.

**File 1: Create `GP_BackEnd-main/.env`**
```env
MONGO_URI=mongodb+srv://<db_user>:<db_password>@<cluster>.mongodb.net/gp-project?appName=Cluster0
JWT_SECRET=supersecretkey
NEO4J_URI=neo4j+s://<db_id>.databases.neo4j.io
NEO4J_USERNAME=<neo4j_user>
NEO4J_PASSWORD=<neo4j_password>
NEO4J_DATABASE=<neo4j_database>
AURA_INSTANCEID=<instance_id>
AURA_INSTANCENAME=Instance01
PORT=5000
CLIENT_SITE=http://localhost:3000
AI_SERVICE_URL=http://ai:9100
AI_INTERNAL_KEY=local-dev-key-change-before-deploy
AI_SERVICE_TIMEOUT_MS=60000
EMAIL_USER=<your_brevo_email>
EMAIL_PASS=<your_brevo_pass>
BREVO_USER=<your_brevo_smtp_user>
BREVO_API_KEY=<your_brevo_api_key>
BREVO_PASS=<your_brevo_smtp_pass>
```

**File 2: Create `GP_AI-main/.env`**
```env
PORT=9100
INTERNAL_KEY=local-dev-key-change-before-deploy

MONGO_URI=mongodb+srv://<db_user>:<db_password>@<cluster>.mongodb.net/gp-project?appName=Cluster0
NEO4J_URI=neo4j+s://<db_id>.databases.neo4j.io
NEO4J_USERNAME=<neo4j_user>
NEO4J_PASSWORD=<neo4j_password>
NEO4J_DATABASE=<neo4j_database>

OLLAMA_URL=http://ollama:11434
OLLAMA_MODEL=phi
OLLAMA_NUM_PREDICT=200
OLLAMA_TIMEOUT=180

POLICY_FILE=data/policy.yaml
```

*(Note: Ask the project lead for the actual database passwords and API keys).*

### 3. Build and Start the Containers

Open a terminal in the root directory (where this README is located) and run:

```bash
docker-compose up --build
```

**What happens next?**
1. Docker will build the Frontend, Backend, and AI containers.
2. It will download Ollama and start it up.
3. The Ollama container will automatically pull the `phi` AI model internally as it boots up!

### 4. Access the Application
Once the terminal logs calm down and all servers are running, open your web browser and go to:
**[http://localhost:3000](http://localhost:3000)**

To stop the servers, press `CTRL + C` in the terminal, or run:
```bash
docker-compose down
```
