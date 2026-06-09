# 👥 HR Management System (HRMS)

A comprehensive Human Resources Management platform designed to streamline employee lifecycles, payroll processing, performance evaluation, and organizational workflows.

---

## 🚀 Key Features

* **Employee Directory:** Centralized profiles tracking contact info, roles, and employment history.
* **Onboarding & Offboarding:** Automated checklists for seamless employee transitions.
* **Time & Attendance:** Digital clock-in/out, timesheet approvals, and shift scheduling.
* **Leave Management:** Custom time-off policies, holiday calendars, and approval workflows.
* **Payroll & Benefits:** Automated salary calculations, tax deductions, and bonus management.
* **Performance Tracking:** Quarterly reviews, KPI setting, and 360-degree feedback tools.

---

## 🛠️ System Architecture & Tech Stack

* **Frontend:** Angular (TypeScript, RxJS, Angular Material)
* **Backend:** Java (Spring Boot, Spring Security, Hibernate)
* **Database:** PostgreSQL / MySQL (Secure employee data storage)
* **Authentication:** JWT (JSON Web Tokens) with Role-Based Access Control (RBAC)

---

## 📋 Role-Based Access Control (RBAC)

The system enforces strict data privacy boundaries based on three main user tiers:

1. **Admin / HR Manager:** Full access to payroll configurations, system settings, and all employee records.
2. **Line Manager:** Access to view team metrics, approve leave requests, and submit performance reviews.
3. **Employee:** Self-service portal to update personal details, view payslips, and request time off.

---

## 💻 Getting Started

### Prerequisites
* **Java Development Kit (JDK):** Version 17 or higher
* **Build Tool:** Maven (v3.8+) or Gradle
* **Node.js & npm:** Node v18+ (Required for Angular CLI)
* **Angular CLI:** Installed globally (`npm install -g @angular/cli`)

### Setup and Installation

#### 1. Backend Setup (Java / Spring Boot)
1. Navigate to the backend directory:
   ```bash
   cd hrms-backend
   ```
2. Configure your database connections in `src/main/resources/application.properties` (or `application.yml`).
3. Build the project and download dependencies:
   ```bash
   mvn clean install
   ```
4. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

#### 2. Frontend Setup (Angular)
1. Navigate to the frontend directory:
   ```bash
   cd hrms-frontend
   ```
2. Install the necessary Node dependencies:
   ```bash
   npm install
   ```
3. Start the Angular local development server:
   ```bash
   ng serve
   ```
4. Open your browser and navigate to `http://localhost:4200/`.

---

## 🔒 Security & Compliance

* **GDPR & CCPA Compliant:** Built-in features for employee data deletion and export requests.
* **Data Encryption:** All sensitive personal data (e.g., identity numbers, bank routing numbers) is encrypted at rest using AES-256.
