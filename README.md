# 🏠 AI-Enabled Home Care Management System

This project is a smart platform where **Patients** can request home care, an **AI** checks how urgent the request is, and an **Admin** assigns a **Caregiver** to help them.

> **💡 Note for the Teacher:** You can see the visual UML diagrams (Use Case, Class, Sequence, ER Diagram, Database Schema) by opening the file **`Visual UML Diagrams.html`** in your browser.

---

## 🛠️ Tech Stack (The Tools We Used)
*   **Frontend (The Look):** **React** — used to build the buttons, forms, and pages you see.
*   **Backend (The Brain):** **Spring Boot** — manages the users, the logic, and the AI rules.
*   **Database (The Storage):** **H2 Database** — a simple, "in-memory" database that stores data while the app is running.

---

## 📋 What you need on your computer
Before running this, make sure the following are installed:
1.  **Java 17 (or newer):** To run the Backend.
2.  **Node.js:** To run the Frontend.
3.  **Maven:** To help build the Backend code.

---

## 🚀 How to Run the Project

### 1. Start the Backend (The Brain)
1.  Open your terminal or command prompt.
2.  Navigate into the `backend` folder.
3.  Run this command:
    ```bash
    mvn spring-boot:run
    ```
4.  Wait until you see "Started HomeCareApplication". It runs on **Port 8081**.

### 2. Start the Frontend (The Look)
1.  Open a **second** terminal window.
2.  Navigate into the `frontend` folder.
3.  Type `npm install` (only the first time you run it).
4.  Run this command:
    ```bash
    npm run dev
    ```
5.  Open your browser and go to: `http://localhost:5173`

---

## 🗄️ How to see the Database
While the backend is running, you can see the data in your browser:
*   **URL:** `http://localhost:8081/h2-console`
*   **JDBC URL:** `jdbc:h2:mem:kamal`
*   **User Name:** `sa`
*   **Password:** `password`

---

## 🤖 The AI Part
The project has a service that looks for words like *"severe"*, *"fever"*, or *"pain"* in the patient's request description. It then automatically marks the request as **HIGH** urgency so the Admin knows it's important!
