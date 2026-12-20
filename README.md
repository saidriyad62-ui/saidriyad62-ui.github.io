
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Md. Saidul Islam | Administrative Officer</title>

<meta name="description" content="Official personal portfolio of Md. Saidul Islam, Administrative Officer.">

<style>
:root {
  --navy: #102642;
  --navy-dark: #09182b;
  --gold: #d5ad55;
  --white: #ffffff;
  --light: #f4f6fa;
  --text: #263449;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background: var(--light);
  color: var(--text);
  line-height: 1.7;
}

nav {
  background: var(--navy-dark);
  padding: 18px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  color: var(--gold);
  font-size: 21px;
  font-weight: bold;
}

nav ul {
  display: flex;
  list-style: none;
  gap: 25px;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  color: var(--gold);
}

.hero {
  background: linear-gradient(135deg, #09182b, #193b61);
  color: white;
  text-align: center;
  padding: 110px 20px;
}

.hero .welcome {
  color: var(--gold);
  letter-spacing: 3px;
  font-size: 13px;
  font-weight: bold;
}

.hero h1 {
  font-size: clamp(32px, 6vw, 55px);
  margin: 18px 0;
}

.hero h1 span {
  color: var(--gold);
}

.hero h2 {
  font-size: 21px;
  font-weight: normal;
  color: #e3e9f2;
}

.hero p {
  max-width: 650px;
  margin: 20px auto 30px;
  color: #d4dce8;
}

.btn {
  display: inline-block;
  padding: 12px 27px;
  background: var(--gold);
  color: var(--navy-dark);
  text-decoration: none;
  border-radius: 5px;
  font-weight: bold;
  margin: 5px;
}

.btn:hover {
  background: white;
}

section {
  padding: 75px 8%;
  scroll-margin-top: 70px;
}

.section-title {
  text-align: center;
  color: var(--navy);
  font-size: 30px;
  margin-bottom: 35px;
}

.section-title span {
  color: var(--gold);
}

.about {
  max-width: 850px;
  margin: auto;
  text-align: center;
}

.about p {
  font-size: 16px;
  color: #526075;
}

.skills {
  background: white;
}

.skill-grid {
  max-width: 1000px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 20px;
}

.skill-card {
  padding: 28px 20px;
  border: 1px solid #e1e5ed;
  border-bottom: 3px solid var(--gold);
  border-radius: 8px;
  text-align: center;
  background: white;
  transition: 0.3s;
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px #10264215;
}

.skill-card h3 {
  color: var(--navy);
  margin-bottom: 10px;
}

.skill-card p {
  color: #657184;
  font-size: 14px;
}

.experience {
  background: var(--navy);
  color: white;
  text-align: center;
}

.experience .section-title {
  color: white;
}

.experience p {
  max-width: 700px;
  margin: auto;
  color: #d7dfeb;
}

.contact {
  text-align: center;
}

.contact-box {
  background: white;
  padding: 30px;
  max-width: 650px;
  margin: auto;
  border-radius: 10px;
  border: 1px solid #e5e8ef;
}

.contact-box p {
  margin: 12px;
}

.contact-box a {
  color: var(--navy);
  text-decoration: none;
}

footer {
  background: var(--navy-dark);
  color: white;
  text-align: center;
  padding: 25px 15px;
}

footer span {
  color: var(--gold);
}

@media (max-width: 650px) {
  nav {
    flex-direction: column;
    gap: 12px;
  }

  nav ul {
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
  }

  nav a {
    font-size: 12px;
  }

  .hero {
    padding: 75px 18px;
  }

  section {
    padding: 55px 6%;
  }
}
</style>
</head>

<body>

<!-- Navigation -->
<nav>
  <div class="logo">MD. SAIDUL ISLAM</div>

  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- Home -->
<header class="hero" id="home">

  <div class="welcome">WELCOME TO MY PERSONAL WEBSITE</div>

  <h1>Md. <span>Saidul Islam</span></h1>

  <h2>Administrative Officer</h2>

  <p>
    Dedicated to professional administration,
    organizational coordination and effective
    office management.
  </p>

  <a href="#about" class="btn">Explore My Profile</a>

  <a href="#contact" class="btn">Contact Me</a>

</header>

<!-- About -->
<section id="about">

  <h2 class="section-title">About <span>Me</span></h2>

  <div class="about">

    <p>
      Welcome to my personal portfolio.
      I am Md. Saidul Islam, an Administrative Officer
      with an interest in office administration,
      organizational management, documentation
      and professional development.
    </p>

    <p style="margin-top:18px;">
      This website represents my professional profile,
      areas of interest and administrative skills.
      I believe in continuous learning,
      responsibility and teamwork.
    </p>

  </div>

</section>

<!-- Skills -->
<section class="skills" id="skills">

  <h2 class="section-title">Professional <span>Skills</span></h2>

  <div class="skill-grid">

    <div class="skill-card">
      <h3>Office Administration</h3>
      <p>Office operations and administrative support.</p>
    </div>

    <div class="skill-card">
      <h3>Documentation</h3>
      <p>Official letters, reports and document management.</p>
    </div>

    <div class="skill-card">
      <h3>Microsoft Office</h3>
      <p>Microsoft Word, Excel and PowerPoint.</p>
    </div>

    <div class="skill-card">
      <h3>Coordination</h3>
      <p>Office communication and organizational coordination.</p>
    </div>

    <div class="skill-card">
      <h3>Record Management</h3>
      <p>Organizing and maintaining office records.</p>
    </div>

    <div class="skill-card">
      <h3>Professional Development</h3>
      <p>Continuous learning and skill improvement.</p>
    </div>

  </div>

</section>

<!-- Experience -->
<section class="experience" id="experience">

  <h2 class="section-title">Professional <span>Experience</span></h2>

  <p>
    Interested in administrative operations,
    office management, employee coordination,
    institutional documentation and professional
    workplace development.
  </p>

</section>

<!-- Contact -->
<section class="contact" id="contact">

  <h2 class="section-title">Contact <span>Me</span></h2>

  <div class="contact-box">

    <h3>Md. Saidul Islam</h3>

    <p>Administrative Officer</p>

    <p>Email:
      <a href="saidriya@gmail.com">
        your-albiruniriyad62@gmai.com
      </a>
    </p>

    <p>Phone: Add your contact number</p>

    <p>Location: Dhaka, Bangladesh</p>

  </div>

</section>

<!-- Footer -->
<footer>

  <p>
    © 2026 <span>Md. Saidul Islam</span>.
    All Rights Reserved.
  </p>

  <p>Designed with Professionalism & Passion.</p>

</footer>

</body>
</html>

.profile-photo {
  width: 160px;
  height: 160px;
  object-fit: cover;
  border-radius: 50%;
  border: 4px solid #d5ad55;
  margin: 20px auto;
  display: block;
}
<div class="welcome">WELCOME TO MY PERSONAL WEBSITE</div>

<img src="profile.jpg"
     alt="Md. Saidul Islam"
     class="profile-photo">
