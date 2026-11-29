---
layout: default
title: G. Seth Neifert
description: "Data scientist with 8+ years in statistics, machine learning, and automation, focused on process transformation and governed AI. CIA, MS Business Analytics."
---

<section class="hero" id="top">
<div class="container hero-inner">
<div class="hero-text">
<p class="eyebrow">Data science · Process transformation · Governed AI</p>
<h1>Data scientist turning complex data into insights and efficiencies</h1>
<p class="hero-lede">More than eight years of statistics, machine learning, and automation in risk and audit. I turn manual processes into analytics that run faster and see more, and I put AI into workflows with proper governance.</p>
<div class="button-row">
<a class="button" href="#featured-work">See featured work</a>
<a class="button-secondary" href="/assets/resume.pdf">Download resume (PDF)</a>
</div>
</div>
<div class="hero-photo">
<img src="/assets/profile.jpg" alt="Photo of G. Seth Neifert" width="200" height="200">
</div>
</div>
</section>

<section class="section" id="featured-work">
<div class="container">
<div class="section-head">
<h2>Featured work</h2>
<a href="https://github.com/neifertg">All projects on GitHub →</a>
</div>
<p class="section-intro">Three projects, then the rest of the analytics tools. The Co-Pilot answers an auditor's question with a single cited response. The 10-K report tracks how large companies' risk disclosures change from year to year. The knowledge graph links a synthetic bank's risk and audit data to surface hidden risk patterns.</p>

<div class="card-grid">
<article class="card">
<div class="card-media"><img src="https://raw.githubusercontent.com/neifertg/risk-analytics-portfolio/main/assets/audit-engagement-co-pilot-architecture.svg" alt="A question goes to a Sonnet supervisor, which dispatches to three scoped Haiku sub-agents (sampling, fraud-risk, standards), each calling only its own tools on a shared MCP server; the supervisor reconciles their answers into one cited response." loading="lazy"></div>
<p class="card-label is-flagship">Flagship</p>
<h3><a href="https://github.com/neifertg/risk-analytics-portfolio/tree/main/audit-engagement-co-pilot">Audit Engagement Co-Pilot</a></h3>
<p>An auditor asks one question and gets one cited answer, assembled from sampling, fraud-risk, and standards checks. A Sonnet supervisor dispatches to specialist sub-agents over a real MCP server, with fan-out, reconciliation, and a 6/6 multi-agent eval suite. Deployed live via Docker on Render.</p>
<div class="card-links"><a href="https://audit-engagement-co-pilot.onrender.com">Live demo →</a><a href="https://github.com/neifertg/risk-analytics-portfolio/tree/main/audit-engagement-co-pilot">Code →</a></div>
</article>

<article class="card">
<h3><a href="https://neifertg.github.io/10k-drift-detector/">10-K disclosure drift</a></h3>
<p>Compares year-over-year changes in Item 1A (Risk Factors) and Item 9A (Controls) for 12 large companies in six sectors, from JPMorgan to Walmart. An AI-drafted brief turns the changes into audit-plan considerations, and it isn't published unless every quote matches the filing. The headline: half the companies added new AI risk language, on both AI governance and AI-driven cyber threats.</p>
<div class="card-links"><a href="https://neifertg.github.io/10k-drift-detector/">Live demo →</a><a href="https://github.com/neifertg/10k-drift-detector">Code →</a></div>
</article>

<article class="card">
<h3><a href="https://neifertg.github.io/audit-knowledge-graph/">Audit knowledge graph</a></h3>
<p>Showed how linked data finds hidden risk patterns in a synthetic bank's risk and audit data, such as shared-system exposure and key-person concentration.</p>
<div class="card-links"><a href="https://neifertg.github.io/audit-knowledge-graph/">Live demo →</a><a href="https://github.com/neifertg/audit-knowledge-graph">Code →</a></div>
</article>

</div>

<div class="band">
<p><strong><a href="https://neifertg.github.io/risk-analytics-portfolio/">Risk &amp; Audit Analytics Portfolio</a></strong><br>Working audit-analytics tools and source-citing assistants, with live demos and honest write-ups. The Co-Pilot above is one of them; the rest, including a procedures assistant, Benford screening, journal-entry testing, and sampling, live on the portfolio site.</p>
<div class="button-row"><a class="band-link" href="https://neifertg.github.io/risk-analytics-portfolio/">See the analytics tools →</a><a class="band-link" href="https://github.com/neifertg/risk-analytics-portfolio">Code →</a></div>
</div>

<p class="note"><strong>Currently building:</strong> wilderness-trail <em>(private, in progress; happy to walk through it, just ask)</em>, a GPS-aware, live-weather Oregon Trail-style survival sim with Duolingo-style species-ID training.</p>
</div>
</section>

<section class="section" id="about">
<div class="container about-grid">
<div class="about-text" id="what-i-do">
<h2>About</h2>
<p>I'm a data scientist who works where risk, audit, and operations data meet. I match the technique to the problem, using fuzzy matching, process mining, anomaly detection, clustering or forecasting, and several of my analytics now run in the business's own reviews. At Fannie Mae I automated controls testing to save an estimated 930 hours a year, cut analytics time by 80% while tripling coverage, and run monthly data literacy training for the department. CIA. MS Business Analytics (Utah). BS Statistics (BYU).</p>
<p id="beyond-work">Most weekends I'm on a family hike somewhere in Virginia or West Virginia, hiking or fishing, or I'm out for a run. I read a lot: <em>East of Eden</em>, <em>Radical Candor</em>, <em>Dare to Lead</em>, and <em>Never Split the Difference</em> are some of my favorites this year. I'm also a Civil War history buff, and love exploring northern Virginia.</p>
</div>
</div>
</section>

<section class="section" id="background-resume">
<div class="container" markdown="1">
<h2>Resume</h2>
<div class="resume-cta">
<a class="button" href="/assets/resume.pdf">Download resume (PDF)</a>
</div>

<details class="more" markdown="1">
<summary>Show full experience, education, certifications &amp; skills</summary>

### Experience

<div class="timeline" markdown="1">
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Senior Risk Analyst &amp; Data Scientist</span><span class="timeline-meta">Fannie Mae · Feb 2022 – Present</span></div>

- Used fuzzy matching and process mining to uncover policy violations, data governance gaps, and key-person risk that sampling would miss; the business adopted multiple analytics I built into its ongoing reviews.
- Flagged concerning trends in large, complex datasets: Isolation Forest on 100M+ server event-log records, cohort analysis of privileged access, and issue-theme clustering, volume forecasting, and SLA-breach root-cause analysis in change and issue management.
- Saved an estimated 930 hours a year by automating full-population testing of 13 access, change, and incident-management controls.
- Cut audit analytics time by 80% and tripled test coverage with GenAI analytics agents, governed by IIA-aligned AI standards I wrote.
- Led monthly analytics and data literacy training for CPE credit, open to the 100+ person department.
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Senior Internal Auditor – Data Analytics Lead</span><span class="timeline-meta">HealthEquity · Feb 2018 – Feb 2022</span></div>

- Built analytics pipelines and Tableau dashboards for audit, risk, and compliance monitoring; automated controls testing using SQL, VBA, and Azure.
- Managed GRC system integrations and delivered data solutions for internal stakeholders.
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Information Technology Services Specialist</span><span class="timeline-meta">Brigham Young University · Aug 2017 – Feb 2018</span></div>

- Provided Tier 1–2 technical support, tracked issues in JIRA, diagnosed IT/networking problems, and documented workflows.
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Audit/Risk Management Intern</span><span class="timeline-meta">HealthEquity · May 2017 – Aug 2017</span></div>

- Enhanced the cybersecurity audit work program; assisted with SOX risk assessment, walkthroughs, and tests of operating effectiveness.
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Internal Audit Intern</span><span class="timeline-meta">Aegion Corporation · May 2016 – Aug 2016</span></div>

- Built a tracking tool for internal audit testing progress; assessed business controls and internal controls over financial reporting (SOX).
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Sales Associate & Bitcoin Market Researcher</span><span class="timeline-meta">Bit49 (now Revolve Labs) · Nov 2015 – Jun 2016</span></div>

- Managed sales/client communications for cryptocurrency mining hardware; researched Bitcoin mining economics, break-even analysis, and ROI forecasting.
</div>
<div class="timeline-entry" markdown="1">
<div class="timeline-header"><span class="timeline-role">Missionary/Volunteer</span><span class="timeline-meta">The Church of Jesus Christ of Latter-day Saints · Aug 2012 – Aug 2014</span></div>

- Humanitarian volunteer in Paraguay; taught English classes, developed fluency in Spanish, trained and led other volunteers.
</div>
</div>

### Education

- **MS, Business Analytics** — University of Utah
- **BS, Statistics** — Brigham Young University

### Certifications

- Certified Internal Auditor (CIA) — IIA, issued Jul 2021
- COSO Internal Control Certificate — IIA, issued Oct 2019
- AWS Certified Cloud Practitioner — issued Apr 2022, expires Jun 2028
- Splunk Core Certified User — issued Jul 2025

### Skills

- **Languages:** Python, R, SQL, PowerShell
- **AI Engineering & ML:** NLP, Predictive Modeling, Clustering, Anomaly Detection, Fuzzy Matching, Process Mining, RAG, Multi-Agent Orchestration, Evals, AI Governance
- **Cloud & DevOps:** AWS (SageMaker AI, Bedrock), Docker, GitHub Actions (CI)
- **Platforms & Tools:** Splunk, VS Code, GitHub Copilot, MCP, Git, Posit (R), Tableau, Jira, Bitbucket, GRC Tools

</details>
</div>
</section>

<section class="contact" id="contact">
<div class="container contact-inner">
<div>
<h2>Let's talk</h2>
<p>Questions about any of these projects, or about working together, are welcome.</p>
</div>
<ul>
<li><a href="https://github.com/neifertg">GitHub</a></li>
<li><a href="https://www.linkedin.com/in/g-seth-neifert-7668b6b6/">LinkedIn</a></li>
<li><a href="mailto:gsneifert@gmail.com">Email</a></li>
</ul>
</div>
</section>
