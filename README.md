<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Student Portfolio</title>
  <link rel="stylesheet" href="style.css" />
  <style>
    body {
      background-color: #e6f2f1; /* Light teal background */
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
    }

    .button-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin: 20px 0;
    }

    .button-nav button {
      padding: 10px 20px;
      border: none;
      background-color: #005f73;
      color: white;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
      transition: background-color 0.3s;
    }

    .button-nav button:hover {
      background-color: #0a9396;
    }

    .section {
      margin: 40px 20px;
      padding: 20px;
      border: 1px solid #ccc;
      border-radius: 8px;
      background-color: #f8f9fa;
    }

    header .container {
      text-align: center;
    }

    .profile-photo {
      display: block;
      width: 150px;
      height: 150px;
      border-radius: 50%;
      object-fit: cover;
      margin: 20px auto;
      border: 3px solid #005f73;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 20px;
    }

    table, th, td {
      border: 1px solid #ccc;
    }

    th, td {
      padding: 10px;
      text-align: center;
    }

    th {
      background-color: #e0f7fa;
    }
  </style>
</head>
<body>
  <header class="header">
    <div class="container">
      <img src="rajoluusha.jpg" alt="Profile Photo" class="profile-photo">
      <h1>Rajolu Usharani</h1>
      <p>Computer Science Engineering | AI & ML Student</p>
    </div>
  </header>

  <div class="button-nav">
    <button onclick="scrollToSection('about')">About</button>
    <button onclick="scrollToSection('education')">Education</button>
    <button onclick="scrollToSection('skills')">Skills</button>
    <button onclick="scrollToSection('projects')">Projects</button>
    <button onclick="scrollToSection('certifications')">Certifications</button>
    <button onclick="scrollToSection('resume')">Resume</button>
    <button onclick="scrollToSection('subjects')">Subjects</button>
    <button onclick="scrollToSection('timetable')">Timetable</button>
    <button onclick="scrollToSection('contact')">Contact</button>
  </div>

  <section id="about" class="section">
    <h2>About Me</h2>
    <p>I am an enthusiastic B.Tech student in Computer Science (AI & ML), always eager to explore innovative technologies and apply them to practical solutions.</p>
  </section>

  <section id="education" class="section">
    <h2>Education</h2>
    <ul>
      <li>B.Tech in CSE (AI & ML) - Vasireddy Venkatadri Institute of Technology - 2023 - 2025(present)</li>
      <li>Intermediate (MPC) - Sri Chaitanya Junior College - 2021 - 2023</li>
      <li>SSC - G.N.R Model School - 2020 - 2021</li>
    </ul>
  </section>

  <section id="skills" class="section">
    <h2>Skills</h2>
    <ul class="skills-list">
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
      <li>Python</li>
      <li>Basic Java</li>
    </ul>
  </section>

  <section id="projects" class="section">
    <h2>Projects</h2>
    <ul>
      <li>
        <strong><a href="https://replit.com/join/oblluesven-rusharani2k6" target="_blank">Scientific Calculator</a>:</strong>
        This project is a Python calculator app with a simple GUI that can do basic and advanced math operations with proper error handling.
      </li>
      <li>
        <strong><a href="https://replit.com/join/wbvdqfmwiz-rusharani2k6" target="_blank">Typing test app</a>:</strong>
        This Typing Test App is a desktop application built using Python’s Tkinter GUI library. It helps users measure their typing speed and accuracy by typing a randomly displayed sentence as quickly and correctly as possible.
      </li>
    </ul>
  </section>

  <section id="certifications" class="section">
    <h2>Certifications</h2>
    <ul>
      <li><a href="Pythonprogramming.pdf" target="_blank">Python Programming - EdLernity - 2024</a></li>
      <li><a href="Introduction to Database Systems.pdf" target="_blank">Introduction to Database Systems - NPTEL - 2025</a></li>
    </ul>
  </section>

  <section id="resume" class="section">
    <h2>Resume</h2>
    <a href="usharesume.pdf" download>MY Resume</a>
  </section>

  <section id="subjects" class="section">
    <h2>Subjects</h2>
    <ul>
      <li>Machine Learning</li>
      <li>Database Management Systems</li>
      <li>Digital Logic and Computer Organization</li>
      <li>Discrete Mathematics and Graph Theory</li>
      <li>Operating Systems</li>
      <li>Design Thinking and Innovation</li>
      <li>Environmental Science</li>
      <li>Life Skills (Quant, Verbal, Reasoning)</li>
    </ul>
    <h3>Labs</h3>
    <ul>
      <li><a href="MACHINE LEARNING LAB.pdf" target="_blank">Machine Learning Lab</a></li>
      <li><a href="DATABASE MANAGEMENT SYSTEMS LAB.pdf" target="_blank">Database Management Systems Lab</a></li>
      <li><a href="FULL STACK DEVELOPMENT.pdf" target="_blank">Full Stack Development Lab</a></li>
    </ul>
  </section>

  <section id="timetable" class="section">
    <h2>Timetable</h2>
    <div class="header">
      <center>
        <h2>VASIREDDY VENKATADRI INSTITUTE OF TECHNOLOGY</h2>
        <h3>DEPARTMENT OF CSE - ARTIFICIAL INTELLIGENCE & MACHINE LEARNING</h3>
      </center>
      <h3>II B.Tech II Semester TIMETABLE</h3>
      <p>Academic Year: 2024-25 Semester II </p>
      <p>Room No: N-517 &nbsp;&nbsp; Class Teacher: Mr. A. Janardhan Rao &nbsp;&nbsp; Section: CSM-C</p>
    </div>
    <table>
      <tr>
        <th>WEEK/ HOUR</th>
        <th>08:20-09:15</th>
        <th>09:15-10:10</th>
        <th>10:10-10:20</th>
        <th>10:20-11:15</th>
        <th>11:15-12:10</th>
        <th>12:10-12:50</th>
        <th>12:50-1.40</th>
        <th>1.40-2.25</th>
        <th>2.25-2.35</th>
        <th>2.35-3.25</th>
        <th>3.25-3.55</th>
      </tr>
      <tr>
        <td>MON</td>
        <td colspan="2">DBMS Lab (N-416)</td>
        <td rowspan="6">BREAK</td>
        <td>ML</td>
        <td>ES</td>
        <td rowspan="6">LUNCH BREAK</td>
        <td>DMGT</td>
        <td>DLCO</td>
        <td rowspan="6">BREAK</td>
        <td>ML</td>
        <td>AL</td>
      </tr>
      <tr>
        <td>TUE</td>
        <td>OT</td>
        <td>DBMS</td>
        <td>DMGT</td>
        <td>DLCO</td>
        <td>DT</td>
        <td>DLCO</td>
        <td colspan="2">AL</td>
      </tr>
      <tr>
        <td>WED</td>
        <td>ML</td>
        <td>ES</td>
        <td>DLCO</td>
        <td>DMGT</td>
        <td colspan="2">DBMS</td>
        <td>FSD-1</td>
        <td>AL</td>
      </tr>
      <tr>
        <td>THU</td>
        <td colspan="2">FSD-1 Lab (GC Lab)</td>
        <td>DT</td>
        <td>DLCO</td>
        <td>ML</td>
        <td>DMGT</td>
        <td>DBMS</td>
        <td>AL</td>
      </tr>
      <tr>
        <td>FRI</td>
        <td>Verbal</td>
        <td>Quant</td>
        <td colspan="2">ML Lab (C-106)</td>
        <td>DBMS</td>
        <td>DLCO</td>
        <td colspan="2">CLUBS</td>
      </tr>
      <tr>
        <td>SAT</td>
        <td>ES</td>
        <td>DT</td>
        <td>ML</td>
        <td>OT</td>
        <td>COUNSELING</td>
        <td>DBMS</td>
        <td>DMGT</td>
        <td>AL</td>
      </tr>
    </table>
  </section>

  <section id="contact" class="section">
    <h2>Contact</h2>
    <p>Email: rusharani2k6@gmail.com</p>
    <p>Phone: +91-8121496127</p>
    <p>LinkedIn: <a href="https://www.linkedin.com/feed/?trk=404_page" target="_blank">linkedin.com/in/studentprofile</a></p>
  </section>

  <footer class="footer"></footer>

  <script>
    function scrollToSection(sectionId) {
      document.getElementById(sectionId).scrollIntoView({ behavior: 'smooth' });
    }
  </script>
</body>
</html>
