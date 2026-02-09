<p align="center"> <img src="https://github.com/CyberArcenal/payrollx/blob/main/build/icon.png" alt="PayrollX Logo" width="200"/> </p>
# PayrollX

**Enterprise-grade Payroll Attendance Management System**  
Built with **Electron (CommonJS IPC backend)**, **React/TypeScript frontend**, and **TypeORM ORM**. Designed for audit-safe workflows, modular handler architecture, and role-based UI.

---

## ✨ Features
- **Attendance Logging**
  - RFID scanner, manual entry, offline caching
  - Duplicate prevention & grace period logic
  - Audit trail for every log

- **Payroll Computation**
  - Base pay × attendance days
  - Overtime, holiday pay, deductions
  - Admin overrides & default fallbacks
  - Exportable payroll slips

- **Notifications**
  - Rich context notifications via IPC handler
  - Types: `attendance_logged`, `payroll_generated`, `settings_updated`

- **UI/UX**
  - Role-based access (Admin, HR, Employee)
  - Cached dashboards with manual refresh + audit log
  - Reports export (CSV, PDF)

---

## 🏗️ Architecture
- **Electron Backend**
  - CommonJS modules
  - IPC handler for secure communication
  - Service layer for modular workflows

- **Frontend**
  - React + TypeScript + Vite
  - Role-based UI components
  - Responsive dashboards

- **Database**
  - TypeORM for schema clarity & migrations
  - Audit-safe logging for all transactions
  - Cross-database compatibility

---

## 🚀 Roadmap
1. **Core Attendance Module** – input sources, validation, caching  
2. **Payroll Engine** – computation rules, overrides, fallbacks  
3. **Notification System** – IPC-driven, rich context keys  
4. **Role-based UI** – dashboards, reports, exports  
5. **CI/CD Pipeline** – automated testing, release notes, documentation  

---

## 📦 Installation
```bash
git clone https://github.com/CyberArcenal/PayrollX
cd PayrollX
npm install
npm run dev
```

---

## 📖 Documentation
- **README.md** – overview & setup
- **/docs** – schema diagrams, workflow breakdown
- **Release Notes** – layered communication (summary → features → technical details)

---

## 🏷️ Tagline
> *“PayrollX: Audit-safe payroll powered by attendance.”*