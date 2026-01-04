# HC-03 | EdTech – Personalized Study Plan Generator

## 📌 Overview

The **Personalized Study Plan Generator** is an intelligent EdTech application designed to help students plan, track, and optimize their study schedules. The system dynamically adapts study plans based on subject difficulty, available study time, upcoming exams, and user behavior such as completed or missed tasks.

This project focuses on improving productivity, reducing burnout, and ensuring consistent exam preparation through automation and smart rescheduling.

---

## 🎯 Problem Statement

Students often struggle with:

* Poor time management
* Overloaded or unrealistic study schedules
* Missed tasks leading to backlog and stress
* Lack of adaptability in static timetables

Traditional study planners fail to adjust based on real progress and changing priorities.

---

## 💡 Solution

This system generates **personalized and dynamic study plans** that:

* Adapt daily and weekly based on progress
* Automatically reschedule missed tasks
* Balance workload to avoid burnout
* Prioritize subjects based on difficulty and exam proximity

The planner evolves with the student instead of remaining static.

---

## ✨ Key Features

### 🗓️ Personalized Study Planning

* Plans based on:

  * Subject difficulty
  * Available daily study hours
  * Upcoming exams and deadlines
* Supports daily and weekly schedules

### 📊 Daily Study Dashboard

* Shows:

  * Today’s tasks
  * Time required per task
  * Completion progress
* Clean and distraction-free UI

### 🔄 Smart Auto-Rescheduling

* Automatically moves missed tasks forward
* Adjusts future workload to prevent overload
* Maintains realistic and achievable plans

### 📈 Weekly Progress Report

* Tracks:

  * Time spent per subject
  * Task completion percentage
  * Missed vs completed tasks
* Helps students analyze performance and improve planning

---

## 🧠 Core Logic

### Study Plan Generation Factors

* **Difficulty Level**: Hard subjects get more time allocation
* **Available Time**: Plans adjust to user-defined study hours
* **Exam Priority**: Subjects with upcoming exams are prioritized
* **Task Status**: Completed and missed tasks influence future plans

### Dynamic Adjustment Logic

* Missed tasks are rescheduled automatically
* Completed tasks reduce future load
* Planner ensures balance between consistency and rest

---

## 🛠️ Tech Stack

* **Frontend**: React (JSX)
* **Styling**: Tailwind CSS
* **Logic**: JavaScript
* **State Management**: React Hooks / Context API
* **Storage**: Local Storage (offline support)

---

## 📂 Project Structure (Example)

```
src/
├── components/
│   ├── Dashboard.jsx
│   ├── WeeklyReport.jsx
│   ├── TaskList.jsx
│   └── Planner.jsx
├── utils/
│   └── planGenerator.js
├── data/
│   └── subjects.js
├── App.jsx
├── main.jsx
└── index.css
```

---

## 🚀 How It Works

1. User enters subjects, difficulty levels, and exam dates
2. User sets available daily study hours
3. System generates a personalized study plan
4. User marks tasks as completed or missed
5. Planner dynamically adjusts future schedules
6. Weekly reports provide performance insights

---

## 📌 Use Cases

* School and college students
* Competitive exam aspirants
* Self-learners and online course students
* Productivity-focused learners

---

## 🧪 Evaluation Criteria (Hackathon Ready)

* Innovation in adaptive planning
* Practical real-world applicability
* Clean and responsive UI
* Logical workload distribution
* Offline usability

---

## 🔮 Future Enhancements

* AI-based difficulty prediction
* Exam score-based plan adjustment
* Cloud sync and multi-device support
* Reminder and notification system
* Gamification (streaks, rewards)

---

## 🏁 Conclusion

The **Personalized Study Plan Generator** is a smart, adaptive, and student-centric solution that goes beyond traditional timetables. By continuously adjusting to real progress and constraints, it helps learners stay consistent, productive, and stress-free while preparing for exams.

---

## 👤 Author

**Aditya Thakur**

---

## 📜 License

This project is created for educational and hackathon purposes.
