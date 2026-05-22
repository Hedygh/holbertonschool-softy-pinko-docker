# Docker Project – Softy Pinko Infrastructure

## Overview

This project introduces the fundamentals of Docker by progressively building a complete web application infrastructure.

The goal is to understand how to:

* Containerize applications
* Separate services front-end / back-end
* Connect services together
* Orchestrate multiple containers
* Route traffic using a proxy server
* Scale applications horizontally

By the end of the project, you will have a fully working architecture with:

* A front-end server
* Multiple back-end API servers
* A reverse proxy
* Load balancing between API servers

---

## Why Docker?

Docker allows you to package an application with all its dependencies into a container.

This ensures that:

* The application runs the same everywhere
* No environment issues occur
* Deployment becomes easier and faster

Instead of installing everything manually, Docker lets you define your environment once using a Dockerfile.

---

## Project Architecture Final)

Client → Proxy Nginx → Front-end
                 ↓
               Back-end API servers)

The proxy acts as a single entry point and distributes traffic between services.

---

## Task 0 – First Docker Image

### Goal
Create a simple Docker image based on Ubuntu that prints "Hello, World!".

### What you learn

* What a Dockerfile is
* How to build an image
* Difference between image and container
* How a container runs a command

### Key concept
Dockerfile = instructions to build an environment
Container = running instance of that environment

---

## Task 1 – Back-end Flask API)

### Goal
Run a Flask server inside a Docker container.

### What you learn

* Install packages inside a container Python, pip, Flask)
* Run a long-lived process server)
* Expose ports

### Key concept
Containers can run services not just commands)

---

## Task 2 – Front-end Nginx)

### Goal
Serve a static website using Nginx in a Docker container.

### What you learn

* Use pre-built images nginx)
* Serve static files
* Configure a web server

### Key concept
One container = one responsibility front-end vs back-end)

---

## Task 3 – Front-end ↔ Back-end Communication

### Goal
Make the front-end fetch data from the back-end API.

### What you learn

* HTTP communication between services
* AJAX requests
* CORS Cross-Origin Resource Sharing)

### Key concept
Separate containers can communicate via network requests

---

## Task 4 – Docker Compose

### Goal
Run multiple containers together using a single command.

### What you learn

* docker-compose.yml structure
* Define multiple services
* Automatic network creation

### Key concept
Docker Compose orchestrates multi-container applications

---

## Task 5 – Reverse Proxy Nginx)

### Goal
Create a proxy server that routes requests to front-end or back-end.

### What you learn

* Reverse proxy concept
* Routing traffic / → front, /api → back)
* Hide internal services behind a single entry point

### Key concept
Clients only interact with the proxy, not individual services

---

## Task 6 – Horizontal Scaling

### Goal
Run multiple back-end servers and distribute traffic between them.

### What you learn

* Horizontal scaling
* Load balancing Round Robin)
* High availability principles

### Key concept
Instead of one powerful server, use multiple smaller ones

---

## Final Takeaways

This project demonstrates how modern applications are built:

* Applications are split into multiple services
* Each service runs in its own container
* Services communicate over a network
* A proxy manages traffic
* Systems can scale horizontally

This architecture is widely used in:

* Cloud environments AWS, GCP)
* Microservices architectures
* Kubernetes deployments

---

## Useful Commands

### Build images
docker compose build

### Run all services
docker compose up

### Scale back-end servers
docker compose up --scale back-end=2

---

## Conclusion

This project is a complete introduction to containerized architecture.

You now understand how to:

* Build containers
* Run services
* Connect components
* Route traffic
* Scale applications

These are foundational skills for modern backend and DevOps engineering.
