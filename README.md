A modern real-time, event-driven sports streaming simulation platform inspired by Cricbuzz — built for scalability, modularity, and hands-on learning in backend architecture and real-time systems.

🚀 Features
Live Score Streaming: Real-time updates for different sports, pushing simulated scores to the frontend.

Kafka-Driven Event Simulation: Use of Kafka producers/consumers for efficient live data flow.

Redis-Backed Caching: Lightning-fast read performance for scores and stats.

Dynamic Web Frontend: Real-time browser updates via WebSockets.

Containerized Solution: Seamless local development with Docker & docker-compose.

Kubernetes Ready: YAMLs for scalable, cloud-native deployment.

## 🖼️ Project Architecture
```
flowchart TD
    A[⚡ Score Producer (Kafka)] -->|Publishes Events| B[(Kafka Broker)]
    B -->|Consumes Events| C[⚙️ Backend Consumer]
    C -->|Updates| D[🗃️ Redis Cache]
    C -->|Broadcasts| E[🔗 WebSocket Server]
    E -->|Delivers Live Data| F[💻 Web Frontend]
```

Producer: Simulates live sports data and feeds it to Kafka.

Consumer: Processes streams, updates Redis cache, and notifies the frontend.

WebSocket Server: Pushes real-time updates to the browser.

Frontend: Receives instant live scores and stats.

## 📁 Directory Structure
```
/sports-event
├── src/
│   ├── kafka/
│   │   ├── Producer.py           # Kafka event producer
│   │   ├── Consumer.py           # Kafka event consumer
│   │   └── KafkaClientFactory.py # Kafka connection utility
│   ├── web/
│   │   └── index.html            # Live scores frontend
│   └── app.py                    # Backend application logic
├── docs/                         # Documentation
├── tests/                        # Automated tests
├── public/                       # Static assets
├── k8s/                          # Kubernetes deployment files
├── Dockerfile                    # Container build file
├── docker-compose.yml            # Multi-container orchestration
├── requirements.txt              # Python dependencies
└── README.md

```

## 🛠️ Tech Stack
Python – Backend & event simulation

Apache Kafka – High-performance event messaging

Redis – In-memory caching

WebSockets – Real-time data push to the frontend

Docker & Docker Compose – Containerization and orchestration

Kubernetes – Ready for scalable deployments

HTML/CSS/JavaScript – Frontend interface

⚡ Quick Start
1. Clone the Repository
bash
git clone https://github.com/Abhishekkapoor98/Live_Games.git
cd Live_Games
2. Spin Up Services (Docker)
bash
docker-compose up --build
This launches Kafka, Redis, backend, and frontend as containers.

3. Access the Live App
Open http://localhost:8000 (or your configured port)

## 🏗️ Manual Setup (No Docker)
Install Python dependencies:

bash
pip install -r requirements.txt
Ensure Kafka and Redis are running locally.

Run Kafka producer and consumer scripts in src/kafka/.

Start the backend (src/app.py) and serve the frontend (src/web/index.html).

## 📊 Usage Example
Simulate Events:
Run Producer.py to start pushing random scores/events.

Process & Push Events:
Consumer.py reads from Kafka, updates Redis, and pushes to the UI.

See the Live Feed:
Open the web UI to watch real-time updates for various sports.

## 🧩 Extend & Customize
Add new sports/events by writing additional producers/consumers.

Plug into real sports APIs by replacing or extending the simulation logic.

Scale in production via Kubernetes with manifests in /k8s/.

## 🤝 Contributing
Fork & clone this repository

Create a feature branch (git checkout -b feature/my-feature)

Commit and push your work

Open a Pull Request describing your changes

Contact: For questions, suggestions, or collaboration, open an issue or reach out on GitHub!

Enjoy building and learning with the Sport Live Event App!
