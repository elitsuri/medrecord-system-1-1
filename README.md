# MedRecord System 1

> Medical records management with HL7-FHIR and appointment scheduling

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Angular, TypeScript, Spring Boot, PostgreSQL

## 🏗️ Architecture
Backend service with Angular, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/medrecord-system-1
cd medrecord-system-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
