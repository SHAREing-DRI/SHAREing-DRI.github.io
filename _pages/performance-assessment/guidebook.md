---
layout: splash
permalink: /performance-assessment/guidebook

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

</style>


<div class="assessment-header">
  <h1>Performance assessment guidebook</h1>
  <p></p>
</div>
<div class="full-width-btn-container">
  <a class="full-width-btn" href="/assets/pdfs/perf_analysis_workbook_brief.pdf">
    🔎 Explore the most recent release of our performance guidebook
  </a>
</div>

## Context

In 2025, we launched a series of events under the DRI's HAI-End project to
discuss with digital research professionals how they would address performance
analysis challenges given to them as a black-box.  Colleagues from industry and
tool vendors joined these meetings.  The HAI-End consortium collected all
outcomes and distilled them into a joint workbook, which we make available
through SHAREing.

![Performance Analysis Workshop group photo](/assets/eventphotos/2025_PerformanceAnalysisWorkshop.jpg)


Above: Members of one of the initial working group meetings.

## Versions

**This document is still in an early stage of development (arguably a pre-release)**

We envisage the performance assessment methodology to be largely made of three stages:

1) **Pre-assessment:** getting the code ready for assessment

2) **High-level assessment:** calculating metrics that give an overview of the code's performance

3) **Tailoring:** using our metrics and knowledge of hardware to better exploit the system we are using

3) **Lower-level assessment:** guided by the high-level assessment, we dig down into the performance details

We are happy to announce that an initial version of the **Pre-assessment** and **High-level assessment** are included in our guidebook as:

* **Chapter 4: Preparation**
* **Chapter 5: High-level first glance**

respectively. These are still in development, but other parts of the assessment methodology are also starting to take shape throughout the guidebook, though are much earlier drafts. For the most the release versions of the guidebook, please refer to the [Guidebook GitHub repository](https://github.com/SHAREing-DRI/Performance-Assessment-Guidebook).


## Acknowledgements

This project has received funding through the UKRI Digital Research
Infrastructure Programme under grant number UKRI/ST/B000293/1 (HAI-End).

![EPSRC](/assets/logos/ukri.png)
