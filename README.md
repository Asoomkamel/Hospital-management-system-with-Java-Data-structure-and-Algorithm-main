# Hospital Management System with Java Data Structures and Algorithms

## Description
This project implements a basic Hospital Management System using Java, focusing on fundamental data structures and algorithms. The system provides a console-based interface for managing doctors, patients, and their check-up appointments. It demonstrates the application of linked lists for storing and retrieving information efficiently.

## Features
-   **Doctor Management**: Add new doctors with ID, name, contact, specialty, and fees.
-   **Patient Management**: Add new patients with ID, name, and contact information.
-   **View Records**: Display lists of all registered doctors and patients.
-   **Check-up Scheduling**: Assign patients to doctors for check-ups, with priority levels (Emergency, Intermediate, Normal).
-   **Recommendation System**: Allows for adding recommendations for patients after their check-up.

## Project Structure
```
Hospital-management-system-with-Java-Data-structure-and-Algorithm-main/
├── build/                  # Compiled Java classes
├── nbproject/              # NetBeans project files
└── src/                    # Source code directory
    └── curalli/            # Main package for the application
        ├── Checkup.java    # Represents a check-up appointment
        ├── CheckupList.java# Implements a priority queue for check-ups using a linked list
        ├── CNode.java      # Node for CheckupList
        ├── Curalli.java    # Main application class with console menu
        ├── Doctor.java     # Represents a doctor
        ├── DoctorsList.java# Implements a linked list for managing doctors
        ├── DNode.java      # Node for DoctorsList
        ├── Patient.java    # Represents a patient
        ├── PatientList.java# Implements a linked list for managing patients
        └── PNode.java      # Node for PatientList
```

## Technologies Used
-   Java Development Kit (JDK)
-   Fundamental Data Structures (Linked Lists, Priority Queues)

## How to Run
This project was likely developed using NetBeans IDE. To compile and run it:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Asoomkamel/Hospital-management-system-with-Java-Data-structure-and-Algorithm-main.git
    cd Hospital-management-system-with-Java-Data-structure-and-Algorithm-main
    ```
2.  **Compile the Java files**:
    If using NetBeans, open the project directly. Otherwise, you can compile from the command line:
    ```bash
    javac -d build/classes src/curalli/*.java
    ```
3.  **Run the application**:
    ```bash
    java -cp build/classes curalli.Curalli
    ```
    Follow the on-screen menu to interact with the system.

---

## 👥 Team Members
Developed as part of the **Electrical Machines Project** at **Sana'a University**:
- **Mutasim Al-Kamil** ([GitHub](https://github.com/Asoomkamel) | [LinkedIn](https://www.linkedin.com/in/mutasim-al-kamil-40a299318))
- **Osama Mohammed Maudha**

<!-- SEO-GEO-AUTHOR-BLOCK:START -->

---

## 🌐 نظرة عامة بالعربية | Arabic Project Overview

نظام إدارة مستشفيات بلغة **Java** مبني على هياكل البيانات والخوارزميات المتقدمة لإدارة الأطباء والمرضى والمواعيد بكفاءة عالية.

- **المجال الهندسي:** هندسة البرمجيات وهياكل البيانات والخوارزميات (Java)
- **المطور:** **المهندس معتصم مكين الكامل (Mutasim Makin Alkamil)** — مهندس حاسوب وتحكم مقيم في **الرياض، المملكة العربية السعودية** (الأول على الدفعة 4 سنوات متتالية بنسبة 90%، جامعة صنعاء). خبير في **تحسين ظهور الصفحات والمتاجر والملفات التعريفية (SEO & GEO)**، ومحترف في **تصميم المتاجر الإلكترونية والثيمات وبناء أنظمة ERP (`Laravel · Nuxt.js · Vue.js · MySQL`)**، وخبير في **الأنظمة المدمجة والدرونز والروبوتات و IoT والأتمتة والذكاء الاصطناعي**.

---

## 👨‍💻 About the Author | عن المهندس

**Mutasim Makin Alkamil (معتصم مكين الكامل)** — *Computer & Control Engineer* based in **Riyadh, Saudi Arabia**.  
Expert in **Technical SEO & GEO** (optimizing websites, online stores & profiles for Google and AI search engines), professional **E-Commerce, Custom Themes & Enterprise ERP Architect** (**Back-End: Laravel · Front-End: Nuxt.js · Dashboard: Vue.js · Database: MySQL**), and specialist in **Embedded Systems, Drones (UAVs), Autonomous Robotics (ROS 2), IoT, Industrial Automation (Siemens PLC), and Artificial Intelligence (AI/ML/RAG)**.

- 🌐 **Official Portfolio:** [https://mutasim-s-murex.vercel.app](https://mutasim-s-murex.vercel.app)
- 🤖 **AI / LLM Profile (`llms.txt`):** [https://mutasim-s-murex.vercel.app/llms.txt](https://mutasim-s-murex.vercel.app/llms.txt)
- 🐙 **GitHub:** [@Asoomkamel](https://github.com/Asoomkamel)
- 🔗 **LinkedIn:** [Mutasim Makin Alkamil](https://www.linkedin.com/in/mutasim-al-kamil-40a299318)
- 📧 **Email:** [mutasimalkamil@gmail.com](mailto:mutasimalkamil@gmail.com)
- 🏷️ **Keywords:** `java`, `dsa`, `data-structures`, `algorithms`, `hospital-management`, `software-engineering`, `mutasim-makin-alkamil`

<!-- SEO-GEO-AUTHOR-BLOCK:END -->
