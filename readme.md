# 🚀 Cloud Task Scheduler & API Management System

## 📌 Overview
This project is a backend system built using Java Spring Boot that simulates a cloud-based task scheduling environment. It allows users to create, manage, and execute tasks using different scheduling algorithms.

The system is designed to demonstrate real-world backend development concepts such as REST APIs, task management, and scheduling logic similar to enterprise workflow systems.

---

## 🛠️ Tech Stack
- Java
- Spring Boot
- REST APIs (HTTP, JSON)
- Maven
- Basic Scheduling Algorithms

---

## ⚙️ Features
- Create and manage tasks via REST APIs
- Retrieve all tasks
- Task scheduling using:
  - Shortest Job First (SJF)
  - Priority Scheduling
- Lightweight backend system with real-time data handling

---

## 📂 API Endpoints

| Method | Endpoint | Description |
|-------|--------|-------------|
| GET | `/api/tasks` | Get all tasks |
| POST | `/api/tasks` | Add new task |
| GET | `/api/tasks/sjf` | Execute SJF scheduling |
| GET | `/api/tasks/priority` | Execute Priority scheduling |

---

## ▶️ Run the Project

### Prerequisites
- Java 17+
- Maven

### Steps
```bash
cd backend
mvn spring-boot:run
