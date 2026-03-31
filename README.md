# Campus Course & Records Manager (CCRM) - MVP

👨‍💻 **Author:** Ayush Srivastav
🔗 **GitHub:** ayush24bai10241

---

## 📌 About This Project

This project is my **first Java Object-Oriented Programming (OOP) project**, developed as part of an academic assignment.

The goal of this MVP (Minimum Viable Product) is to demonstrate core OOP concepts in a clean and structured way. Instead of building a full system, the focus is on designing a solid **domain model** using proper principles.

---

## 🎯 Key Concepts Demonstrated

This project focuses on the following OOP principles:

* **Abstraction** → Implemented using the abstract `Person` class
* **Inheritance** → `Student` extends `Person`
* **Encapsulation** → Controlled access using private fields + getters/setters
* **Basic Object Modeling** → Representing real-world entities like Student and Course

---

## 🧱 Project Structure

```
edu.ccrm.domain
│
├── Person.java     # Abstract base class
├── Student.java    # Derived class with additional attributes
├── Course.java     # Course entity
│
Main.java           # Entry point (demo execution)
```

---

## 🚀 How to Run

1. Navigate to the root project directory:

   ```sh
   cd <project-folder>
   ```

2. Compile the Java files:

   ```sh
   javac Main.java edu/ccrm/domain/*.java
   ```

3. Run the program:

   ```sh
   java Main
   ```

---

## 🧪 What This Demo Does

The `Main` class demonstrates:

* Creating a `Student` object
* Creating a `Course` object
* Displaying their details using overridden `toString()` methods

---

## 📈 Future Improvements

This is just an MVP. Possible extensions include:

* Adding **Course Enrollment logic**
* Implementing **Faculty/Instructor classes**
* Building a **CLI or GUI interface**
* Adding **file/database persistence**
* Improving validation and error handling

---

## 💡 Note

This project is intentionally kept simple to focus on **strong OOP fundamentals**, which will serve as a base for more advanced Java projects in the future.

---

⭐ *Feedback and suggestions are welcome as I continue improving my Java and system design skills.*
