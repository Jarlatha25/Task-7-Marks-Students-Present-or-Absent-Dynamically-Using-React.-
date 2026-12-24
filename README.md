# Task-7-Marks-Students-Present-or-Absent-Dynamically-Using-React.-
import React, { useState } from "react";
import "./App.css";

function App() {
  const initialStudents = [
    { id: 1, name: "Arun", status: "Not Marked" },
    { id: 2, name: "Priya", status: "Not Marked" },
    { id: 3, name: "Kumar", status: "Not Marked" },
    { id: 4, name: "Divya", status: "Not Marked" },
    { id: 5, name: "Rahul", status: "Not Marked" },
    { id: 6, name: "Sneha", status: "Not Marked" },
    { id: 7, name: "Vijay", status: "Not Marked" },
    { id: 8, name: "Anitha", status: "Not Marked" }
  ];

  const [students, setStudents] = useState(initialStudents);

  const presentCount = students.filter(
    student => student.status === "Present"
  ).length;

  const absentCount = students.filter(
    student => student.status === "Absent"
  ).length;

  const notMarkedCount = students.filter(
    student => student.status === "Not Marked"
  ).length;

  const markAttendance = (id, status) => {
    setStudents(prev =>
      prev.map(student =>
        student.id === id
          ? { ...student, status }
          : student
      )
    );
  };

  const markAllPresent = () => {
    setStudents(prev =>
      prev.map(student => ({
        ...student,
        status: "Present"
      }))
    );
  };

  const resetAttendance = () => {
    setStudents(initialStudents);
  };

  return (
    <div className="attendance-container">

      <div className="attendance-box">

        <h1>Student Attendance Tracker</h1>

        <p className="subtitle">
          Mark students as Present or Absent
        </p>

        <div className="summary">

          <div className="summary-card present-card">
            <h2>{presentCount}</h2>
            <p>Present</p>
          </div>

          <div className="summary-card absent-card">
            <h2>{absentCount}</h2>
            <p>Absent</p>
          </div>

          <div className="summary-card pending-card">
            <h2>{notMarkedCount}</h2>
            <p>Not Marked</p>
          </div>

        </div>

        <h2 className="list-title">Student List</h2>

        {students.map(student => (
          <div className="student-card" key={student.id}>

            <div className="student-info">
              <h3>{student.name}</h3>

              <span className={`status ${student.status
                .toLowerCase().replace(" ", "-")}`}>
                {student.status}
              </span>
            </div>

            <div className="actions">

              <button
                className="present-btn"
                onClick={() =>
                  markAttendance(student.id, "Present")
                }
              >
                Present
              </button>

              <button
                className="absent-btn"
                onClick={() =>
                  markAttendance(student.id, "Absent")
                }
              >
                Absent
              </button>

            </div>

          </div>
        ))}

        <div className="bottom-actions">

          <button
            className="all-present-btn"
            onClick={markAllPresent}
          >
            Mark All Present
          </button>

          <button
            className="reset-btn"
            onClick={resetAttendance}
          >
            Reset Attendance
          </button>

        </div>

        <div className="attendance-result">
          <h3>Attendance Summary</h3>

          <p>
            Total Students: <strong>{students.length}</strong>
          </p>

          <p>
            Present Students: <strong>{presentCount}</strong>
          </p>

          <p>
            Absent Students: <strong>{absentCount}</strong>
          </p>

          <p>
            Attendance Percentage: <strong>
              {students.length
                ? ((presentCount / students.length) * 100).toFixed(1)
                : 0}%
            </strong>
          </p>
        </div>

      </div>

    </div>
  );
}

export default App;
