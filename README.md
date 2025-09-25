Campus Course & Records Manager (CCRM)

The Campus Course & Records Manager (CCRM) is a Java SE project that simulates a simple course registration and record management system.

It includes:

Domain classes (Student, Instructor, Course, Enrollment, etc.)

Services (CRUD operations, search, filtering, enrollment management)

CLI Menu (text-based user interface to interact with the system)

CSV Import/Export (load and save data for persistence)

Backup utility (using Java NIO.2 for modern file operations)

This project demonstrates core Object-Oriented Programming concepts, Java SE libraries, design patterns, error handling, streams, and assertions. It also satisfies syllabus-mapped topics with explicit file/class references.

How to Install Java on Windows

To code in Java, you first need the Java Development Kit (JDK) installed.

Step 1: Download JDK

Visit the official Oracle website: Oracle Java Downloads
.

Click on Download Java.

Choose the Windows x64 Installer (for 64-bit systems).

Step 2: Install JDK

Go to your Downloads folder.

Double-click the installer (e.g., jdk-25_windows-x64_bin.exe).

Follow the wizard → Click Next → Install.

Step 3: Configure Environment Variables

Navigate to:

C:\Program Files\Java\jdk-25\bin


(replace version number if different).

Copy the bin path.

Search for Environment Variables in Windows search.

Edit Path variable → Click New → Paste the copied path → Save.

Step 4: Verify Installation

Open Command Prompt and type:

java --version


Expected output (may vary by version):

java 25 2025-03-18
Java(TM) SE Runtime Environment
Java HotSpot(TM) 64-Bit Server VM


If you see a version number, Java is installed successfully.

▶ How to Compile & Run the Project

You can use either Eclipse IDE or IntelliJ IDEA.

Step 1: Open IDE

Launch Eclipse or IntelliJ.

Step 2: Open Project

Click Open Project → Select the ccrm project folder.

Step 3: Run Main Class

Navigate to:

edu.ccrm.cli.MainMenu


Right-click → Run MainMenu.main().

Step 4: CLI Menu Output

Example run:

Campus Course & Records Manager
1. Add Student
2. Add Course
3. Enroll Student
4. View Records
5. Export/Import Data
0. Exit
Enter choice:

Java Evolution (Short Timeline)

1995: Java 1.0 — “Write Once, Run Anywhere”.

1998: Java 2 (J2SE) — Introduced Collections Framework.

2004: Java 5 — Generics, annotations, enums, enhanced for-loops.

2014: Java 8 — Lambdas, Streams API, functional-style programming.

2017–2021 (Java 9–17): JPMS modules, var, performance boosts.

2021–2024+ (Java 17–25): Records, sealed classes, pattern matching, more APIs.

Java Editions: ME vs SE vs EE

Java ME (Micro Edition)
Lightweight version for embedded/IoT/mobile devices.

Java SE (Standard Edition)
Core language + libraries for desktop, CLI, and client-server apps.
(CCRM uses Java SE.)

Java EE / Jakarta EE (Enterprise Edition)
Enterprise-level web apps: Servlets, JSP, JPA, EJBs.

⚙ JDK vs JRE vs JVM

JVM (Java Virtual Machine) → Runs compiled .class bytecode.

JRE (Java Runtime Environment) → JVM + core libraries (for running apps).

JDK (Java Development Kit) → JRE + compiler (javac) + dev tools (for coding).

📑 Mapping Syllabus Topics to Project Files
Concept	Where Used
Encapsulation	edu.ccrm.domain.Person, Student, Course (private fields + getters/setters)
Inheritance & Abstraction	Person (abstract) → Student, Instructor
Polymorphism	toString() overrides in Student, Instructor
Enums	Semester, Grade
Streams & Lambdas	Filtering in CourseService, StudentService
NIO.2 File I/O	ImportExportService (backup/export with Paths, Files API)
Singleton	AppConfig (ensures one config instance)
Builder Pattern	Course.Builder
Custom Exceptions	DuplicateEnrollmentException, MaxCreditLimitExceededException
Assertions	EnrollmentService (-ea to enable)
Immutable class	ImmutableName
Nested Classes	NestedDemo (inner + static nested)
Interfaces	Persistable, Searchable
Anonymous Inner Class	MainMenu (Runnable callback)
Lambdas	Used in filtering/searching student/course lists
Enabling Assertions

Run with -ea flag:

java -ea -cp out edu.ccrm.cli.MainMenu


Assertions help validate assumptions during runtime.

Acknowledgments

This project references tutorials and explanations from:

GeeksforGeeks

Javatpoint
