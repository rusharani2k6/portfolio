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
