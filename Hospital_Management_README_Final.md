<div align="center">

# 🏥 Hospital Management System
### Qt-Based Desktop Hospital Administration Application

**Patient management • Appointments • Room allocation • Billing • Data persistence**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Qt Creator](https://img.shields.io/badge/IDE-Qt%20Creator-16A34A?style=for-the-badge)
![QMake](https://img.shields.io/badge/Build-QMake-2563EB?style=for-the-badge)
![OOP](https://img.shields.io/badge/Design-OOP-7C3AED?style=for-the-badge)

**4 CRUD operations · 3 core modules · 9 table columns**

[Features](#-implemented-features) • [Architecture](#-software-architecture) • [How to Run](#-how-to-run)

</div>

---

## 📖 Project Overview

The Hospital Management System is a desktop application developed using C++ and the Qt Widgets framework to simplify hospital administration. It provides a graphical interface for managing patient records, appointments, room allocation, billing and file-based data storage.

The project demonstrates object-oriented programming, event-driven GUI development, modular software design and data management using QVector.

## ✨ Implemented Features

| Feature | Description |
|---|---|
| Add patient | Create a new patient record |
| Search patient | Find a record using Patient ID |
| Modify patient | Update existing patient information |
| Delete patient | Remove a patient record |
| Appointment booking | Store patient appointment dates |
| Room allocation | Assign and update room numbers |
| Billing | Manage patient bill amounts |
| Save data | Write records to a text file |
| Load data | Retrieve previously saved records |
| Patient table | Display nine patient information columns |

## 🏗️ Software Architecture

```mermaid
flowchart TD
    U[User] --> GUI[Qt Widgets GUI]
    GUI --> MW[MainWindow]
    MW --> P[Patient records / QVector]
    MW --> FM[FileManager]
    FM -->|Save| F[patients.txt]
    F -->|Load| FM
    MW --> T[Patient records table]
    classDef ui fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef storage fill:#FEF3C7,stroke:#D97706,color:#78350F
    class U,GUI,T ui
    class MW,P core
    class FM,F storage
```

This diagram describes the logical architecture based on the project documentation.

## ⚙️ Working Principle

1. Launch the Qt desktop application.
2. Enter or search for patient information through the GUI.
3. Perform the selected patient operation.
4. Update the patient records and table display.
5. Save records to the text file when required.
6. Load saved records to restore previously stored information.

```mermaid
flowchart TD
    A([Start]) --> B[Open main window]
    B --> C{Select operation}
    C -->|Add| D[Create record]
    C -->|Search| E[Find by patient ID]
    C -->|Modify| F[Update record]
    C -->|Delete| G[Remove record]
    C -->|Save| H[Write text file]
    C -->|Load| I[Read text file]
    D --> J[Refresh or display information]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    J --> C
```

## 🧩 Module Description

### Patient Module

Stores Patient ID, name, age, gender, blood group, contact details, address, doctor name, disease, room number, appointment date, bill amount and remarks.

### Main Window Module

Handles the graphical interface, button events, patient operations and table widget updates. Qt's event-driven programming model supports interaction between GUI controls and application logic.

### File Manager Module

Handles saving and loading patient records using text-file storage. QFile and QTextStream are used for file handling as described in the original documentation.

## 🔄 CRUD Operations

| Operation | Meaning | Application |
|---|---|---|
| Create | Add | Register a patient |
| Read | Search | Retrieve details using Patient ID |
| Update | Modify | Change stored information |
| Delete | Remove | Delete an existing record |

## 📊 Patient Records Table

| Column | Information |
|---|---|
| Patient ID | Patient identifier |
| Name | Patient name |
| Age | Patient age |
| Gender | Gender |
| Blood Group | Blood group |
| Doctor | Assigned doctor |
| Disease | Disease information |
| Room Number | Room allocation |
| Bill Amount | Billing information |

## 💾 File-Based Data Persistence

```mermaid
sequenceDiagram
    participant U as User
    participant M as MainWindow
    participant F as FileManager
    participant S as patients.txt
    U->>M: Save data
    M->>F: Save patient records
    F->>S: Write records
    U->>M: Load data
    M->>F: Request saved records
    F->>S: Read records
    S-->>F: Stored data
    F-->>M: Patient records
    M-->>U: Display records
```

The application uses text-file storage rather than a database. Saved records can be loaded after restarting the application. The exact serialization format and automatic save/load behavior have not been verified.

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| C++ | Application logic and OOP |
| Qt Widgets | Desktop graphical interface |
| Qt Creator | Development environment |
| QMake | Build configuration |
| QVector | Patient record collection |
| QFile | File access |
| QTextStream | Text input and output |
| Qt event handling | GUI interaction |

## 📂 Project Structure

The following layout is based on the supplied project description.

```text
HospitalManagementSystem/
├── main.cpp
├── mainwindow.h
├── mainwindow.cpp
├── mainwindow.ui
├── patient.h
├── patient.cpp
├── filemanager.h
├── filemanager.cpp
└── patients.txt
```

### Source File Information

| File | Purpose |
|---|---|
| `main.cpp` | Application entry point |
| `mainwindow.h` | Main window declarations |
| `mainwindow.cpp` | GUI and patient operations |
| `mainwindow.ui` | Qt Designer interface |
| `patient.h` / `patient.cpp` | Patient data module |
| `filemanager.h` / `filemanager.cpp` | Persistent storage module |
| `patients.txt` | Text-file patient storage |

## ▶️ How to Run

1. Install Qt Creator and a compatible Qt desktop kit with a C++ compiler.
2. Download or clone the repository.
3. Open the existing QMake project (`.pro` file) in Qt Creator, if supplied.
4. Select a compatible desktop kit and configure the project.
5. Build and run the application.
6. Add sample patient records and test the available operations.
7. Save and load records to verify persistence.

The exact Qt version, QMake project filename and build configuration must be checked against the repository.

## 🧪 Functional Test Checklist

| Test | Expected result |
|---|---|
| Add patient | New record appears in the table |
| Search existing ID | Stored patient details are displayed |
| Modify patient | Updated information appears |
| Delete patient | Selected record is removed |
| Book appointment | Appointment date is stored |
| Allocate room | Room number is updated |
| Generate bill | Bill amount is stored |
| Save and load | Saved records are retrieved |
| Restart and load | Previously saved records are restored |

These are proposed validation checks, not independently verified test results.

## 🔧 Troubleshooting

| Issue | Suggested checks |
|---|---|
| Build failure | Verify Qt kit, compiler and QMake configuration |
| GUI does not launch | Check build output and Qt runtime dependencies |
| Records not saved | Check file path and write permissions |
| Records not loaded | Check file location and stored format |
| Table not updated | Check operation handling and table refresh logic |

## 🚀 Future Enhancements

- SQLite or MySQL database integration.
- Doctor and staff management modules.
- Authentication and role-based access.
- Advanced billing and PDF report generation.
- Dashboard and analytics.
- Input validation and secure patient-data storage.

This is a learning prototype, not a production clinical system. Use fictional records for demonstrations; do not publish real patient information.

## 🎓 Learning Outcomes

C++ object-oriented programming, Qt Widgets, event-driven programming, GUI development, QVector, QFile, QTextStream, CRUD operations, modular software architecture and desktop application development.

---

## 👩‍💻 Author

**Tabjul Laxmi Keerthana** — Qt Development

⭐ If you found this project useful, consider giving it a star on GitHub!
