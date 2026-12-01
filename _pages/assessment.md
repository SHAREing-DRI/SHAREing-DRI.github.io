---
layout: splash
title: "Performance Assessment"
permalink: /assessment/
classes: wide

---
<style>

.assessment-header {
  text-align: center;
  margin: 1.5rem 0 2rem 0;
}

.assessment-header h1 {
  font-size: 2.1rem;
  margin-bottom: 0.3rem;
}

.assessment-header p {
  color: #555;
  font-size: 1.1rem;
  max-width: 780px;
  margin: 0 auto;
}

.full-width-btn-container {
  max-width: 1100px;
  margin: 0 auto 1.5rem auto;
}

.full-width-btn {
  display: block;
  width: 100%;
  text-align: center;
  font-size: 1.2rem;
  font-weight: 600;
  padding: 1rem 1.4rem;
  border-radius: 8px;
  background: #CDA3CD;
  color: white !important;
  text-decoration: none;
  transition: background 0.25s ease, color 0.25s ease;
}

.full-width-btn:hover {
  background: #0E2841; !important;
  color: #ffffff !important;
}

.parallax-hero {
  width: 100vw;
  margin-left: calc(50% - 50vw);
  margin-right: calc(50% - 50vw);

  height: 50vh;
  background-image: url('/assets/images/sc-booth.jpg');
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;

  display: flex;
  align-items: center;
  justify-content: center;
  background-position: 50% 180%;
}

.parallax-overlay {
  background: rgba(104, 36, 109, 0.75);
  color: white;
  padding: 3rem 4rem;
  text-align: center;
  border-radius: 12px;
}

.parallax-overlay h1 {
  font-size: 2.8rem;
}

.parallax-overlay p {
  font-size: 1.3rem;
  margin-top: 1rem;
}

.about-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 2rem;
  margin: 3rem auto;
}

.about-card {
  background: #ffffff;
  padding: 2rem 1.5rem;
  border-top: 4px solid #68246d;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 10px 18px rgba(0,0,0,0.05);
  display:flex;
  flex-direction: column;
}

.about-card img {
  height: 140px;
  width: auto;
  object-fit: contain;  
  flex-shrink: 0;
  margin-bottom: 1rem;
}
.about-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 2rem;
  margin: 3rem 0;
}

.about-card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.about-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.12);
}

.about-card img {
  height: 180px;
  margin-bottom: 1rem;
}

.about-button {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.6rem 1.4rem;
  background: #68246D;
  color: white !important;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.9rem;
  transition: background 0.2s ease, transform 0.2s ease;
    margin-top: auto;
}

.about-button:hover {
  background: #4e1a53;
  transform: scale(1.05);
}

</style>

<div class="assessment-header">
  <h1>Performance assessment</h1>
</div>
<div class="full-width-btn-container">
  <a class="full-width-btn" href="/assessment/submission">
    📊 Submit your code for assessment here
  </a>
</div>

<h2>SHAREing guides</h2>

<section class="about-grid">

  <div class="about-card">
    <img src="/assets/images/logo.png" alt="Guidebook">
    <h3>Performance guidebook</h3>
    <a href="/performance-assessment/guidebook" class="about-button">Explore</a>
  </div>

  <div class="about-card">
    <img src="/assets/images/logo.png" alt="Guidebook">
    <h3>Benchmark guidelines</h3>
    <a href="/tasks/005_benchmark-guidelines" class="about-button">View</a>
  </div>

  <div class="about-card">
    <img src="/assets/images/tools.jpg" alt="Tools">
    <h3>Performance tools</h3>
    <a href="/resources/assessment-software" class="about-button">Discover</a>
  </div>

</section>

<h2>Performance Assessment repository</h2>

<section class="about-grid">

  <div class="about-card">
    <img src="/assets/images/logo.png" alt="Assessment Framework Repository">
    <h3>Assessment template</h3>
    <a href="https://github.com/SHAREing-DRI/assessment-template" class="about-button">Go to repository</a>
  </div>

  <div class="about-card">
    <img src="/assets/images/logo.png" alt="Pre-assessment template">
    <h3>Pre-assessment</h3>
    <a href="https://github.com/SHAREing-DRI/assessment-template/blob/main/pre-assessment-report.md" class="about-button">Go to template</a>
  </div>

  <div class="about-card">
    <img src="/assets/images/logo.png" alt="High-level assessment template">
    <h3>High-level assessment</h3>
    <a href="https://github.com/SHAREing-DRI/assessment-template/blob/main/high-level-report.md" class="about-button">View template</a>
  </div>

</section>

<h2>Internal performance assessments</h2>
The core RSE team of SHAREing continues to build up a portfolio of performance assessments linked below 

<section class="about-grid">

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="x3d2 Report">-->
    <h3>x3d2</h3>
    <!--<p>A high-level performance report of x3d2</p>-->
    <a href="https://github.com/SHAREing-DRI/assessment-of-x3d2" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="GROMACS Report">-->
    <h3>GROMACS</h3>
    <!--<p>A high-level performance report of GROMACS</p>-->
    <a href="https://github.com/SHAREing-DRI/assessment-of-gromacs" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="QuEST Report">-->
    <h3>QuEST</h3>
    <!--<p>A high-level performance report of QuEST</p>-->
    <a href="https://github.com/SHAREing-DRI/assessment-of-quest" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--"<img src="/assets/images/logo.png" alt="HemeLB Report">-->
    <h3>HemeLB (CPU)</h3>
    <!--<p>A high-level performance report of HemeLB</p>-->
    <a href="/reports/hemelb" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="ExaGRyPE Report">-->
    <h3>ExaGRyPE</h3>
    <!--<p>A high-level performance report of ExaGRyPE</p>-->
    <a href="/reports/exagrype" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="LAMMPS Report">-->
    <h3>LAMMPS</h3>
    <!--<p>A high-level performance report of LAMMPS</p>-->
    <a href="/reports/lammps" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="QE Report">-->
    <h3>QE</h3>
    <!--<p>A high-level performance report of Quantum Espresso</p>-->
    <a href="/reports/quantum-espresso" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="BabelStream Report">-->
    <h3>BabelStream</h3>
    <!--<p>A high-level performance report of BabelStream</p>-->
    <a href="/reports/babelstream" class="about-button">Report</a>
  </div>

</section>

<h2>SHAREing funded performance assessments</h2>
Through [**Work Package 1**](/workpackages/workpackage-1/) SHAREing has funded several performance assessments of research codes
<section class="about-grid">

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="Celeritas Report">-->
    <h3>Celeritas</h3>
    <!--<p>Celeritas code assessment</p>-->
    <a href="/assets/documents/SHAREing-mini-project-003--celeritas-code-assessment.html" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="CASTEP Report">-->
    <h3>CASTEP</h3>
    <!--<p>A high-level performance report of CASTEP</p>-->
    <a href="https://github.com/OscarvanVuren/castep_bench" class="about-button">Report</a>
  </div>

  <div class="about-card">
    <!--<img src="/assets/images/logo.png" alt="UKRN Report">-->
    <h3>UKNR</h3>
    <!--<p>A high-level performance report of UKRN</p>-->
    <a href="https://github.com/UKNumericalRelativity/uknr-benchmarking-report" class="about-button">Report</a>
  </div>

</section>

