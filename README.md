# Campus Course & Records Manager (CCRM)

The **Campus Course & Records Manager (CCRM)** is a Java SE project that simulates a course registration and record management system.  

It includes:
- Domain classes (Student, Instructor, Course, Enrollment, etc.)
- Services (CRUD operations, search, filtering, enrollment management)
- CLI Menu (text-based user interface to interact with the system)
- CSV Import/Export (load and save data for persistence)
- Backup utility (using Java NIO.2 for modern file operations)

This project demonstrates Object-Oriented Programming concepts, Java SE libraries, design patterns, error handling, streams, and assertions. It also satisfies syllabus-mapped topics with explicit file/class references.

---

## How to Install Java on Windows
<img width="660" height="530" alt="image" src="https://github.com/user-attachments/assets/e23e9ac2-db09-41f2-b80f-20fc68088d41" />

### Step 1: Download JDK
- Visit the official Oracle website: [Oracle Java Downloads](https://www.oracle.com/in/java/).
- Click on **Download Java**.
- Choose the **Windows x64 Installer**.
<img width="660" height="371" alt="image" src="https://github.com/user-attachments/assets/93d539e5-2bfe-41d6-94b9-b5bfd403edab" />

### Step 2: Install JDK
- Open your **Downloads** folder.
- Double-click the installer (e.g., `jdk-25_windows-x64_bin.exe`).
- Follow the wizard and install.
<img width="658" height="532" alt="image" src="https://github.com/user-attachments/assets/e1690bb0-3e8a-4772-abca-a4b33306226e" />

### Step 3: Configure Environment Variables
- Navigate to:  
  `C:\Program Files\Java\jdk-25\bin`  
  (replace version if different).
- Copy the path.
- Open **Environment Variables** → Edit **Path** → Add the copied path → Save.
<img width="526" height="557" alt="image" src="https://github.com/user-attachments/assets/51353060-c84e-43f3-a1fa-ec0f8f52ee59" />

### Step 4: Verify Installation
Open **Command Prompt** and run:
```bash
java --version
```

If you see the installed version, Java is set up successfully.

---

## How to Compile and Run the Project

You can run the project using either **Eclipse IDE** or **IntelliJ IDEA**.

### Step 1: Open IDE
Launch Eclipse or IntelliJ.

### Step 2: Import Project
- Click **Open Project**.
- Select the **ccrm** project folder.

### Step 3: Run Main Class
- Navigate to:  
  `edu.ccrm.cli.MainMenu`
- Right-click → Run **MainMenu.main()**.

### Step 4: CLI Output Example
```
===== Campus Course & Records Manager =====
1. Add Student
2. Add Course
3. Enroll Student
4. View Records
5. Export/Import Data
0. Exit
Enter choice:
```

---

## Sample Usage Workflow

1. **Add a student**  
   Input student name, ID, and semester.  
   System stores details in memory.

2. **Add a course**  
   Provide course code, title, credits, and instructor.  

3. **Enroll a student**  
   Choose student and course → Enrollment record is created.  

4. **View records**  
   Displays students, courses, and enrollment lists with filtering via streams.

5. **Export data**  
   Save student and course lists to CSV using NIO.2.  

6. **Import data**  
   Load existing records from a CSV file into the system.  

---

## Java Evolution (Short Timeline)

- **1995**: Java 1.0 — “Write Once, Run Anywhere”.
- **1998**: Java 2 (J2SE) — Introduced Collections Framework.
- **2004**: Java 5 — Generics, annotations, enums, enhanced for-loops.
- **2014**: Java 8 — Lambdas, Streams API, functional-style programming.
- **2017–2021 (Java 9–17)**: JPMS modules, `var`, performance improvements.
- **2021–2024+ (Java 17–25)**: Records, sealed classes, pattern matching, new APIs.

---

## Java Editions: ME vs SE vs EE

- **Java ME (Micro Edition)**: Lightweight version for embedded/IoT/mobile devices.  
- **Java SE (Standard Edition)**: Core language + libraries for desktop, CLI, and client-server apps. *(CCRM uses Java SE.)*  
- **Java EE / Jakarta EE (Enterprise Edition)**: Enterprise-level web applications with Servlets, JSP, JPA, and EJBs.  

---

## JDK vs JRE vs JVM

- **JVM (Java Virtual Machine)**: Executes compiled `.class` bytecode.  
- **JRE (Java Runtime Environment)**: JVM + core libraries for running Java applications.  
- **JDK (Java Development Kit)**: JRE + compiler (`javac`) + development tools for coding.  

---

## Mapping Syllabus Topics to Project Files

| Concept                | Where Used |
|------------------------|------------|
| Encapsulation          | `edu.ccrm.domain.Person`, `Student`, `Course` (private fields + getters/setters) |
| Inheritance/Abstraction| `Person` (abstract) → `Student`, `Instructor` |
| Polymorphism           | `toString()` overrides in `Student`, `Instructor` |
| Enums                  | `Semester`, `Grade` |
| Streams & Lambdas      | Filtering in `CourseService`, `StudentService` |
| NIO.2 File I/O         | `ImportExportService` (backup/export with Paths, Files API) |
| Singleton Pattern      | `AppConfig` |
| Builder Pattern        | `Course.Builder` |
| Custom Exceptions      | `DuplicateEnrollmentException`, `MaxCreditLimitExceededException` |
| Assertions             | `EnrollmentService` (enable with `-ea`) |
| Immutable Class        | `ImmutableName` |
| Nested Classes         | `NestedDemo` (inner + static nested) |
| Interfaces             | `Persistable`, `Searchable` |
| Anonymous Inner Class  | `MainMenu` (Runnable callback) |
| Lambdas                | Used in filtering/searching lists |

---

## Enabling Assertions

Run with the `-ea` flag:
```bash
java -ea -cp out edu.ccrm.cli.MainMenu
```

Assertions help validate assumptions during runtime.

---

## Acknowledgments

This project references tutorials and explanations from:
- [GeeksforGeeks](https://www.geeksforgeeks.org/)
- [Javatpoint](https://www.javatpoint.com/)
